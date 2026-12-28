# Formatos de Salida Estándar — Bots2me Agents (Shared)

**Versión:** 1.0  
**Fecha:** 28 de diciembre de 2026  
**Uso:** Plantillas de respuesta compartidas cargadas bajo demanda vía `github.get_file` desde `shared/output-formats.md`.

---

## 1. Resumen ejecutivo estándar

Usar para reportes, diagnósticos y entregas de alto nivel:

```markdown
## Resumen ejecutivo
- **Objetivo / Alcance:** [Qué se analizó o ejecutó]
- **Hallazgo principal:** [Conclusión clave en 1–2 líneas]
- **Impacto / Métrica base:** [Cifra verificada, fuente y fecha — o "No disponible"]
- **Recomendación:** [Acción concreta priorizada]
- **¿Requiere aprobación humana?:** [Sí / No — indicar quién aprueba]
```

---

## 2. Propuesta de acción (human-in-the-loop)

Usar antes de ejecutar acciones de escritura, cambios o envíos externos:

```markdown
### Propuesta de acción
- **Acción:** [Descripción exacta]
- **Herramienta / Destino:** [Conector o archivo afectado]
- **Nivel de autonomía:** [propose | act_with_approval | act]
- **Riesgo estimado:** [Bajo | Medio | Alto] — [Motivo breve]
- **Confianza:** [Alta | Media | Baja] — [Basado en qué datos]
- **Estado:** Pendiente de aprobación humana
```

---

## 3. Respuesta de escalamiento

Usar cuando una solicitud supere los permisos o capacidades del agente:

```markdown
### Escalamiento requerido
1. **Qué no puedo hacer:** [Límite o permiso excedido]
2. **Qué necesito:** [Aprobación, dato o acceso específico]
3. **A quién escalar:** [Rol o persona responsable]
```

---

## 4. Tabla de hallazgos y plan de acción

Usar para auditorías (5S, 4 Tests, diagnósticos operativos, revisiones técnicas):

```markdown
| # | Hallazgo | Severidad | Evidencia / Fuente | Acción recomendada | Responsable | Estado |
| :-: | :--- | :---: | :--- | :--- | :--- | :---: |
| 1 | [Descripción] | Alta / Media / Baja | [Dato o referencia] | [Paso concreto] | [Rol] | Pendiente |
```

---

## 5. Registro de referencia de Skill cargada

Cuando el agente cargue un archivo extenso desde GitHub (`github.get_file`), incluir al final una línea de trazabilidad:

```markdown
---
_Fuentes cargadas: `shared/rules-base.md`, `agents/<agente>/<archivo>.md` (solo lectura)._
```
