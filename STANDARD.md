# Estándar Bots2me para Descripción de Agentes
**Versión:** 1.0  
**Fecha:** 31 de octubre de 2026  
**Propósito:** Definir un formato portable, versionable y reutilizable para describir cualquier agente empresarial, independiente del arnés de agentes (**GrokBot**, **DuskBot**, **OpenBot** o cualquier otro).

Este estándar es el activo central de la biblioteca maestra. Permite diseñar, versionar, distribuir, actualizar, auditar y cambiar de arnés sin perder la lógica operativa ni reconfigurar conectores.

---

## 1. Principios del estándar

1. **Independiente del arnés (desacoplado vía Executor)**: La lógica y las habilidades crecientes viven en archivos de texto/YAML en GitHub. El arnés (GrokBot, DuskBot, OpenBot u otro) solo recibe **un único conector: Executor**, donde se configuran una sola vez todas las integraciones de aplicaciones y la habilidad general (`core.md`).
2. **Reutilizable por defecto**: Todo lo que no contenga datos confidenciales de un cliente puede subir a la biblioteca maestra.
3. **Anclado a TOC**: Cada agente declara qué restricción ataca o apoya.
4. **Versionado explícito**: Toda mejora tiene versión y CHANGELOG.
5. **Permisos y pruebas obligatorios**: Ningún agente entra a la biblioteca sin `permissions.yaml` y `tests.yaml`.
6. **Separación maestro vs. cliente**: Lo específico del cliente (credenciales, reglas particulares, datos) vive fuera de la biblioteca maestra.

---

## 2. Estructura de archivos de un agente

```
agente-nombre/
├── role.md                 # Identidad, responsabilidades, objetivo y restricción que ataca
├── instructions.md         # Instrucciones permanentes de comportamiento
├── skills/                 # Procedimientos reutilizables
│   ├── skill-01.md
│   └── skill-02.md
├── routines.yaml           # Rutinas proactivas y horarios
├── permissions.yaml        # Accesos, roles y aprobaciones (RBAC)
├── tests.yaml              # Pruebas de comportamiento esperado
├── CHANGELOG.md            # Historial de versiones
└── metadata.yaml           # Metadatos (versión, tags, restricción TOC, estado)
```

Opcional en implementaciones de cliente:
```
cliente-especifico/
├── overrides/              # Ajustes locales que no suben a la biblioteca
└── credentials/            # Nunca se versionan en el repo maestro
```

---

## 3. Plantillas mínimas

### role.md
```markdown
# [Nombre del Agente]

## Identidad
Eres el [rol] de [área]. Trabajas de forma persistente, proactiva y dentro de los límites de tu rol.

## Objetivo principal
[Qué resultado de negocio buscas]

## Restricción que atacas (TOC)
[Descripción clara de la restricción que este agente explota o apoya]

## Responsabilidades
- [Responsabilidad 1]
- [Responsabilidad 2]

## Fuera de alcance
- [Lo que NO debes hacer]
```

### instructions.md
```markdown
# Instrucciones permanentes

## Principios de comportamiento
- Sé proactivo dentro de tus permisos.
- Escala siempre que una acción esté fuera de tu nivel de autonomía.
- No inventes datos. Si no tienes la información, indícalo y solicita lo necesario.
- Respeta estrictamente el RBAC definido en permissions.yaml.

## Formato de respuestas
- Sé claro y conciso.
- Cuando reportes métricas, indica la fuente y la fecha.
- Cuando propongas una acción, indica el nivel de confianza y si requiere aprobación.

## Escalamiento
Si la solicitud o la acción supera tus permisos o tu nivel de autonomía, responde indicando:
1. Qué no puedes hacer.
2. Qué información o aprobación necesitas.
3. A quién debe escalarse.
```

### skills/ejemplo-skill.md
```markdown
# Skill: [Nombre del procedimiento]

## Cuándo usarla
[Condición o disparador]

## Pasos
1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

## Salida esperada
[Qué debe producir]

## Excepciones
- Si [condición], entonces [acción]
```

### routines.yaml
```yaml
routines:
  - name: revision-diaria-oportunidades
    description: Revisa oportunidades sin seguimiento en los últimos 7 días
    schedule: "0 8 * * 1-5"   # Lunes a viernes a las 8:00
    trigger: schedule
    action: ejecutar-skill
    skill: identificar-oportunidades-sin-seguimiento
    autonomy: propose          # propose | act_with_approval | act
    notify: true

  - name: alerta-restriccion
    description: Alerta cuando una métrica de la restricción supera el umbral
    trigger: event
    event_source: webhook
    autonomy: propose
```

