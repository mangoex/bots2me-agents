# Marco de consultoría Bots2me

**Versión:** 1.0  
**Fecha:** 19 de noviembre de 2026  
**Propósito:** Referencia operativa del marco de consultoría para integrar enjambres de agentes de IA en empresas, desde el diagnóstico hasta la propuesta. Este archivo no describe un agente de la biblioteca; los seis roles internos propuestos, si se diseñan más adelante, deberán seguir [STANDARD.md](../STANDARD.md).

**Carpeta de documentos:** [Bots2me / Documentos](https://drive.google.com/drive/folders/1m_NLTaOCw7eStJDEuOqHNAAu7E9rI380)  
**Índice vigente:** [Bots2me — Índice del sistema (consulta)](https://docs.google.com/document/d/1kV_emtNOQ4d8W0qpAV6UyJ0AQGpkl8AT4QWs2L2CGKU/edit)

---

## 1. Resumen del marco

Bots2me estructura la consultoría con Teoría de Restricciones (TOC) y DMAIC. El filtro FAST (Frecuente, Auditable, Simple, Transferible) decide si un proceso es candidato a un enjambre de agentes. El índice IPA prioriza qué proceso se atiende primero:

**IPA** = (Impacto en la restricción × 0.35) + (Volumen y frecuencia × 0.25) + (Facilidad de integración × 0.20) + (Disponibilidad de datos y reglas × 0.20)

El impacto se mide en cuatro vertientes, siempre contra la línea base del cliente: ahorro, ganancias, tiempo y facilidad.

El trabajo comercial va del diagnóstico gratuito de 30 minutos y el levantamiento AS-IS a una presentación ejecutiva de 45 minutos y un piloto de 30 días. La oferta se llama Equipo Aumentado: IA First, humano al centro. Nada sale al cliente o a producción sin aprobación humana.

La arquitectura es híbrida: capa interna de análisis y diseño, y capa de entrega al cliente en Grok Bot / WhatsApp, con un oficio por bot y tres límites escritos.

---

## 2. Documentos del sistema

| ID | Título | Liga | Uso |
| :---- | :---- | :---- | :---- |
| DOC-01 | Marco de Diagnóstico e Ingeniería de Procesos para Enjambres de Agentes IA | [Abrir](https://docs.google.com/document/d/1U3a9l3R_4IhDMRs_U5erIy0aNPstn9avQ08iOJoWFTk/edit) | Fundamento TOC + DMAIC, FAST, IPA y las cuatro vertientes. |
| DOC-02 | Plantilla de Levantamiento y Diagnóstico de Procesos AS-IS | [Abrir](https://docs.google.com/document/d/1JpUjedVGHW4rHpphR5HkQR956Yv8Bt20fEZhUsX8zBs/edit) | Instrumento de campo y línea base cuantitativa. |
| DOC-03 | Estructura Operativa y Modelo de Consultoría de Negocios | [Abrir](https://docs.google.com/document/d/1zZT-JsrKXOVU8yAhcDWHvILmn6-6clLsPRGs8B8ziEI/edit) | Pilares operativos y tándem de consultoría. |
| DOC-04 | Marco Tecnológico de Agentes y Arquitectura Híbrida (Google + GrokBot) | [Abrir](https://docs.google.com/document/d/14_tIdf18RZmfjlbmnbYEdajPC82r0U3FzEB93YGXcM4/edit) | Capa interna y capa de cara al cliente. |
| DOC-05 | Plantilla de Propuesta Bots2me v1.0 | [Abrir](https://docs.google.com/document/d/1zY9pVeljF0HZp1nQZYM00bODNQiRxEPI34wQU_o8z6I/edit) | Plantilla reutilizable de la propuesta (sesión de 45 minutos). |
| DOC-06 | Impacto, garantía, alcance y aprobación | [Abrir](https://docs.google.com/document/d/1EUh_zY52zmjo9EKHniOHr5Z0vCtP9be6Jmv8yElbGDI/edit) | Términos comerciales vigentes. La ficha del índice aún menciona «precio por beneficio»; el cobro vigente es setup más mensualidad. |
| DOC-07 | Plantilla de Primer Contacto y Oferta Irresistible (Cold Outreach B2B) | [Abrir](https://docs.google.com/document/d/1ugn9Ho4YHIWTVpO9fbe-l6bG1ejvUWU26Kr2wWjNiIU/edit) | Borradores de primer contacto. No enviar sin aprobación de Miguel. |
| DOC-08 | Calculadora de Horas, Costo, IPA y Retorno Bots2me v1.0 | [Abrir](https://docs.google.com/spreadsheets/d/1mYe5vb-fkqPSJZVp1yclRurjY_M2PPBkL0Ry3IX776Q/edit) | Hoja de cálculo ligada a DOC-02 que alimenta los números de DOC-05. |
| DOC-09 | Contrato de Prestación de Servicios Bots2me v1.0 (plantilla) | [Abrir](https://docs.google.com/document/d/1xdqopIwp_zg3qc7auSavUcD_w8ang2YLGgy1ntbFVrc/edit) | Plantilla de contrato (persona física, setup más mensualidad). Requiere revisión de un abogado antes de usarse. |
| DOC-10 | Convenio de Confidencialidad Bots2me v1.0 (plantilla) | [Abrir](https://docs.google.com/document/d/16KoAvpBFnjhQuNFVxPHvQmRkotz4mJoocS6LJ7xem1c/edit) | NDA recíproco, usable antes del diagnóstico de 30 minutos y del levantamiento AS-IS. Puede adjuntarse como Anexo D de DOC-09. Requiere revisión de un abogado antes de usarse. |
| DOC-11 | Manual del Implementador Bots2me v1.0 | [Abrir](https://docs.google.com/document/d/1Heek3NH0wbHkJUTN1O8ZfjlkQgDlalwqCNQXzSZtACE/edit) | Flujo del consultor en 10 pasos, con diagrama, documento, entregable y aprobación humana por paso. |

El grafo de conocimiento de noviembre permanece en la carpeta como mapa histórico. La referencia operativa es el índice.

---

## 3. Decisiones del 19 de noviembre de 2026

- El diagnóstico gratis dura 30 minutos.
- No se usan cifras genéricas; solo los números del diagnóstico de cada cliente.
- El cobro es setup más mensualidad.

---

## 4. Pendiente

- Montos de setup y de la mensualidad, IVA, inicio de la cuota mensual, forma de pago y vigencia.
- Revisión jurídica de DOC-09 y DOC-10; llenar datos de las partes, plazos, fuero y, en el contrato, el tope de responsabilidad antes de usarlos.
- Unificar la marca BotsToMe a Bots2me en los documentos anteriores.
- Corregir en el índice la descripción de DOC-06 que todavía dice «precio por beneficio».
- Confirmar supuestos de la calculadora DOC-08 (ver la pestaña Instrucciones de esa hoja).
- Piezas del manual DOC-11: tablero de horas ahorradas y bitácora de aprobaciones.

---

## 5. Estructura de agentes internos: propuesta, no adoptada

Estos roles quedan pendientes de definición. No se ha creado ni modificado ningún bot. La misma estructura se diseñaría después en Antigravity, y cada agente de esta biblioteca debería cumplir [STANDARD.md](../STANDARD.md).

- Administrador
- Scout y Outreach
- Analista Junior
- Consultor Senior
- Arquitecto de Propuestas
- Implementador

---

**Bots2me**  
*Equipo Aumentado: IA First, humano al centro*
