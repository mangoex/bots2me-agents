# Estructura del Repositorio Maestro y Flujo de Actualización  
## Bots2me

**Fecha:** 31 de octubre de 2026  
**Versión:** 1.0

---

## 1. Estructura del repositorio maestro (GitHub)

Repositorio privado: `bots2me-agents`

```
bots2me-agents/
├── README.md
├── STANDARD.md                          # Copia o enlace al Estándar Bots2me
├── agents/                              # Biblioteca maestra de agentes
│   ├── gerente-comercial/
│   │   ├── role.md
│   │   ├── instructions.md
│   │   ├── skills/
│   │   │   ├── identificar-sin-seguimiento.md
│   │   │   └── preparar-contexto-cuenta.md
│   │   ├── routines.yaml
│   │   ├── permissions.yaml
│   │   ├── tests.yaml
│   │   ├── CHANGELOG.md
│   │   └── metadata.yaml
│   ├── consultor-kizukai/               # Agente híbrido (Executor core + GitHub skills)
│   │   ├── core.md
│   │   ├── metodologia-kasuga.md
│   │   ├── checklist-5s.md
│   │   └── diagnostico-4tests.md
│   ├── creador-videos/                  # Agente híbrido (Executor core + GitHub skills)
│   │   ├── core.md
│   │   ├── rea-video.md
│   │   ├── pipeline-guion-audio.md
│   │   └── remotion-hyperframes.md
│   ├── gerente-operaciones/
│   ├── administrador-contable/
│   └── director-general/
├── shared/                              # Conocimiento transversal (lazy-loading vía github.get_file)
│   ├── rules-base.md
│   └── output-formats.md
├── skills-shared/                       # Skills reutilizables entre agentes
│   ├── consultar-metrica.md
│   └── escalar-con-contexto.md
├── templates/                           # Plantillas base vacías
│   └── agente-base/
├── clients/                             # Índice (sin datos sensibles)
│   ├── README.md
│   └── index.yaml                       # Lista de clientes, agentes instalados y versiones
└── .github/
    └── workflows/                       # Opcional: validación de estándar
```

### Reglas del repositorio
- Solo contiene lógica reutilizable y no confidencial.
- Cada agente sigue el Estándar Bots2me y/o el patrón híbrido (`core.md` + Skills `.md` bajo demanda).
- En runtime, el Executor consulta este repositorio en **solo lectura** vía `github.get_file`.
- `clients/index.yaml` solo registra: nombre del cliente, agentes instalados, versión actual y fecha. Nunca credenciales ni datos.
- Las configuraciones específicas de cada cliente viven en repositorios privados separados o en su cuenta de GrokBot (overrides).

### Ejemplo de `clients/index.yaml`
```yaml
clients:
  - id: grupo-innova
    agents:
      - name: gerente-comercial
        installed_version: 1.2.0
        last_update: 2026-10-20
        status: active
  - id: empresa-b
    agents:
      - name: gerente-operaciones
        installed_version: 1.0.1
        last_update: 2026-10-15
        status: active
```

---

## 2. Flujo de actualización

### Principio
Las actualizaciones **no son automáticas ciegas**.  
Se detectan, se muestran las diferencias, se autorizan y se aplican de forma controlada.

### Flujo paso a paso

```
1. Bots2me publica nueva versión en GitHub
   (ej. gerente-comercial v1.3.0)
          ↓
2. Bot de Actualización (en cuenta del cliente o central)
   consulta GitHub periódicamente o por evento
          ↓
3. Compara versión instalada vs. versión disponible
          ↓
4. Si hay diferencia:
   - Extrae CHANGELOG y diff relevante
   - Evalúa impacto (solo lectura vs. escritura)
   - Notifica al responsable
          ↓
5. Presenta resumen:
   - Qué cambia
   - Riesgo estimado
   - Pruebas que se ejecutarán
          ↓
6. Autorización humana
   (obligatoria para cambios que afectan escritura o permisos)
          ↓
7. Aplica actualización
   (actualiza instrucciones, skills, rutinas compatibles)
          ↓
8. Ejecuta tests.yaml
          ↓
9. Confirma resultado y registra nueva versión
   en el índice del cliente
```

### Niveles de automatización recomendados