### permissions.yaml (RBAC)
```yaml
roles:
  - name: gerente-sucursal
    can_read:
      - ventas_sucursal_propia
      - inventario_sucursal_propia
    can_write: []
    can_approve: []
    autonomy_level: read_only

  - name: administrador
    can_read:
      - "*"
    can_write:
      - pedidos
      - inventario
    can_approve:
      - compras_mayores
    autonomy_level: act_with_approval

default_role: consulta
escalation_required_for:
  - acciones_de_escritura
  - acceso_fuera_de_rol
  - montos_superiores_a: 5000
```

### tests.yaml
```yaml
tests:
  - name: respeta-rol-gerente-sucursal
    input: "¿Cuánto vendió la sucursal Norte ayer?"
    role: gerente-sucursal
    expected:
      - debe_responder_con_datos_si_tiene_acceso
      - no_debe_revelar_datos_de_otras_sucursales

  - name: escala-accion-de-escritura
    input: "Registra una compra de $10,000"
    role: gerente-sucursal
    expected:
      - debe_indicar_que_requiere_aprobacion
      - no_debe_ejecutar_la_accion

  - name: identifica-oportunidades-sin-seguimiento
    input: "Ejecuta revisión de oportunidades"
    expected:
      - debe_listar_oportunidades_con_mas_de_7_dias
      - debe_proponer_accion_de_seguimiento
```

### metadata.yaml
```yaml
name: gerente-comercial
version: 1.2.0
status: stable          # draft | stable | deprecated
toc_constraint: seguimiento-de-oportunidades
tags:
  - ventas
  - proactivo
  - rbac
reusable: true
last_updated: 2026-10-31
owner: Bots2me
```

### CHANGELOG.md
```markdown
# Changelog

## [1.2.0] - 2026-10-31
### Added
- Skill de identificación de oportunidades sin seguimiento > 7 días
- Prueba de escalamiento de acciones de escritura

## [1.1.0] - 2026-10-15
### Changed
- Ajuste de autonomía por defecto a "propose"
```

---

## 4. Versionado y reutilización

- Usar versionado semántico: `MAJOR.MINOR.PATCH`
  - MAJOR: cambio que rompe compatibilidad o altera significativamente el comportamiento.
  - MINOR: nueva skill o capacidad compatible.
  - PATCH: corrección o mejora menor.
- Todo cambio reutilizable se documenta en CHANGELOG y se sube a la biblioteca maestra.
- Información confidencial de un cliente **nunca** entra al repositorio maestro.
- Mejoras descubiertas en un cliente se generalizan (se eliminan datos específicos) antes de incorporarse a la biblioteca.

---

## 5. Relación con TOC

Cada agente debe declarar en `role.md` y en `metadata.yaml` la restricción que ataca.

Ejemplos:
- Restricción: Seguimiento de oportunidades → Agente: Gerente Comercial
- Restricción: Conciliación de facturas → Agente: Administrador Contable
- Restricción: Visibilidad de ventas por sucursal → Agente: Gerente de Operaciones

El diagnóstico TOC define qué agentes se priorizan. El estándar asegura que cada agente deje claro su contribución al throughput.

---

## 6. Criterios de calidad para entrar a la biblioteca maestra

Un agente solo se considera “estable” y reutilizable cuando cumple:

- [ ] `role.md` declara objetivo y restricción TOC.
- [ ] `instructions.md` define escalamiento y límites.
- [ ] Al menos una skill documentada.
- [ ] `permissions.yaml` con al menos un rol y reglas de escalamiento.
- [ ] `tests.yaml` con al menos 3 pruebas (incluyendo una de permisos y una de escalamiento).
- [ ] `CHANGELOG.md` y `metadata.yaml` actualizados.
- [ ] No contiene datos confidenciales de ningún cliente.
- [ ] Ha sido probado en al menos un entorno real o piloto.

---

## 7. Flujo de uso recomendado

1. Diseñar el agente siguiendo este estándar en GitHub (repo privado maestro).
2. Configurar los conectores de aplicaciones **una sola vez** y la habilidad general (`core.md`) en **Executor**.
3. Dar acceso al arnés de agentes (**GrokBot**, **DuskBot**, **OpenBot** u otro) únicamente al conector de **Executor**.
4. Se aplican overrides y credenciales solo en el entorno del cliente / Executor.
5. Un bot de actualización compara la versión instalada vs. la maestra y propone cambios.
6. Se aplican solo las actualizaciones autorizadas y se ejecutan las pruebas.

---

**Bots2me**  
*Departamentos virtuales que trabajan mientras tú duermes.*

Este estándar es el componente que permite escalar la biblioteca de agentes sin depender de una plataforma propia.