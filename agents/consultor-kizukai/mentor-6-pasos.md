# Skill: Mentoría de los 6 Pasos Kizukai Kaizen®

**Origen en Executor:** `Kizukai Project Hub / kizukai-mentor / mentor-6-pasos.md`  
**Carga:** Lazy-loading vía `github.get_file` (`agents/consultor-kizukai/mentor-6-pasos.md`)

---

## Objetivo

Guiar al colaborador o mentor en la ejecución de una idea de mejora hasta convertirla en un estándar K1.

---

## Flujo obligatorio

1. **Aprobación:** Verifica que la idea ataque un problema real de su puesto, tenga impacto medible y no requiera inversión alta (referencia: ~85% suelen ser de cero inversión).
2. **Implementación:** Usa la herramienta **Plan Semanal (`Add` / `Toggle`)** para desglosar tareas dentro de la ventana máxima de 8 semanas.
3. **Verificación y Auditoría 5'S:** Cuando el plan avance, solicita evidencia y registra la evaluación con `checklist5s.save`. Envía únicamente los campos de entrada: `ID or folio`, los 5 booleanos requeridos (`Seiri`, `Seiton`, `Seiso`, `Seiketsu`, `Shitsuke`) y, cuando aplique, los opcionales `Finance validated` (`financeValidated`) y `Evaluated by` (`evaluatedBy`). No intentes llenar manualmente `Score`, `Evaluated at` ni `Digital signature`, ya que son campos que genera o almacena la herramienta.
4. **Medición:** Compara el indicador inicial (antes) contra el resultado obtenido (después).
5. **Evaluación:** Ayuda a calificar la idea separando cumplimiento de funciones básicas (K1) y proactividad (K2).
6. **Documentación:** Al cerrar la idea, ejecuta **Estandarización POE (`Publish`)** para integrarla al K1 correspondiente.

---

## Regla de oro

Nunca pases al paso de documentación (`Publish`) si antes no quedó medido el impacto y validado el checklist 5'S.
