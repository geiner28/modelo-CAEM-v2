# Modelo de datos v2 — `datos/modelo-v2/`

Este documento explica **cómo está organizada la información** de los oficios de embargo en este modelo. Está pensado para que cualquier persona entienda **qué tablas hay, qué guarda cada una y cómo se conectan entre sí**.

---

## 1. Idea general

La información gira alrededor de **un concepto central: el oficio**.

Un **oficio** es un documento que envía una entidad (un juzgado, una alcaldía, la DIAN…) a un **banco**, ordenándole embargar a una o varias personas o empresas (los **demandados**).

A partir de eso, las tablas se dividen en tres grupos:

1. **Tabla de hechos** (`fact_oficios`): un registro por cada oficio recibido.
2. **Catálogos** (las `dim_…`): listas de referencia que el oficio usa (departamentos, municipios, entidades, bancos, demandados).
3. **Tabla puente** (`bridge_oficio_demandado`): conecta cada oficio con todos sus demandados.

```
              ┌────────── ¿De dónde viene? ──────────┐
              │  dim_entidades  (juzgado, alcaldía)  │
              │  dim_municipios / dim_departamentos  │
              └──────────────────┬───────────────────┘
                                 │
                                 ▼
         ┌─────────────────── fact_oficios ────────────────────┐
         │   El oficio en sí: número, fecha, monto, estado…    │
         └───────────────┬───────────────────────┬─────────────┘
                         │                       │
                         ▼                       ▼
              ┌──────────────────┐   ┌────────────────────────────┐
              │ dim_entidad_     │   │ bridge_oficio_demandado    │
              │ bancaria         │   │ (los demandados del oficio)│
              │ ¿A qué banco?    │   └────────────┬───────────────┘
              └──────────────────┘                │
                                                  ▼
                                        ┌────────────────────┐
                                        │  dim_demandados    │
                                        │ (cédula, nombre…)  │
                                        └────────────────────┘
```

---

## 2. Las tablas, una por una

### 🟦 `fact_oficios` — los oficios
**916.425 registros. Un registro = un oficio.**

Aquí vive cada oficio con sus datos básicos: quién lo envió, a qué banco, cuándo, por cuánto, en qué estado está.

| Campo | Qué guarda |
|---|---|
| `oficio_id` | Identificador único del oficio. |
| `entidad_remitente_id` | Quién envía el oficio → conecta con **`dim_entidades`**. |
| `entidad_bancaria_id` | A qué banco va dirigido → conecta con **`dim_entidad_bancaria`**. |
| `municipio_id` / `departamento_id` | Lugar de origen del oficio → conectan con **`dim_municipios`** y **`dim_departamentos`**. |
| `numero_oficio` | Número del oficio según el remitente. |
| `fecha_oficio` | Fecha en que se emitió. |
| `fecha_recepcion` | Fecha en que el banco lo recibió. |
| `estado` | Estado del oficio (procesado, pendiente, etc.). |
| `titulo_embargo` / `titulo_orden` | Tipo de embargo y tipo de orden. |
| `monto` | Monto total del oficio. |
| `direccion_remitente`, `correo_remitente` | Datos de contacto del remitente. |
| `nombre_funcionario` | Funcionario que firma el oficio. |
| `referencia` / `expediente` | Referencias internas del remitente. |
| `created_at` / `confirmed_at` / `processed_at` | Cuándo se creó, confirmó y procesó. |

> 💡 **Importante:** este oficio **NO** dice aquí mismo a quién embargar. Esa información (los demandados) está en otra tabla, porque un oficio puede tener muchos demandados.

---

### 🟪 `dim_demandados` — las personas y empresas demandadas
**935.447 registros. Un registro = una cédula o un NIT único.**

Es el catálogo único de **a quién** se ha querido embargar alguna vez.

| Campo | Qué guarda |
|---|---|
| `demandado_id` | ID interno (numérico) que usa este modelo. |
| `id_demandado` | Cédula o NIT real. |
| `tipo_id_demandado` | Si es Cédula, NIT, Cédula de Extranjería, etc. |
| `nombre_demandado` | Nombre de la persona o empresa. |
| `nombre_normalizado` | Nombre simplificado (sin tildes, en mayúsculas) para buscar más fácil. |
| `es_persona_juridica` | `1` si es empresa (NIT), `0` si es persona natural. |
| `total_oficios` | Cuántos oficios tiene esa persona o empresa. |

