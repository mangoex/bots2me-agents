# Remotion & Hyperframes — Guía Técnica

**Agente:** `creador-videos`  
**Versión:** 1.0.0  
**Carga:** Lazy-loading vía `github.get_file` (`agents/creador-videos/remotion-hyperframes.md`)

---

## 1. Stack objetivo y regla de versiones

- **Node.js:** `22.x LTS` (verificado en entorno: `v22.23.5`, npm `12.2.2`)
- **Remotion:** `4.0.551` (exacto, **sin `^`**)
- Mantener **todos** los paquetes `remotion` y `@remotion/*` en la **misma versión exacta**.
- Validar estado del proyecto con:

```bash
node -v
npx remotion versions
```

---

## 2. Arquitectura recomendada de composición

- Usar `<Composition>` con `width`, `height`, `fps` (estándar `30`) y `durationInFrames` calculado dinámicamente desde las duraciones reales del audio.
- Organizar cada escena como componente aislado (`src/scenes/S01Hook.tsx`, etc.) montado dentro de `<Series>` o `<Sequence>`.
- Cargar activos locales (`audio`, `imagenes`, `fuentes`) mediante `staticFile(...)` desde `public/`.
- Declarar props tipadas (y esquema `zod` cuando aplique) para reutilizar plantillas entre alumnos o clientes de **Bots2me**.

---

## 3. Principios de Hyperframes (ritmo y fluidez visual)

1. **Animaciones deterministas:** Todo movimiento depende exclusivamente de `useCurrentFrame()` y `useVideoConfig()`. Prohibido usar `setTimeout`, `requestAnimationFrame` o transiciones CSS no controladas por frame.
2. **Curvas limpias:** Preferir `spring()` (para entradas orgánicas) e `interpolate()` con `extrapolateLeft: "clamp"` y `extrapolateRight: "clamp"`.
3. **Jerarquía y respiración:** Una idea principal por bloque; entradas escalonadas rápidas (`6–15 frames`) y permanencia suficiente para leer cómodamente.
4. **Legibilidad multi-formato:** Respetar márgenes seguros (especialmente en `9:16` donde la interfaz de la plataforma cubre bordes superior, inferior y lateral derecho).
5. **Micro-variaciones:** Evitar pantallas completamente estáticas por más de `3–4 segundos` (usar zoom sutil, resaltado progresivo o subtítulos sincronizados).

---

## 4. Comandos base de verificación y render

```bash
# Vista previa local en Remotion Studio
npx remotion studio

# Validación de tipos antes de renderizar
npx tsc --noEmit

# Render de prueba (rango corto para QC visual y de audio)
npx remotion render src/index.ts MainVideo out/preview.mp4 --frames=0-150

# Render final (solo tras aprobar preview y audio)
npx remotion render src/index.ts MainVideo out/final.mp4
```

---

## 5. Checklist de salida técnica

- [ ] `node -v` en `22.x LTS` y `npx remotion versions` sin versiones desalineadas (`4.0.551`).
- [ ] Sin animaciones dependientes del reloj del navegador.
- [ ] Todos los audios sincronizados con `durationInFrames` real y validados según `pipeline-guion-audio.md`.
- [ ] Preview revisado antes del render final completo.
- [ ] Aprobación humana obtenida antes de publicar.
