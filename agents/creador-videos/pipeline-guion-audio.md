# Pipeline Guion → Audio — Creador de Videos

**Agente:** `creador-videos`  
**Versión:** 1.0.0  
**Carga:** Lazy-loading vía `github.get_file` (`agents/creador-videos/pipeline-guion-audio.md`)

---

## 1. Propósito

Estandarizar la transición desde el guion escrito hasta una pista de audio validada y sincronizada con los frames de Remotion.

---

## 2. Etapa 1: Guion técnico

Cada bloque del guion debe incluir:
- **ID de escena:** Ej. `S01`, `S02`, `S03`.
- **Texto de voz en off (VO):** Frases cortas, pensadas para leerse en voz alta (evitar paréntesis largos o abreviaturas ambiguas).
- **Texto en pantalla (on-screen):** Máximo 6–10 palabras por tarjeta para lectura rápida.
- **Notas de pronunciación:** Indicar cómo leer siglas, números, URLs y marca (**Bots2me**).
- **Duración estimada:** Referencia rápida en español conversacional (~130–150 palabras por minuto).

---

## 3. Etapa 2: Generación de audio (VO y música)

1. Generar un archivo de voz por escena (`public/audio/s01.mp3` o `.wav`) facilita regrabar cambios puntuales sin regenerar todo el video.
2. Mantener frecuencia de muestreo consistente (`44.1 kHz` o `48 kHz`).
3. Si se usa música de fondo:
   - Usar únicamente pistas con licencia válida.
   - Aplicar *ducking* (bajar música durante voz en off para mantener claridad).

---

## 4. Etapa 3: Validación técnica obligatoria (QC de audio)

Antes de acoplar a Remotion y lanzar render final, comprobar:

```bash
# Ejemplo: inspeccionar duración real, codec y sample rate con ffprobe
ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_name,sample_rate,channels -of json public/audio/s01.wav
```

- [ ] Archivo existe y `size > 0`.
- [ ] `duration` real medida (no estimada) y convertida a frames: `Math.ceil(durationSec * fps)`.
- [ ] Sin silencio inesperado al inicio ni cortes bruscos al final.
- [ ] Sin saturación/clipping; voz claramente por encima de la música.
- [ ] Revisión humana de pronunciación y tono cuando sea entregable externo.

---

## 5. Sincronización con Remotion

- Guardar las duraciones reales en un manifiesto JSON o constantes TypeScript por escena (`durationInFrames`).
- Sumar un respiro breve opcional entre escenas (p. ej. `6–12 frames` a `30 fps`) para evitar transiciones atropelladas.
- Si una escena cambia de texto, **regenerar su audio, volver a medir `duration` y recalcular `durationInFrames`** antes de renderizar.
