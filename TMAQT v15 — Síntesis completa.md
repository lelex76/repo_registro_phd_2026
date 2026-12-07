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


## Proyección: retroalimentación y coadaptación humano–IA

A partir de la arquitectura de TMAQT v15, la investigación doctoral pretende explorar un sistema de interacción humano–IA basado en retroalimentación recíproca, aprendizaje no supervisado en línea (online unsupervised learning) y generación sonora. Se busca que la persona no solo produzca gestos táctiles que el sistema transforma en sonido, sino que también pueda intervenir en las propuestas sonoras generadas por la IA. A su vez, el sistema podrá incorporar nuevas experiencias táctiles, modificar progresivamente su organización interna y generar nuevas respuestas. Se propone así investigar un proceso de coadaptación en el que la persona y el sistema puedan influirse mutuamente, manteniendo la persona el control sobre los materiales de partida y las condiciones y límites del aprendizaje y la generación.

### Referente: jam_bot — MIT Media Lab

El proyecto Jordan Rudess + jam_bot: A Human-AI Musical Dialogue, desarrollado por el grupo Responsive Environments del MIT Media Lab, constituye un referente para esta proyección. jam_bot es un sistema de IA generativa diseñado para improvisar musicalmente junto a un intérprete. Escucha la interpretación humana, genera respuestas musicales en tiempo real y puede asumir distintos roles dentro de la improvisación, alternando entre acompañar al músico y proponer material propio.

Su interés para TmaqT reside en explorar la IA como un agente creativo que no solo responde a la persona, sino que también propone e interviene en un proceso sonoro compartido. TmaqT busca ampliar esta perspectiva incorporando el tacto como medio de interacción y el aprendizaje incremental no supervisado como una dimensión adicional de adaptación del sistema. A diferencia de jam_bot, la propuesta contempla que las nuevas experiencias táctiles puedan modificar progresivamente la organización interna del modelo y afectar sus futuras respuestas sonoras.

### Dos precisiones para mantener rigurosa la síntesis

* jam_bot es un referente de generación, improvisación y retroalimentación interactiva, no una demostración de aprendizaje no supervisado continuo durante la actuación. Sus modelos se preentrenan y ajustan (fine-tuning) con interpretaciones de Jordan Rudess.
* La coadaptación que propongo para TmaqT va un paso más allá: no busco únicamente que el sistema modifique su respuesta ante cada intervención; me propongo investigar si las experiencias táctiles pueden transformar progresivamente su organización interna y, a través de ella, sus propuestas sonoras.

### Referencias

* Blanchard, L., Naseck, P., Brade, S., Lecamwasam, K., Rudess, J., Huang, C.-Z. A., & Paradiso, J. (2025). The jam_bot, a Real-Time System for Collaborative Free Improvisation with Music Language Models. *Proceedings of the 26th International Society for Music Information Retrieval Conference*, 755–762. https://doi.org/10.5281/zenodo.17811478
* Blanchard, L., Naseck, P., Liang, K., Tan, J., Lei, H., Huang, C.-Z. A., & Paradiso, J. (2026). Enhancing Expressive Musical Conversation in the jam_bot. *Proceedings of the International Conference on New Interfaces for Musical Expression*, 621–626. https://doi.org/10.5281/zenodo.20784228
* MIT Media Lab. Jordan Rudess + jam_bot: A Human-AI Musical Dialogue. https://www.media.mit.edu/projects/jordan-rudess-genai/overview/
