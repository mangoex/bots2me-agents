# bots2me-agents

Biblioteca maestra de agentes empresariales y Skills (`.md`) para **Bots2me University** y el **Mercado de Bots**.

- Estándar portable e independiente de proveedor (ver [STANDARD.md](STANDARD.md))
- Flujo de actualización controlada (ver [FLUJO_ACTUALIZACION.md](FLUJO_ACTUALIZACION.md))
- Marco de consultoría (diagnóstico a propuesta): [consultoria/MARCO.md](consultoria/MARCO.md)
- Reglas y formatos compartidos (lazy-loading): `shared/` ([rules-base.md](shared/rules-base.md), [output-formats.md](shared/output-formats.md))

## Arquitectura desacoplada (Arnés → Executor → GitHub)

El objetivo de esta arquitectura es **romper la integración directa entre cualquier arnés de agentes y las aplicaciones externas**:

```text
Arnés de agentes (GrokBot | DuskBot | OpenBot | cualquier otro)
        │
        └── 1 solo conector: Executor
                ├── Todos los conectores de aplicaciones (configurados una sola vez)
                ├── Habilidad general + habilidades estáticas/fijas (`core.md`)
                └── Solo lectura → GitHub (`mangoex/bots2me-agents`)
                        └── Habilidades crecientes (`shared/` + `agents/<agente>/*.md`)
```

1. **Arnés de agentes (intercambiable):** GrokBot, DuskBot, OpenBot o cualquier otro solo recibe **un único enlace: Executor**. Si mañana se cambia de arnés, hereda todas las conexiones del agente sin reintegrar aplicaciones.
2. **Executor (capa única de conectores + `core.md`):** Concentra las integraciones de aplicaciones (configuradas una sola vez) y la habilidad general/estática de cada agente (identidad, herramientas autorizadas, aislamiento de conectores, reglas críticas y la referencia a GitHub).
3. **GitHub (`mangoex/bots2me-agents` — solo lectura):** Almacena todas las habilidades crecientes, rúbricas, checklists y plantillas bajo demanda, leídas vía `github.get_file`, evitando entrar a Executor para configurar cada nueva habilidad.

## Agentes en la biblioteca

- `agents/gerente-comercial/` — Ejemplo completo bajo el estándar base
- `agents/consultor-kizukai/` — Modelo híbrido (`core.md` + `metodologia-kasuga.md`, `mentor-6-pasos.md`, `checklist-5s.md`, `evaluador-reportes.md`, `diagnostico-4tests.md`)
- `agents/creador-videos/` — Modelo híbrido (`core.md` + `rea-video.md`, `pipeline-guion-audio.md`, `remotion-hyperframes.md`)

**Bots2me**  
*Departamentos virtuales que trabajan mientras tú duermes.*