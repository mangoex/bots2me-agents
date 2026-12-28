# bots2me-agents

Biblioteca maestra de agentes empresariales y Skills (`.md`) para **Bots2me University** y el **Mercado de Bots**.

- Estándar portable e independiente de proveedor (ver [STANDARD.md](STANDARD.md))
- Flujo de actualización controlada (ver [FLUJO_ACTUALIZACION.md](FLUJO_ACTUALIZACION.md))
- Marco de consultoría (diagnóstico a propuesta): [consultoria/MARCO.md](consultoria/MARCO.md)
- Reglas y formatos compartidos (lazy-loading): `shared/` ([rules-base.md](shared/rules-base.md), [output-formats.md](shared/output-formats.md))

## Arquitectura híbrida (Executor + GitHub)

1. **Executor (Runtime — baja latencia):** Mantiene el `core.md` de cada agente (identidad, herramientas autorizadas, aislamiento de conectores y validaciones críticas).
2. **GitHub (`mangoex/bots2me-agents` — solo lectura):** Almacena el conocimiento extenso, rúbricas, checklists y plantillas bajo demanda, leídas en runtime vía `github.get_file`.

## Agentes en la biblioteca

- `agents/gerente-comercial/` — Ejemplo completo bajo el estándar base
- `agents/consultor-kizukai/` — Modelo híbrido (`core.md` + `metodologia-kasuga.md`, `checklist-5s.md`, `diagnostico-4tests.md`)
- `agents/creador-videos/` — Modelo híbrido (`core.md` + `rea-video.md`, `pipeline-guion-audio.md`, `remotion-hyperframes.md`)

**Bots2me**  
*Departamentos virtuales que trabajan mientras tú duermes.*