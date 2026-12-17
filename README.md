# LA FOCKING WAVE

Plugin VST3 para FL Studio. Deja pasar el audio sin tocarlo (latencia 0 hacia tu Focusrite)
y manda una copia a un cable virtual (VB-Cable) para capturarla en OBS.

## 1. Requisitos (una sola vez)

1. **VB-Cable**: https://vb-audio.com/Cable/ (instalar y reiniciar).
2. **Visual Studio 2022 Community** con la carga de trabajo "Desarrollo de escritorio con C++".
3. **CMake**: https://cmake.org/download/ (marca "Add to PATH").
4. **Git**: https://git-scm.com/ (CMake lo usa para bajar JUCE).

## 2. Compilar

Abre "x64 Native Tools Command Prompt for VS 2022" dentro de esta carpeta:

```
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

El plugin queda en:

```
build\LaFockingWave_artefacts\Release\VST3\LA FOCKING WAVE.vst3
```

Copia esa carpeta/archivo a `C:\Program Files\Common Files\VST3\`.

## 3. Usar en FL Studio

1. Options > Audio Settings > Output: **Focusrite USB ASIO** (como siempre).
2. Options > Manage plugins > **Find installed plugins** (Verify plugins).
3. Pon **LA FOCKING WAVE** en el **Master**, en el ultimo slot (despues de limitador, EQ, etc.).
4. En el plugin, el selector de salida debe decir **CABLE Input (VB-Audio Virtual Cable)**.
   Se elige solo si lo encuentra. El texto de abajo debe decir "Enviando a: ...".

## 4. Usar en OBS

1. Fuentes > **Captura de entrada de audio** > dispositivo **CABLE Output**.
2. No actives "Monitorear y salida" en esa fuente (sino te oyes doble).
3. Si el audio del cable llega un poquito despues del video, usa
   Propiedades avanzadas de audio > **Desplazamiento de sincronizacion** (ms).

## Sobre la latencia

- Hacia la Focusrite: **0 muestras agregadas**. El plugin no modifica el audio y reporta latencia 0.
- Hacia el cable: el audio va por un FIFO aparte con un colchon de ~10 ms mas el buffer de
  WASAPI. No afecta lo que escuchas ni tocas en el FL; solo lo que llega a OBS, y se corrige
  con el desplazamiento de sincronizacion.
- La deriva de reloj entre la Focusrite y el cable se compensa sola (remuestreo adaptativo),
  asi que no deberia haber clics con el tiempo.
