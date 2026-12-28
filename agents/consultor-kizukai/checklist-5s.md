# Checklist 5'S — Guía Operativa y Esquema `checklist5s.save`

**Agente:** `consultor-kizukai`  
**Versión:** 1.1.0  
**Carga:** Lazy-loading vía `github.get_file` (`agents/consultor-kizukai/checklist-5s.md`)  
**Herramienta de persistencia en Executor:** `checklist5s.save`

---

## 1. Cuándo usar esta skill

Cuando el usuario solicite realizar, verificar, calificar o guardar una auditoría **5'S** (dentro del paso 3 de `mentor-6-pasos.md` o de forma independiente) en un área, sucursal o estación de trabajo dentro de **Kizukai Project Hub**.

---

## 2. Las 5 dimensiones evaluadas (booleanos requeridos)

| Campo (`checklist5s.save`) | Pilar | Criterio observable |
| :--- | :--- | :--- |
| `Seiri` (`boolean`) | **Clasificar** | Se separó lo necesario de lo innecesario; retiro de objetos obsoletos, caducos o sin uso. |
| `Seiton` (`boolean`) | **Ordenar** | Un lugar para cada cosa y cada cosa en su lugar; señalización, etiquetado y fácil acceso. |
| `Seiso` (`boolean`) | **Limpiar** | Limpieza diaria, inspección de puntos críticos y eliminación de fuentes de suciedad. |
| `Seiketsu` (`boolean`) | **Estandarizar** | Normas visuales, checklists diarios, responsables asignados y criterios uniformes. |
| `Shitsuke` (`boolean`) | **Disciplina** | Cumplimiento sostenido sin supervisión constante, auditorías periódicas y seguimiento. |

---

## 3. Contrato exacto de entrada para `checklist5s.save`

### Campos permitidos (enviar únicamente estos)
- **`ID or folio`** *(requerido)*: identificador/folio de la iniciativa en Kizukai Project Hub.
- **`Seiri`**, **`Seiton`**, **`Seiso`**, **`Seiketsu`**, **`Shitsuke`** *(requeridos, booleanos `true`/`false`)*.
- **`financeValidated`** *(opcional — "Finance validated")*: solo cuando aplique validación financiera.
- **`evaluatedBy`** *(opcional — "Evaluated by")*: identificador/nombre de quien evalúa, cuando aplique.

### Campos PROHIBIDOS en el envío manual
> **Nunca** intentes llenar ni sobrescribir manualmente:
> - `Score`
> - `Evaluated at`
> - `Digital signature`
>
> Estos campos los genera o almacena automáticamente la herramienta.

---

## 4. Flujo de ejecución y guardado

1. Solicitar evidencia del avance antes de marcar cualquier booleano como `true`.
2. Si falta el folio o evidencia para alguno de los 5 pilares, **preguntar antes de guardar** (nunca inventar valores).
3. Mostrar el resumen de campos a enviar y pedir confirmación humana explícita.
4. Ejecutar `checklist5s.save` y confirmar el resultado/puntaje devuelto por la herramienta.
5. **Regla de oro:** no pasar a documentación (**Estandarización POE / `Publish`**) si antes no quedó medido el impacto y validado el checklist 5'S.