---

### 🟧 `bridge_oficio_demandado` — el puente entre oficio y demandado
**2.156.936 registros.**

Esta es la tabla que **conecta** los oficios con los demandados. Existe porque **un oficio puede tener varios demandados**, y a la vez **un demandado puede aparecer en varios oficios**.

| Campo | Qué guarda |
|---|---|
| `oficio_id` | A qué oficio pertenece → conecta con **`fact_oficios`**. |
| `demandado_id` | A qué demandado se refiere → conecta con **`dim_demandados`**. |
| `id_demandado` | Cédula o NIT (repetido aquí para no tener que hacer el cruce). |
| `nombre_demandado_raw` | El nombre tal como vino escrito en ese oficio (puede tener errores de digitación). |
| `monto_a_embargar` | Cuánto se le quería embargar a ese demandado en ese oficio. |
| `monto_embargado` | Cuánto se le pudo embargar realmente. |
| `embargabilidad` | Si era embargable o no. |
| `es_cliente` | Si esa persona era cliente del banco. |
| `estado_demandado` | Estado del trámite para ese demandado. |
| `tipo_carta` | Tipo de respuesta que se generó. |

> 💡 **Cómo leerlo:** si un oficio embarga a 3 personas, en esta tabla aparecen **3 filas** con el mismo `oficio_id` y diferente `demandado_id`.

---

### 🟩 `dim_entidades` — quién envía los oficios
**8.584 registros.** Catálogo único de las entidades remitentes (juzgados, oficinas de cobro coactivo, etc.) ya unificadas (sin nombres duplicados).

Campos clave: `nombre_real`, `tipo` (judicial / coactiva), `nit`, `email`, `direccion`, `telefono`, `municipio_id`, `departamento_id`.

#### 🟩 Subtipos especializados
- **`dim_entidades_coactivas` (2.021)**: información extra solo aplicable a entes de cobro coactivo (DIAN, alcaldías, etc.).
- **`dim_entidades_judiciales` (6.578)**: información extra solo aplicable a juzgados (jurisdicción, distrito, circuito, despacho, juez…).

Ambas se conectan con `dim_entidades` por `entidad_id`. Es como una "ficha extendida" para esos dos tipos.

#### 🟩 `dim_variantes` — alias de las entidades
**38.289 registros.** Guarda las distintas formas en que aparece escrita una entidad en los oficios (ejemplo: "JUZGADO 1 CIVIL", "JDO 1° CIVIL", "JUZGADO PRIMERO CIVIL"). Todas apuntan a una misma `entidad_id` ya normalizada.

---

### 🟨 `dim_entidad_bancaria` — los bancos destinatarios
**6 registros.** Lista de los bancos a los que llegan los oficios.

Campos: `entidad_bancaria_id`, `nombre`.

---

### 🟥 `dim_departamentos` y `dim_municipios` — geografía
- **`dim_departamentos` (33)**: lista de departamentos de Colombia. Campos: `departamento_id`, `nombre`.
- **`dim_municipios` (1.104)**: municipios. Campos: `municipio_id`, `nombre`, `departamento_id` (cada municipio pertenece a un departamento).

---

## 3. Cómo se conectan las tablas

```
                  ┌──────────────────┐
                  │ dim_departamentos│
                  └────────┬─────────┘
                           │ contiene
                           ▼
                  ┌──────────────────┐
                  │  dim_municipios  │
                  └────────┬─────────┘
                           │ ubica a
                           ▼
                  ┌──────────────────┐         ┌──────────────────┐
                  │  dim_entidades   │◄────────│  dim_variantes   │
                  │  (remitentes)    │  alias  └──────────────────┘
                  └────────┬─────────┘
            extiende a │   │ extiende a
   ┌───────────────────┘   └───────────────────┐
   ▼                                           ▼
┌──────────────────────┐                 ┌──────────────────────┐
│ dim_entidades_       │                 │ dim_entidades_       │
│ coactivas            │                 │ judiciales           │
└──────────────────────┘                 └──────────────────────┘

                      ┌──────────────────┐
                      │   fact_oficios   │
                      │   (el oficio)    │
                      └─┬──────────┬─────┘
   envío del oficio ────┘          └──── recibe el oficio
            ▲                                       ▼
            │                          ┌──────────────────────┐
   se conecta con dim_entidades        │ dim_entidad_bancaria │
   (vía entidad_remitente_id)          │  (banco destinatario)│
                                       └──────────────────────┘

                      ┌──────────────────────────┐
                      │ bridge_oficio_demandado  │
                      │  (los demandados de cada │
                      │   oficio, uno por fila)  │
                      └─┬─────────────────┬──────┘
                        │                 │
                        ▼                 ▼
                ┌────────────┐    ┌────────────────┐
                │fact_oficios│    │ dim_demandados │
                └────────────┘    └────────────────┘
```

