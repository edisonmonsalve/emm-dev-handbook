# Auditoría de modificaciones en cotizaciones

## 1. Contexto

Se implementó un mecanismo de auditoría para registrar las modificaciones realizadas sobre una cotización existente.

El objetivo es mantener trazabilidad de los cambios, identificando:

- Qué información fue modificada.
- Cuál era el valor anterior.
- Cuál es el valor nuevo.
- Qué usuario realizó la modificación.
- Cuándo ocurrió el cambio.

La auditoría es independiente del historial de transiciones de estado.

## 2. Diferencia entre historial y auditoría

El sistema utiliza dos mecanismos:

| Característica | Historial de estados | Auditoría de modificaciones |
|---|---|---|
| Tabla | `quote_status_history` | `quote_audit_log` |
| Propósito | Registrar transiciones | Registrar cambios de información |
| Ejemplo | Borrador → Enviado | Cantidad: 1 → 2 |
| Actor | Usuario responsable | Usuario responsable |
| Fecha | Sí | Sí |

Esta separación permite mantener responsabilidades específicas y evitar mezclar eventos de naturaleza diferente.

## 3. Arquitectura

La auditoría se implementó dentro del dominio de cotizaciones.

Estructura involucrada:

```text
modules/
└── quotes/
    ├── quotes.controller.ts
    ├── quotes.routes.ts
    ├── quotes.service.ts
    ├── quotes.queries.ts
    └── audit/
        ├── quote-audit.service.ts
        ├── quote-audit.queries.ts
        └── quote-audit.types.ts
```

### Responsabilidades

**quotes.service.ts**
- Coordina la actualización.
- Obtiene los datos anteriores.
- Ejecuta las modificaciones.
- Obtiene o construye los datos nuevos.
- Invoca el servicio de auditoría.
- Controla la transacción.

**quote-audit.service.ts**
- Compara los datos anteriores y nuevos.
- Identifica las diferencias.
- Evita registros cuando no existen cambios.
- Solicita el almacenamiento de la auditoría.

**quote-audit.queries.ts**
- Consulta los datos necesarios para construir snapshots.
- Inserta los registros de auditoría.

**quote-audit.types.ts**
- Define los tipos de datos utilizados por el servicio.

## 4. Conceptos técnicos aplicados

### 4.1. Snapshot

Un snapshot es una representación de los datos de una entidad en un momento determinado.

En esta implementación se utilizan dos snapshots:

- `previous`: representa el estado anterior de la cotización.
- `current`: representa el estado después de la modificación.

La comparación de ambos permite identificar las diferencias.

### 4.2. Comparación de cambios

El servicio compara los campos del encabezado y las líneas de la cotización.

Ejemplo conceptual:

```json
{
  "customer_nombre": {
    "old": "Cliente original",
    "new": "Cliente actualizado"
  },
  "items": {
    "old": [
      {
        "product_id": 1,
        "cantidad": 1
      }
    ],
    "new": [
      {
        "product_id": 1,
        "cantidad": 2
      }
    ]
  }
}
```

La información se almacena en formato JSON dentro de `quote_audit_log`.

### 4.3. Normalización

Antes de comparar valores es importante considerar que los datos pueden tener representaciones diferentes.

Por ejemplo:

- `100` como número.
- `"100"` como cadena.
- Valores `null`.
- Cadenas vacías.
- Fechas provenientes de la base de datos.

La normalización permite evitar que diferencias de representación sean interpretadas incorrectamente como modificaciones reales.

### 4.4. Transacciones

Uno de los principios más importantes de esta implementación es que la actualización y su auditoría deben ejecutarse dentro de la misma transacción.

Flujo conceptual:

```text
BEGIN TRANSACTION
       |
       v
Obtener snapshot anterior
       |
       v
Actualizar encabezado
       |
       v
Reemplazar líneas
       |
       v
Construir snapshot nuevo
       |
       v
Comparar cambios
       |
       v
¿Existen cambios?
   /          \
  Sí           No
  |             |
  v             |
Insertar        |
auditoría       |
  |             |
  +------<------+
       |
       v
COMMIT
```

Si ocurre un error durante la auditoría, se ejecuta `ROLLBACK`.

Esto evita que la cotización quede modificada sin su correspondiente registro de auditoría.

## 5. Reglas de negocio

1. Solo se auditan modificaciones de cotizaciones existentes.
2. Se registra el usuario responsable.
3. Se conservan los valores anteriores y nuevos.
4. Las actualizaciones sin cambios no generan registros.
5. Las operaciones no autorizadas no generan auditoría.
6. Si falla la auditoría, se revierte la actualización.
7. El historial de estados permanece independiente.
8. No se deben almacenar contraseñas, tokens ni otros secretos.

## 6. Pruebas automatizadas

Se agregaron cuatro pruebas específicas:

| Prueba | Resultado esperado |
|---|---|
| Modificación de cotización | Registra los cambios |
| Actualización sin diferencias | No genera auditoría |
| Fallo al insertar auditoría | Revierte la actualización |
| Usuario sin permisos | No modifica ni genera registros |

También se conservaron las pruebas existentes.

**Resultado de la ejecución: 28 pruebas aprobadas.**

- Borradores: 10.
- Transiciones de estado: 8.
- Historial de estados: 6.
- Auditoría de modificaciones: 4.

## 7. Flujo de trabajo utilizado

La implementación siguió el flujo:

```text
Issue
  |
  v
Feature Branch
  |
  v
Implementación
  |
  v
Pruebas automatizadas
  |
  v
Commit
  |
  v
Pull Request
  |
  v
Revisión
  |
  v
Merge a main
```

Esto permite trabajar con cambios delimitados, verificar su comportamiento y mantener un historial claro de desarrollo.

## 8. Aprendizajes

Esta implementación permitió practicar:

- Arquitectura modular.
- Separación de responsabilidades.
- Servicios y consultas SQL.
- Tipado con TypeScript.
- Comparación de estructuras de datos.
- Persistencia de información JSON.
- Transacciones SQL.
- Manejo de errores y rollback.
- Pruebas de integración.
- Git, ramas y Pull Requests.

## 9. Posibles mejoras futuras

Estas mejoras no forman parte de la implementación actual:

- Crear un endpoint de consulta de auditoría.
- Implementar una vista de auditoría en el frontend.
- Incorporar filtros por usuario, fecha y campo modificado.
- Facilitar la reconstrucción de versiones anteriores.
- Definir políticas de retención de registros.

---

**Estado:** Implementado y mergeado en `main`.

**Proyecto:** `aplicacion-prueba`.

**Módulo:** Cotizaciones (`quotes`).