| Tipo de cambio              | Automatización inicial | Recomendación          |
|----------------------------|------------------------|------------------------|
| Nueva skill de solo lectura | Alta                  | Puede auto-aplicar     |
| Ajuste de instrucciones    | Media                 | Notificar + aprobar    |
| Cambio de permisos / RBAC  | Baja                  | Aprobación obligatoria |
| Cambio que afecta escritura| Baja                  | Aprobación + pruebas   |
| Cambio breaking (MAJOR)    | Ninguna               | Revisión manual        |

### Mecanismos de disparo
- Rutina programada (diaria o varias veces por semana) que consulta GitHub.
- Evento de GitHub (push a rama `main` o release) vía webhook, si está disponible.
- El correo solo se usa como **notificación**, nunca como autorización para aplicar el cambio.

### Bot de Actualización (concepto)
Puede ser un agente ligero dentro de la cuenta del cliente o un proceso central que:
- Lee `metadata.yaml` y `CHANGELOG.md` del repositorio.
- Compara con la versión registrada en `clients/index.yaml` o en la configuración local del bot.
- Genera un resumen legible para el humano.
- Solo aplica cambios después de autorización (o según política del cliente).

---

## 3. Distribución inicial (primera instalación)

1. Se diseña o mejora el agente en el repositorio maestro.
2. Se publica como plantilla en GrokBot (enlace).
3. El cliente incorpora la plantilla en su propia cuenta.
4. Se aplican overrides y credenciales solo en el entorno del cliente.
5. Se registra la versión instalada en `clients/index.yaml`.
6. Se configura la rutina de verificación de actualizaciones.

---

## 4. Qué queda en cada lado

| Elemento                        | Dónde vive              | Quién es dueño |
|---------------------------------|-------------------------|---------------|
| Lógica, skills, instrucciones   | Repo maestro GitHub     | Bots2me       |
| Plantilla publicada             | GrokBot                 | Bots2me       |
| Copia instalada + memoria       | Cuenta del cliente      | Cliente       |
| Credenciales y overrides        | Entorno del cliente     | Cliente       |
| Índice de versiones             | Repo maestro (sin datos)| Bots2me       |

---

## 5. Patrón híbrido: Executor `core.md` vs. GitHub lazy-loading (`github.get_file`)

Para **Bots2me University** y el **Mercado de Bots**, los agentes con conocimiento extenso operan en dos capas:

| Capa | Ubicación | Qué contiene | Frecuencia de actualización | Acceso en runtime |
| :--- | :--- | :--- | :--- | :--- |
| **Executor (`core.md`)** | Runtime del agente (copia maestra en `agents/<agente>/core.md`) | Identidad, herramientas autorizadas, aislamiento de conectores, validaciones críticas y tabla de rutas de lazy-loading | Baja (solo cuando cambian reglas críticas, herramientas o versiones base) | Siempre cargado en memoria (baja latencia) |
| **GitHub (`*.md`)** | `mangoex/bots2me-agents` (`shared/` y `agents/<agente>/`) | Metodologías, rúbricas, checklists, pipelines, plantillas y formatos extensos | Alta (mejoras continuas sin redesplegar el Executor) | **Solo lectura** bajo demanda vía `github.get_file` |

### Flujo de actualización en modelo híbrido
1. **Cambios en conocimiento extenso (`shared/*.md` o skills `.md`):**
   - Se actualizan mediante PR y revisión en `main`.
   - Quedan disponibles de inmediato en la siguiente llamada `github.get_file` (solo lectura), sin reiniciar ni tocar el `core.md` del Executor.
2. **Cambios en `core.md` (herramientas, aislamiento, validaciones críticas o versiones base):**
   - Se actualizan primero en `agents/<agente>/core.md` dentro de GitHub.
   - Requieren revisión, aprobación humana y sincronización controlada hacia el Executor.

---

## 6. Beneficios de esta estructura

- Control total sobre la propiedad intelectual.
- Portabilidad (la lógica no depende de GrokBot).
- Actualizaciones controladas y auditables.
- Reutilización de mejoras entre clientes.
- Bajo costo operativo (no se construye plataforma propia).
- Escalable: se agregan agentes a la biblioteca sin cambiar el flujo.

---

**Bots2me**  
*Departamentos virtuales que trabajan mientras tú duermes.*