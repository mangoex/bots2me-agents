# Checklist 5S — Guía Operativa y Rúbrica

**Agente:** `consultor-kizukai`  
**Versión:** 1.0.0  
**Carga:** Lazy-loading vía `github.get_file` (`agents/consultor-kizukai/checklist-5s.md`)  
**Herramienta de persistencia:** `checklist5s.save`

---

## 1. Cuándo usar esta skill

Cuando el usuario solicite realizar, revisar, calificar o guardar una auditoría **5S** en un área, sucursal, almacén, cocina, oficina o estación de trabajo.

---

## 2. Escala de puntuación estándar (0 a 5)

| Puntaje | Nivel | Criterio observable |
| :---: | :--- | :--- |
| **0** | No iniciado | No existe evidencia ni práctica aplicada. |
| **1** | Inicial | Intención verbal o esfuerzos aislados, sin orden consistente. |
| **2** | Básico | Cumplimiento parcial; depende de personas específicas. |
| **3** | En proceso | Estándar aplicado en la mayoría del área con desviaciones menores. |
| **4** | Sólido | Estándar visible, constante y medido en el área. |
| **5** | Ejemplar | Sostenido en el tiempo, auditado periódicamente y con mejora continua activa. |

---

## 3. Las 5 dimensiones evaluadas

1. **Seiri (Clasificar):** Separar lo necesario de lo innecesario; retiro de objetos obsoletos, caducos o sin uso.
2. **Seiton (Ordenar):** Un lugar para cada cosa y cada cosa en su lugar; señalización, etiquetado y fácil acceso.
3. **Seiso (Limpiar):** Limpieza diaria, inspección de puntos críticos y eliminación de fuentes de suciedad o deterioro.
4. **Seiketsu (Estandarizar):** Normas visuales, checklists diarios, responsables asignados y criterios uniformes.
5. **Shitsuke (Disciplina):** Cumplimiento sostenido sin supervisión constante, auditorías periódicas y seguimiento a acuerdos.

---

## 4. Flujo de ejecución y guardado con `checklist5s.save`

1. **Recopilar datos base:** área/sucursal, fecha, responsable y evaluador.
2. **Evaluar las 5 dimensiones:** asignar puntaje (`0–5`), evidencia concreta y hallazgos por cada "S".
3. **Validar completitud:** si falta información de alguna dimensión, **preguntar antes de calificar** (no inventar puntajes).
4. **Calcular resumen:** promedio total, dimensión más fuerte, dimensión crítica y máximo 3 acciones inmediatas.
5. **Confirmación humana:** mostrar el borrador completo y preguntar si el usuario aprueba guardarlo.
6. **Persistir con `checklist5s.save`:** ejecutar la herramienta solo tras confirmación explícita y reportar el resultado devuelto.

---

## 5. Formato de salida recomendado

Incluir una tabla con: Dimensión (`S`), Puntaje (`0–5`), Evidencia / Observación, Hallazgo principal y Acción recomendada (con responsable y fecha sugerida). Para el formato ejecutivo completo, consultar `shared/output-formats.md`.
