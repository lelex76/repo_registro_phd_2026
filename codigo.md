# Código fuente — TMAQT v15

```python
#!/usr/bin/env python3
# ============================================================
# TMAQT — PERFORM v15 ORIGINAL + VISUALIZADOR (VERSIÓN FINAL)
# ============================================================
import os
import sys
import glob
import time
import wave
import argparse
import json
import socket
from collections import deque

import warnings
warnings.filterwarnings("ignore")
import numpy as np
sys.path.insert(0, '.')
from bayes_touch import BayesTouch
from gesture_features import GestureFeatures
from latent_gng import GrowingNeuralGas
from latent_sonifier import LatentSonifier
from sonic_navigator import SonicNavigator
from scipy.io import wavfile
import board
import busio
import adafruit_mpr121
import pygame

# ============================================================
# CONSTANTES
# ============================================================
N_ZONES            = 24
MAX_CONTACTS       = 4
WINDOW             = 8
LATENT_DIM         = 3
LOOP_DT            = 0.02
SAMPLE_RATE        = 48000 # Ajustado para el Jack/HAT
AUDIO_CHUNK        = 2048

WAV_DIR            = "audios_pcm"
WAV_GLOB           = "*.wav"
MAX_WAVS           = 27
WAV_LATENT_NPZ     = "TMAQT_Sonic_Latent_NEW.npz"

GATE_RISE          = 0.95
GATE_FALL          = 0.18

# ============================================================
# HYBRID REDUCER (20D -> 3D)
# ============================================================
class HybridReducer:
    def __init__(self, npz_path):
        d = np.load(npz_path)
        self.features = d["features"]
        self.Z_umap = d["Z_umap"]
        self.Z = d["Z"]
        print(f"HybridReducer: {len(self.Z)} puntos cargados (20D)")

    def transform(self, x, k=5):
        x = np.asarray(x, dtype=np.float32).flatten()
        dists = np.linalg.norm(self.features - x, axis=1)
        k = min(k, len(dists))
        idx = np.argsort(dists)[:k]
        d = dists[idx] + 1e-6
        w = 1.0 / d
        w = w / w.sum()
        z_interp = np.sum(self.Z_umap[idx] * w[:, None], axis=0)
        return z_interp.astype(np.float32)

# ============================================================
# CARGA DE WAVs
# ============================================================
wav_paths = sorted(glob.glob(os.path.join(WAV_DIR, WAV_GLOB)))[:MAX_WAVS]
wav_arrays = []
for p in wav_paths:
    sr_file, data = wavfile.read(p)
    if data.dtype == np.int16: data = data.astype(np.float32) / 32767.0
    elif data.dtype == np.int32: data = data.astype(np.float32) / 2147483647.0
    wav_arrays.append(data)
print(f"{len(wav_arrays)} WAVs cargados.")

# ============================================================
# SONICNAVIGATOR Y LATENTSONIFIER
# ============================================================
sonic_nav = SonicNavigator(WAV_LATENT_NPZ)
sonifier = LatentSonifier(
    sonic_nav=sonic_nav,
    wav_arrays=wav_arrays,
    sample_rate=SAMPLE_RATE,
    blocksize=AUDIO_CHUNK,
    device=None, # Jack de la Pi
    k=12,
)

# ============================================================
# MÓDULOS DEL ESPACIO LATENTE
# ============================================================
bayes = BayesTouch(N_ZONES)
gf = GestureFeatures(N_ZONES)
reducer = HybridReducer(WAV_LATENT_NPZ)
gng = GrowingNeuralGas(dim=3, params_dim=8, max_nodes=2000,
                       learning_rate=0.05, neighbor_lr=0.005,
                       max_age=50, new_node_every=150)

# ============================================================
# I2C / MPR121
# ============================================================
i2c_left  = busio.I2C(board.SCL, board.SDA)
i2c_right = busio.I2C(board.SCL, board.SDA)
mpr_left  = adafruit_mpr121.MPR121(i2c_left, address=0x5A)
mpr_right = adafruit_mpr121.MPR121(i2c_right, address=0x5C)

def read_textile():
    vector = np.zeros(N_ZONES, dtype=np.float32)
    try:
        left  = mpr_left.touched()
        right = mpr_right.touched()
    except OSError:
        return vector
    for ch in range(12):
        if left & (1 << ch): vector[ch] = 1.0
        if right & (1 << ch): vector[ch + 12] = 1.0
    return vector

# ============================================================
# CONTACTOS (Simplificado para evitar errores de lógica)
# ============================================================
def detect_contacts(tactile):
    raw, i = [], 0
    while i < N_ZONES:
        if tactile[i] > 0.5:
            j = i
            while j + 1 < N_ZONES and tactile[j+1] > 0.5: j += 1
            raw.append([i, j]); i = j + 1
        else: i += 1
    return [{"start": c[0], "end": c[1], "pos": (c[0]+c[1])/2.0, "width": c[1]-c[0]+1} for c in raw]

class ContactTracker:
    def __init__(self): self.prev = []
    def match(self, c):
        out = []
        for x in c:
            dur = 1
            for p in self.prev:
                if not (x["end"] < p["start"] - 1 or x["start"] > p["end"] + 1):
                    dur = p.get("dur_frames", 1) + 1; break
            x2 = dict(x); x2["dur_frames"] = dur; out.append(x2)
        self.prev = out
        return out

contact_tracker = ContactTracker()

def contact_features(contacts, dt):
    if not contacts: return [], np.zeros(6, dtype=np.float32), np.zeros((0, 3), dtype=np.float32)
    feats_list, positions = [], []
    for c in contacts:
        pos_n = c["pos"] / (N_ZONES - 1)
        width_n = c["width"] / N_ZONES
        dur_n = float(np.clip(c["dur_frames"] / 100.0, 0.0, 1.0))
        feats_list.append(np.array([pos_n, width_n, 0.0, dur_n, 0.5, 1.0], dtype=np.float32))
        positions.append(pos_n)
    return feats_list, np.zeros(6, dtype=np.float32), np.zeros((len(contacts), 3), dtype=np.float32)

# ============================================================
# INICIALIZAR PYGAME
# ============================================================
os.environ['SDL_VIDEODRIVER'] = 'x11'
pygame.init()
screen = pygame.display.set_mode((0, 0), pygame.FULLSCREEN)
font = pygame.font.SysFont("Arial", 24)
clock = pygame.time.Clock()
trail_points = []

# ============================================================
# LOOP PRINCIPAL
# ============================================================
parser = argparse.ArgumentParser()
parser.add_argument("--perform",  action="store_true")
args = parser.parse_args()

sonifier.start()
master_gain = 0.0
frame = 0
gng_contador = 0
gng_snapshot = None

print("Iniciando bucle principal...")
try:
    while True:
        loop_start = time.perf_counter()
        tactile = read_textile()
        p_touch = bayes.update(tactile)
        features = gf.compute(p_touch)

        z_gesto = reducer.transform(features)
        z_gesto = np.tanh(z_gesto).astype(np.float32)

        area = float(features[0])
        touching = area > 0.03
        # Salvaguarda: si los sensores detectan contacto, forzamos touching=True
        if np.sum(tactile) > 0:
            touching = True

        # --- ACTUALIZACIÓN GNG PARA REGISTRO NIME ---
        if touching:
            gng_params = np.array([
                0.3 + 0.4 * area,
                0.2 + 0.6 * min(1.0, float(features[2]) * 4),
                0.3 + 0.5 * min(1.0, area * 2),
                0.3 + 0.5 * area,
                0.2 + 0.6 * min(1.0, float(features[9])),
                0.5,
                float(features[1]),
                min(1.0, area * 1.5),
            ], dtype=np.float32)

            gng.add_or_update(z_gesto, gng_params)

            # Captura al alcanzar el primer umbral de insercion (frame_count=150)
            if gng.frame_count == 150 and gng_snapshot is None:
                gng_snapshot = {
                    "actualizaciones": gng_contador + 1,
                    "nodos": [
                        (i, node.pos.copy(), node.visits, node.error,
                         node.params.copy())
                        for i, node in enumerate(gng.nodes)
                    ],
                    "aristas": [
                        (i, j, age)
                        for i, node in enumerate(gng.nodes)
                        for j, age in node.edges.items()
                        if i < j
                    ],
                }

            _, gng_current_idx, _ = gng.query(z_gesto, k=2)
            gng_contador += 1
        else:
            gng_current_idx = -1
        contacts = contact_tracker.match(detect_contacts(tactile))
        if len(tactile) > 0 and np.sum(tactile) > 0:
            print(f"DEBUG: tactile={np.sum(tactile)}, contacts={len(contacts)}, feats_list={len(feats_list) if 'feats_list' in locals() else 'N/A'}")
        feats_list, g, extra_feats = contact_features(contacts, LOOP_DT)
        n_c = len(contacts)

        if n_c > 0: master_gain += GATE_RISE * (1.0 - master_gain)
        else: master_gain += GATE_FALL * (0.0 - master_gain)
        master_gain = float(np.clip(master_gain, 0.0, 1.0))

        if len(tactile) < 8:
            sonifier.set_gesture(np.zeros(3), gate=0.0)
            time.sleep(LOOP_DT); frame += 1; continue

        z_wav_state = np.tanh(z_gesto * 2.5).astype(np.float32)
        if touching:
            # Caos más agresivo para forzar la mezcla de más WAVs
            z_wav_state += np.random.normal(0, 0.25, 3).astype(np.float32)
        if not hasattr(sonifier, '_z_wav_last') or sonifier._z_wav_last is None: sonifier._z_wav_last = z_wav_state.copy()
        if np.linalg.norm(z_wav_state) > 0.05: sonifier._z_wav_last = z_wav_state.copy()
        else: z_wav_state = sonifier._z_wav_last.copy()

        gesto_suave = np.zeros(20, dtype=np.float32)
        if touching and feats_list:
            feats_avg = np.mean(feats_list, axis=0)
            
            # === CONSTRUCCIÓN DEL VECTOR 20D (FIEL A LA TABLA 1) ===
            gesto_20d = np.zeros(20, dtype=np.float32)
            # 1-6: Principales
            gesto_20d[0:6] = feats_avg
            # 7-9: Complementarias (onset, stability, a_var)
            extra_avg = np.mean(extra_feats, axis=0) if extra_feats is not None and len(extra_feats) > 0 else np.array([0.5, 0.5, 0.0], dtype=np.float32)
            gesto_20d[6:9] = extra_avg
            
            # 10-20: Derivadas y repetidas (Exactamente como en el texto)
            gesto_20d[9] = float(feats_avg[0])  # 10: Posición
            gesto_20d[10] = float(feats_avg[0]) # 11: Posición
            gesto_20d[11] = float(feats_avg[1]) # 12: Ancho
            gesto_20d[12] = 1.0 - abs(feats_avg[0] - 0.5) * 2.0 # 13: Transformación
            gesto_20d[13] = float(len(feats_list)) / 4.0 # 14: Cantidad contactos
            gesto_20d[14] = 1.0 - float(feats_avg[2]) # 15: Inverso velocidad
            gesto_20d[15] = float(feats_avg[2]) # 16: Velocidad
            gesto_20d[16] = float(feats_avg[1]) # 17: Ancho
            gesto_20d[17] = float(feats_avg[1]) # 18: Ancho
            gesto_20d[18] = float(feats_avg[0]) # 19: Posición
            gesto_20d[19] = 1.0 - abs(feats_avg[0] - 0.5) * 2.0 # 20: Transformación
            
            # Normalizar de [0, 1] a [-1, 1] (como dice la nota del artículo)
            gesto_20d = 2.0 * np.clip(gesto_20d, 0.0, 1.0) - 1.0

            global _z_gesto_prev
            if '_z_gesto_prev' not in globals() or _z_gesto_prev.shape[0] != 20: _z_gesto_prev = gesto_20d.copy()
            _z_gesto_prev = 0.85 * _z_gesto_prev + 0.15 * gesto_20d
            gesto_suave = _z_gesto_prev

            z_raw = reducer.transform(gesto_suave, k=3)
            global _z_wav_prev
            if '_z_wav_prev' not in globals() or _z_wav_prev is None: _z_wav_prev = z_raw.copy()
            _z_wav_prev = 0.94 * _z_wav_prev + 0.06 * z_raw
            z_wav_state = _z_wav_prev.copy()

        pressure_avg = float(np.mean([f[4] for f in feats_list])) if feats_list else 0.0
        velocity_avg = float(np.mean([f[2] for f in feats_list])) if feats_list else 0.0
        pressure_avg = min(1.0, pressure_avg + 0.8 * min(1.0, area * 4.0) + 0.5 * min(1.0, max(0.0, (n_c - 1) / 3.0)))
        rate = 0.6 + 0.8 * pressure_avg + 0.4 * velocity_avg

        gate_safe = master_gain if np.linalg.norm(z_wav_state) >= 0.05 else 0.0
        sonifier.set_gesture(z_wav_state, gate=gate_safe, rate=rate, gesture=gesto_suave, pressure=pressure_avg, velocity=velocity_avg)

        # --- VISUALIZADOR (ESTRELLA ÚNICA Y RECORRIDO) ---
        for event in pygame.event.get():
            if event.type == pygame.QUIT: raise KeyboardInterrupt
            
        screen.fill((0, 0, 8))
        width, height = screen.get_width(), screen.get_height()
        cx, cy = width // 2, height // 2
        mr = int(min(width, height) * 0.60) # Estrella grande
        
        rotacion = (z_wav_state[0] + z_wav_state[1]) * np.pi
        
        if touching:
            trail_points.append(rotacion)
            if len(trail_points) > 40: trail_points.pop(0)
            
        if len(trail_points) > 1:
            for i in range(len(trail_points) - 1):
                alpha = i / len(trail_points)
                r_estela = mr * 0.95 
                x1 = cx + np.cos(trail_points[i]) * r_estela
                y1 = cy + np.sin(trail_points[i]) * r_estela
                x2 = cx + np.cos(trail_points[i+1]) * r_estela
                y2 = cy + np.sin(trail_points[i+1]) * r_estela
                pygame.draw.line(screen, (0, int(100 + 155 * alpha), 255), (x1, y1), (x2, y2), int(2 + 8 * alpha))

        for i in range(20):
            angle = (i / 20) * 2 * np.pi - np.pi / 2 + rotacion
            val = np.clip(gesto_suave[i] if i < len(gesto_suave) else 0, -1.5, 1.5)
            length = mr * (0.2 + 0.8 * (abs(val) / 1.5))
            ex = cx + np.cos(angle) * length
            ey = cy + np.sin(angle) * length
            color = (0, 255, 255) if val >= 0 else (255, 0, 255)
            pygame.draw.line(screen, color, (cx, cy), (ex, ey), 5)
            pygame.draw.circle(screen, (255, 255, 255), (int(ex), int(ey)), 8)

        gate_color = (0, 255, 0) if touching else (255, 0, 0)
        font_gate = pygame.font.SysFont("Arial", 40, bold=True)
        screen.blit(font_gate.render("ON" if touching else "OFF", True, gate_color), (width - 130, 30))
        
        pygame.display.flip()
        clock.tick(30)
        elapsed = time.perf_counter() - loop_start
        if elapsed < LOOP_DT: time.sleep(LOOP_DT - elapsed)
        frame += 1

except KeyboardInterrupt:
    print("\nDeteniendo...")
finally:
    # --- REGISTRO GNG PARA FIGURA 4 NIME ---
    import csv

    try:
        final_nodes = [
            (i, node.pos.copy(), node.visits, node.error, node.params.copy())
            for i, node in enumerate(gng.nodes)
        ]
        final_edges = [
            (i, j, age)
            for i, node in enumerate(gng.nodes)
            for j, age in node.edges.items()
            if i < j
        ]

        # Se conservan los archivos del estado final
        with open("gng_nodos.csv", "w", newline="") as f:
            writer = csv.writer(f)
            writer.writerow([
                "id", "x", "y", "z", "visitas", "error",
                *[f"param_{i+1}" for i in range(8)]
            ])
            for i, pos, visits, error, params in final_nodes:
                writer.writerow([i, *pos.tolist(), visits, error, *params.tolist()])

        with open("gng_aristas.csv", "w", newline="") as f:
            writer = csv.writer(f)
            writer.writerow(["origen", "destino", "edad"])
            writer.writerows(final_edges)

        # Estados disponibles para comparar la evolucion
        states = []
        if gng_snapshot is not None:
            states.append(("umbral_150", gng_snapshot))
        states.append(("final", {
            "actualizaciones": gng_contador,
            "nodos": final_nodes,
            "aristas": final_edges,
        }))

        with open("gng_evolucion.csv", "w", newline="") as f:
            writer = csv.writer(f)
            writer.writerow(["estado", "actualizaciones", "nodos", "aristas"])
            for name, state in states:
                writer.writerow([
                    name, state["actualizaciones"],
                    len(state["nodos"]), len(state["aristas"])
                ])

        with open("gng_evolucion_nodos.csv", "w", newline="") as f:
            writer = csv.writer(f)
            writer.writerow([
                "estado", "id", "x", "y", "z", "visitas", "error",
                *[f"param_{i+1}" for i in range(8)]
            ])
            for name, state in states:
                for i, pos, visits, error, params in state["nodos"]:
                    writer.writerow([
                        name, i, *pos.tolist(), visits, error, *params.tolist()
                    ])

        with open("gng_evolucion_aristas.csv", "w", newline="") as f:
            writer = csv.writer(f)
            writer.writerow(["estado", "origen", "destino", "edad"])
            for name, state in states:
                for i, j, age in state["aristas"]:
                    writer.writerow([name, i, j, age])

        print(f" GNG guardado: {len(final_nodes)} nodos finales.")
        print(f" Actualizaciones registradas: {gng_contador}")
        if gng_snapshot is None:
            print(" Aviso: no se alcanzo el umbral interno de 150.")
        print(" Archivos de evolucion: gng_evolucion*.csv")

    except Exception as e:
        print(f" No se pudo guardar el GNG: {e}")

    sonifier.stop()
    pygame.quit()
    print("Done.")
```
