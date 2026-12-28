# Metodología REA-Video — Creador de Videos

**Agente:** `creador-videos`  
**Versión:** 1.0.0  
**Carga:** Lazy-loading vía `github.get_file` (`agents/creador-videos/rea-video.md`)

---

## 1. Propósito

Aplicar el marco **REA (Referencia → Estructura → Artefacto)** para producir videos claros, consistentes y medibles, evitando improvisación en guion, audio o edición.

---

## 2. Fases REA

### R — Referencia (Brief y objetivo)
Antes de escribir código o generar audio, definir:
- **Audiencia y canal:** Ej. YouTube (`16:9`, 1920×1080), Reels/Shorts (`9:16`, 1080×1920) o módulo de **Bots2me University**.
- **Objetivo único:** Qué debe entender, sentir o hacer el espectador al final.
- **Duración objetivo:** Estimada en segundos y frames (p. ej. `30 fps` → 60 s = `1800` frames).
- **Tono e identidad:** Marca **Bots2me**, lenguaje directo y sin relleno.
- **Activos disponibles:** Logo, capturas, música libre de derechos, voces autorizadas.

### E — Estructura (Storyboard y timing)
Dividir el video en bloques cortos con propósito claro:
1. **Gancho (0–5 s):** Problema o promesa concreta en pantalla y voz.
2. **Contexto (5–15 s):** Por qué importa ahora.
3. **Desarrollo (escenas modulares):** Una idea visual por escena; evitar saturar de texto.
4. **Prueba / Demo / Ejemplo:** Dato verificable, flujo o pantalla real.
5. **Cierre y CTA (últimos 5–8 s):** Acción única y legible.

### A — Artefacto (Producción y QC)
- Generar guion final aprobado.
- Producir y validar audio (`agents/creador-videos/pipeline-guion-audio.md`).
- Implementar composición en Remotion (`agents/creador-videos/remotion-hyperframes.md`).
- Ejecutar QC técnico y solicitar aprobación humana antes de publicar.

---

## 3. Checklist rápido pre-render

- [ ] Brief y duración objetivo aprobados por el usuario.
- [ ] Texto en pantalla legible (margen seguro para subtítulos y UI de plataforma).
- [ ] Audio validado (sin clipping, sin silencio accidental, duración sincronizada).
- [ ] Versiones `remotion` y `@remotion/*` alineadas y exactas (`4.0.551`).
- [ ] Aprobación humana confirmada antes de publicar o distribuir.
