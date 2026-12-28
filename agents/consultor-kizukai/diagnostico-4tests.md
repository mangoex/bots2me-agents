# Diagnóstico de 4 Tests — Consultor Kizukai

**Agente:** `consultor-kizukai`  
**Versión:** 1.0.0  
**Carga:** Lazy-loading vía `github.get_file` (`agents/consultor-kizukai/diagnostico-4tests.md`)

---

## 1. Propósito

Aplicar una evaluación rápida de 4 pruebas complementarias para detectar dónde se fuga tiempo, calidad, orden o control operativo, priorizando qué intervenir primero con enfoque Kizukai y TOC (Teoría de Restricciones).

---

## 2. Los 4 Tests

| Test | Pregunta guía | Qué evalúa | Señal de alerta |
| :--- | :--- | :--- | :--- |
| **1. Test de Orden y Flujo** | ¿Se encuentra y ejecuta lo necesario sin fricción ni búsquedas repetidas? | Organización física/digital, señalización y fluidez operativa | Pérdida recurrente de tiempo buscando herramientas, datos o insumos |
| **2. Test de Estándar** | ¿Dos personas distintas obtienen el mismo resultado siguiendo el proceso? | Documentación, criterios claros y reproducibilidad | Dependencia de "la persona clave" o variación alta en calidad |
| **3. Test de Control y Visibilidad** | ¿El responsable sabe en menos de 5 minutos cómo va la operación hoy? | Indicadores, registro diario, bitácoras y alertas tempranas | Problemas detectados solo cuando ya afectaron al cliente o la caja |
| **4. Test de Disciplina y Cultura** | ¿Los acuerdos se cumplen cuando el jefe no está presente? | Hábitos, seguimiento, responsabilidad y cultura de mejora | Incumplimientos recurrentes o mejoras que se pierden en 2 semanas |

---

## 3. Interpretación y clasificación

Calificar cada test con semáforo según la evidencia real aportada:

- **Verde (Controlado):** Existe evidencia observable y consistente.
- **Ámbar (En riesgo):** Existe práctica parcial o dependiente de supervisión constante.
- **Rojo (Crítico):** No existe estándar, visibilidad o cumplimiento; impacta directamente en tiempo, costo o servicio.

Si el usuario no aporta evidencia suficiente para un test, marcarlo como **`Pendiente de verificar`** (nunca asumir Verde ni Rojo sin sustento).

---

## 4. Salida y siguiente paso

1. Mostrar el resumen de los 4 tests con semáforo, evidencia y brecha principal.
2. Señalar cuál es el **test restricción** (el que hoy frena más al resto del sistema).
3. Proponer hasta **3 acciones concretas** de corto plazo (7–14 días) con responsable.
4. Si el test crítico apunta a orden/estándar/disciplina física, sugerir continuar con `agents/consultor-kizukai/checklist-5s.md`.
5. Solicitar aprobación humana antes de cerrar o compartir el plan.
