# TMAQT v15 — Síntesis completa

## Qué es
Sistema que convierte gestos táctiles en sonido continuo y expresivo:
- **Sensor:** MPR121 (24 zonas, 2 chips).
- **Gesto:** vector de 20 dimensiones (`gesto_20d`).
- **Reducción:** 20D → 3D (`z_wav`) con `HybridReducer` (PCA).
- **Sonido:** mezcla de 12 WAVs (`LatentSonifier`).
- **Volumen:** `gate` sube al tocar, baja al soltar.
- **Aprendizaje:** `GrowingNeuralGas` (GNG) refina la topología del gesto.
- **Visualización:** estrella de 20 picos que muestra el vector y su recorrido.

## Por qué se redujo 20D → 3D (breve)
1. **Redundancia:** muchas dimensiones miden lo mismo (duplicados de posición, derivadas).
2. **PCA:** el `HybridReducer` usa PCA para encontrar las direcciones de mayor varianza. Si las 3 primeras explican >80%, se pierde poco.
3. **Compatibilidad:** `SonicNavigator`, `LatentSonifier` y GNG trabajan en 3D. Reducir a 3D es lo que permite que todo encaje.

*No es una pérdida arbitraria: es una compresión inteligente que mantiene la riqueza útil y descarta ruido.*

## Arquitectura
*Flujo general:* Contacto táctil → Captura sensora → Representación gestual → Espacio latente 3D → Navegación y mezcla sonora → Salida de audio.

*Etapas:*
1. **Captura táctil:** dos MPR121 registran el contacto en 24 zonas.
2. **Representación gestual:** se construye el vector de 20D (`gesto_20d`).
3. **Reducción dimensional:** `HybridReducer` transforma 20D → 3D (`z_wav_state`).
4. **Navegación sonora:** `SonicNavigator` y `LatentSonifier` mezclan 12 WAVs según la trayectoria.
5. **Control de respuesta:** el `gate` regula la intensidad (sube al tocar, baja al soltar).
6. **Adaptación:** `GrowingNeuralGas` (GNG) actualiza la organización de las representaciones gestuales.
7. **Visualización:** estrella de 20 picos (Pygame) que muestra el vector y su recorrido en tiempo real.

## Código final
El código completo está en `main_v15_fuzzy_visual_NIME.py`. A continuación, el núcleo del bucle principal:

```python
# 1. Leer tela y construir gesto 20D
tactile = read_textile()
gesto_20d = construir_vector_20d(tactile, contact_tracker)

# 2. Reducción a 3D y navegación sonora
z_wav_state = reducer.transform(gesto_20d, k=3)
z_wav_state = np.tanh(z_wav_state * 2.5) + np.random.normal(0, 0.25, 3)  # caos controlado

# 3. El GNG modula la velocidad (rate)
gng.add_or_update(z_gesto, gng_params)
_, idx, _ = gng.query(z_gesto, k=2)
rate = 0.6 + 0.8 * gng.nodes[idx].params[2] + 0.8 * pressure_avg + 0.4 * velocity_avg

# 4. Sonificar
sonifier.set_gesture(z_wav_state, gate=master_gain, rate=rate, gesture=gesto_20d)

# 5. Visualizar (estrella de 20 picos y estela)
dibujar_estrella(gesto_suave, z_wav_state)