### Reglas de conexión en palabras

- Un **oficio** (`fact_oficios`) tiene **un remitente** (`dim_entidades`) y **un banco destinatario** (`dim_entidad_bancaria`).
- Un **oficio** tiene **muchos demandados** → eso vive en `bridge_oficio_demandado`.
- Un **demandado** (`dim_demandados`) puede aparecer en **muchos oficios** → también vía `bridge_oficio_demandado`.
- Una **entidad remitente** vive en uno o dos catálogos extendidos (`coactivas` o `judiciales`) según su tipo.
- Una **entidad** puede aparecer escrita de muchas formas distintas → eso vive en `dim_variantes`.
- Un **municipio** pertenece a un **departamento**.

---

## 4. Ejemplo práctico

Imaginá un oficio del **Juzgado 5 Civil de Medellín** dirigido al **Banco X**, que ordena embargar a **María, Pedro y la empresa ACME S.A.** por un total de **$30.000.000**.

En el modelo se ve así:

**`fact_oficios`** (1 fila)
| oficio_id | entidad_remitente_id | entidad_bancaria_id | monto | municipio_id |
|---|---|---|---|---|
| 12345 | 7788 (Juzgado 5 Civil) | 2 (Banco X) | 30.000.000 | 234 (Medellín) |

**`bridge_oficio_demandado`** (3 filas, una por demandado)
| oficio_id | demandado_id | nombre_demandado_raw | monto_a_embargar |
|---|---|---|---|
| 12345 | 1001 | MARIA PEREZ | 10.000.000 |
| 12345 | 1002 | PEDRO GOMEZ | 10.000.000 |
| 12345 | 1003 | ACME S A | 10.000.000 |

**`dim_demandados`** (3 fichas)
| demandado_id | id_demandado | nombre_demandado | es_persona_juridica |
|---|---|---|---|
| 1001 | 43.111.222 | María Pérez | 0 |
| 1002 | 71.333.444 | Pedro Gómez | 0 |
| 1003 | 900.555.666 | ACME S.A. | 1 |

Si después llega **otro oficio** que también demanda a María, no se crea otra ficha en `dim_demandados`: se agrega una fila más en `bridge_oficio_demandado` con su `demandado_id` (`1001`).

---

## 5. Resumen de tablas y tamaños

| Tabla | Filas | Función |
|---|---:|---|
| `fact_oficios` | 916.425 | Los oficios |
| `bridge_oficio_demandado` | 2.156.936 | Conecta oficios con demandados |
| `dim_demandados` | 935.447 | Personas y empresas demandadas |
| `dim_entidades` | 8.584 | Quién envía los oficios |
| `dim_entidades_coactivas` | 2.021 | Ficha extendida (entes coactivos) |
| `dim_entidades_judiciales` | 6.578 | Ficha extendida (juzgados) |
| `dim_variantes` | 38.289 | Alias / formas en que se escribe cada entidad |
| `dim_entidad_bancaria` | 6 | Bancos que reciben los oficios |
| `dim_municipios` | 1.104 | Municipios de Colombia |
| `dim_departamentos` | 33 | Departamentos de Colombia |

---

## 6. Diferencia clave con el modelo anterior

En el modelo anterior, los datos del demandado vivían **dentro de `fact_oficios`**, así que solo cabía **uno por oficio**. Como en realidad un oficio puede tener varios, se perdían los demás.

En este modelo:

- `fact_oficios` ya **no** guarda el demandado.
- Se creó la tabla `dim_demandados` para listar a las personas/empresas una sola vez.
- Se creó `bridge_oficio_demandado` para registrar **todas** las apariciones de cada demandado en cada oficio.

Resultado: pasamos de ver ~393.000 demandados a ver los **935.447** reales, y todas sus 2,16 millones de apariciones.
