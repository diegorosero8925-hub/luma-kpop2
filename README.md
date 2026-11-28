# LUMA 2.2
Publica todos los archivos en la raíz del repositorio GitHub Pages existente. No requiere compilación.

Toca Empezar para habilitar la voz; el navegador puede requerir este gesto inicial. El altavoz repite instrucciones. Las voces dependen del dispositivo.

11 mundos; progreso por retos distintos de cada mundo, no por puntos. El abecedario incluye Ñ. La zona Familias permite guardar el nombre para practicarlo. Los premios son propuestas para acordar con los padres; no se pierden puntos. El progreso previo de estrellas se conserva; la cobertura de retos empieza desde cero al actualizar porque la versión anterior no guardaba ese detalle.

## LUMA 3.0
Publica todos los archivos en la raíz del mismo repositorio GitHub Pages. Mantiene la clave local `luma-learning-v1`. El porcentaje puede bajar al ampliar los objetivos; conserva estrellas y premios ya desbloqueados. Ruta recomendada por dificultad observada, matemáticas manipulables, orientación con movimiento, vocabulario ampliado y ayudas visuales. La síntesis de voz depende del dispositivo. No se recopilan datos externos.

## LUMA 3.1 — Kokoro local (Windows)
Instala Git, Python 3.12 y opcionalmente FFmpeg (MP3; sin FFmpeg se usa WAV). Desde la carpeta del juego abre PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\setup-kokoro.ps1 --sample
powershell -ExecutionPolicy Bypass -File .\tools\setup-kokoro.ps1
```
El script clona el repositorio PierrunoYT/Kokoro-TTS-Local e instala sus dependencias fuera del juego, en LOCALAPPDATA. Usa KPipeline de Kokoro para generar el catálogo. La primera ejecución requiere internet. No se incluyen modelos ni claves en GitHub Pages. Prueba los audios de muestra antes de generar todos. Si falta eSpeak NG, instala su distribución Windows y sigue las indicaciones del paquete. El catálogo contiene frases frecuentes; variantes dinámicas y nombres personales usan voz nativa cuando no hay clip. Los tres personajes españoles usan ef_dora con velocidades diferentes; inglés usa af_heart. No son las voces oficiales. El manifiesto empieza vacío: no hay audios neuronales hasta ejecutar el generador. Los clips reproducidos pueden guardarse en caché; no se garantiza que todos estén disponibles offline. No publicar el entorno virtual ni datos personales. Subir los archivos del juego y assets/audio al mismo repositorio; tools es opcional para el hosting. Conserva la clave de progreso anterior.
