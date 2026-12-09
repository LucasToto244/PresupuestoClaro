# PresupuestoClaro

Proyecto Integrador de Programación Web I — Tecnicatura Universitaria en Programación de Sistemas, UCES (2C 2026). Prof. Lic. Guido Varela Coletta.

| Dato | Valor |
|---|---|
| Sitio desplegado | (completar: URL del deploy) |
| Repositorio | (completar: URL pública de GitHub) |
| Integrantes | (completar) |

## Parte 1 — Resumen general

### 1. La idea

PresupuestoClaro es el sitio web de un pequeño equipo freelance de soporte y desarrollo IT. Un cliente que necesita un servicio técnico (redes, soporte, desarrollo a medida) normalmente no puede estimar cuánto le va a costar sin escribir antes por WhatsApp o mail. El sitio resuelve esa primera estimación en la propia página: el visitante arma una **agenda de presupuesto editable**, eligiendo servicios de un catálogo con tarifa por hora (o cargando uno propio), indicando horas y prioridad, y obtiene al instante el total en pesos y su equivalente en dólares, calculado con la cotización en vivo de una API pública.

### 2. A quién está dirigido

Pensamos el sitio para dos perfiles. Marina, de 34 años, dueña de un comercio de barrio, necesita modernizar su sistema de facturación y no sabe qué presupuesto manejar; usa el celular como dispositivo principal, por eso el sitio es adaptable y tiene menú hamburguesa táctil. Diego, de 29 años, es encargado de sistemas en una pyme, compara proveedores rápido desde la notebook y quiere armar una idea de costos sin escribir un mail primero; le resulta útil ver el total también en dólares para comparar con proveedores que cotizan en esa moneda.

### 3. Qué ofrece el sitio

| Página | Qué hace |
|---|---|
| `index.html` | Presenta la propuesta de valor, tres razones para trabajar con el equipo y un acceso directo a Servicios. |
| `servicios.html` | Catálogo con buscador en tiempo real y la agenda de presupuesto con total en pesos y en dólares. |
| `contacto.html` | Formulario de contacto con validación visual en tiempo real y mensaje de confirmación. |

### 4. Cómo está hecho

El sitio es 100 % estático y está hecho con HTML5, CSS3 y JavaScript puro, sin frameworks ni librerías. Son tres páginas HTML, una hoja de estilos y un archivo de JavaScript, cada uno con su responsabilidad: el HTML da la estructura, el CSS la presentación y el JavaScript el comportamiento. Las ilustraciones son SVG propios. El servidor solo entrega los archivos; todos los cálculos ocurren en el navegador, que además hace una única consulta extra a una API pública para traer la cotización del dólar.

### 5. La API pública en una mirada

El sitio consume **DolarApi.com** (`GET https://dolarapi.com/v1/dolares`), una API gratuita, sin clave y con CORS habilitado. Se eligió porque el sitio arma presupuestos en pesos argentinos y el dólar es la referencia habitual de precios de servicios IT. Con la respuesta en JSON, el sitio llena un selector con los tipos de dólar (Oficial, Blue, etc.), muestra a cuánto se calcula la conversión y presenta el total final en US$. Si la API no responde, el resto del sitio sigue funcionando.

### 6. Cumplimiento de los requisitos del Proyecto Integrador

| Requisito de la consigna | Cómo se cumple |
|---|---|
| Sitio multipágina, mínimo 3 HTML interconectados | `index.html`, `servicios.html` y `contacto.html`, enlazados por el menú y el mapa del sitio. |
| Separación estricta HTML5 / CSS3 / JavaScript | Estructura en los HTML, presentación en `style.css` y comportamiento en `funciones.js`, sin estilos ni eventos inline. |
| API pública con `fetch` y `async/await`, JSON inyectado en el DOM | Consumo de DolarApi.com en `cargarCotizaciones()`; las cotizaciones se inyectan en el selector y en el desglose del presupuesto. |
| Exposición oral de máximo 5 minutos con demo en vivo | Guion sugerido en la sección 16. |
| Entrega: PDF, repositorio con README y sitio desplegado | Este documento (PDF y README.md) y el deploy descripto en la sección 15. |

<!-- pagebreak -->

## Parte 2 — Detalle técnico

### 7. Objetivos del sistema

El **objetivo general** es presentar los servicios del equipo y permitir que un visitante arme una estimación de presupuesto propia, en pesos y en dólares, de forma simple, antes de contactarse. Los **objetivos específicos** son cuatro: comunicar con claridad qué servicios se ofrecen y a quién, con un buscador que filtra el catálogo en tiempo real; permitir armar y editar una agenda de ítems con tarifa por hora, recargo según prioridad y total recalculado automáticamente; facilitar el contacto con un formulario accesible, con validación nativa y visual en tiempo real; e integrar datos en tiempo real desde una API pública para expresar el total también en dólares.

### 8. Estructura de archivos

```
PresupuestoClaro/
├── index.html
├── servicios.html
├── contacto.html
├── README.md
└── recursos/
    ├── style.css
    ├── funciones.js
    └── imagenes/
        ├── inicio-agenda.svg
        ├── servicio-redes.svg
        ├── servicio-soporte.svg
        ├── servicio-desarrollo.svg
        └── contacto.svg
```

Todas las imágenes son ilustraciones propias en SVG: vectoriales, livianas y sin dependencias externas.

### 9. Qué se usó en cada parte

#### 9.1 HTML (estructura)

Las tres páginas comparten la misma estructura semántica: `header` con `nav` (menú y botón hamburguesa), `main` con `section`, `article` y `aside`, y `footer` con tres columnas (marca, redes, mapa del sitio). Cada página enlaza `recursos/style.css` en el `head` y carga `recursos/funciones.js` al final del `body`.

| Página | Contenido y recursos HTML |
|---|---|
| `index.html` | Sección de inicio con propuesta de valor, llamado a la acción (`a.boton`) e ilustración (`img` con `alt`, `width` y `height`). Tres `article` con "Por qué trabajar con nosotros" y un bloque de cierre que enlaza a Servicios. |
| `servicios.html` | `input type="search"` para el buscador, tres tarjetas `article` de servicios y la agenda de presupuesto: `select` de servicios, `input type="number"` de horas, `select` de prioridad, campos extra para ítems personalizados, desglose de totales, selector de tipo de dólar y total en dólares. Incluye un `aside` "Cómo funciona". |
| `contacto.html` | `form` con `label for`, `input type="text"`, `type="email"`, `type="tel"`, `textarea`, atributos `required` y `placeholder`, y un `p role="status"` para el mensaje de confirmación. |

En accesibilidad se usan `lang="es"`, `alt` en todas las imágenes, un `label` asociado a cada campo, `aria-label`, `aria-expanded` y `aria-controls` en el botón del menú, `aria-current="page"` en el enlace de la página activa y `role="status"` en los mensajes dinámicos.

#### 9.2 CSS (presentación) — `recursos/style.css`

La hoja de estilos usa variables CSS en `:root` para la paleta de colores (`--ink`, `--paper`, `--accent`, `--sky`, `--line`), un reset con `box-sizing: border-box` y tipografía serif para los títulos y sans-serif para el cuerpo. El diseño se arma con Flexbox en el menú, el bloque de inicio, las columnas principal y lateral, las tarjetas, el footer, las filas de la agenda y el selector de dólar. La adaptabilidad se resuelve con dos breakpoints: `max-width: 720px` (tablet, las columnas se apilan) y `max-width: 480px` (smartphone, menú hamburguesa y footer en una columna).

Hay clases para los estados de validación (`.campo-ok` en verde y `.campo-error` en rojo), una clase `.oculto` que JavaScript usa para mostrar y ocultar elementos, clases utilitarias (`.sin-borde-superior`, `.separado-abajo`, `.imagen-contacto`) que reemplazan los estilos inline, las variantes de fila de la agenda según prioridad (`.fila-urgente`, `.fila-baja`, `.fila-normal`) y las clases del bloque del dólar (`.agenda-dolar`, `.agenda-actualizar`, `.agenda-cotizacion`, `.cotizacion-error`, `.agenda-total-usd`). La interacción visual usa `:hover` y `transition`.

#### 9.3 JavaScript (comportamiento) — `recursos/funciones.js`

Toda la lógica está en JavaScript puro y no usa atributos de evento inline: los escuchas se asignan con `addEventListener` dentro de `iniciar()`, que se dispara con el evento `load` para garantizar que el DOM esté cargado. `iniciar()` llama a un módulo por funcionalidad, y cada módulo verifica que sus elementos existan, así el mismo archivo se carga en las tres páginas.

| Módulo | Evento | Funciones principales | Qué hace |
|---|---|---|---|
| Menú móvil | `click` | `iniciarMenu`, `toggleMenu` | El botón hamburguesa alterna la clase `activo` con `classList.toggle` y actualiza `aria-expanded`. |
| Validación del formulario | `input`, `change`, `submit` | `iniciarFormulario`, `esCampoValido`, `validarCampo`, `enviarFormulario` | Marca cada campo en verde o rojo. El teléfono es opcional pero, si se completa, debe tener formato válido (expresión regular). Al enviar un formulario correcto muestra la confirmación y lo limpia, usando `preventDefault` y `checkValidity`. |
| Buscador de servicios | `input` | `iniciarBuscador`, `filtrarServicios` | Un bucle `for` recorre las tarjetas y oculta las que no contienen el texto buscado; si ninguna coincide, muestra un aviso. |
| Agenda de presupuesto | `click`, `change` | `iniciarAgenda`, `cargarCatalogo`, `agregarItem`, `quitarItem`, `renderizarAgenda`, `factorPrioridad`, `formatearPesos` | Arreglos de objetos (`catalogo` y `agenda`), manipulación del DOM con `createElement` y `appendChild`, delegación de eventos para el botón "Quitar", `if / else if` para el recargo y bucles `for` para los totales. |
| Cotización del dólar (API) | `load`, `change`, `click` | `iniciarDolar`, `cargarCotizaciones`, `filtrarCotizaciones`, `llenarSelectDolar`, `cambiarCotizacion`, `actualizarDolares` | `fetch` con `async/await` y `try/catch/finally`: pide el JSON a DolarApi.com, llena el selector y recalcula el total en US$. Ver sección 10. |

### 10. Integración de la API pública (DolarApi.com)

| Dato | Detalle |
|---|---|
| API | DolarApi.com, región Argentina |
| Endpoint | `GET https://dolarapi.com/v1/dolares` |
| Autenticación | Ninguna (sin clave) |
| CORS | Habilitado: se consume directo desde el navegador |
| Formato | JSON: un arreglo con un objeto por tipo de dólar (oficial, blue, bolsa, contado con liqui, mayorista, cripto, etc.) |
| Campos usados | `moneda` (se filtra "USD"), `casa` (identificador), `nombre` (texto visible), `venta` (precio de conversión) y `fechaActualizacion` (se muestra al usuario) |

Ejemplo de un elemento de la respuesta (los valores cambian con el mercado):

```json
{
  "moneda": "USD",
  "casa": "oficial",
  "nombre": "Oficial",
  "compra": 1400,
  "venta": 1450,
  "fechaActualizacion": "2026-12-09T13:30:00.000Z"
}
```

**Flujo en el código**

1. Al cargar `servicios.html`, `iniciarDolar()` registra los eventos del selector y del botón "Actualizar cotización" y llama a `cargarCotizaciones()`.
2. `cargarCotizaciones()` es una función `async`: ejecuta `await fetch(URL_API_DOLAR)`, verifica `respuesta.ok` y procesa el cuerpo con `await respuesta.json()`.
3. `filtrarCotizaciones()` recorre el arreglo con un bucle `for` y conserva solo los objetos en USD con un precio de venta numérico mayor a cero.
4. `llenarSelectDolar()` inyecta en el DOM, con `createElement` y `appendChild`, una opción por cada tipo de dólar (por ejemplo "Oficial — $1.450,00") y conserva la selección al actualizar. Por defecto elige el dólar Oficial.
5. `actualizarDolares()` muestra a cuánto se calcula (cotización y tipo de dólar en el desglose, más un texto con la fecha de actualización) y el total final en US$.
6. Cada vez que se agrega o quita un ítem, o se cambia el tipo de dólar, el total en US$ se recalcula en el cliente sin nuevas peticiones. Solo el botón "Actualizar cotización" vuelve a consultar la API.

**Fórmula.** Total en US$ = total en pesos ÷ precio de venta del dólar elegido. Se usa el precio de venta porque es el valor al que se compran dólares con pesos. Con la agenda inicial: $171.800 ÷ $1.450,00 = US$ 118,48. Los montos se formatean con `toLocaleString('es-AR')`: pesos sin decimales y cotización y dólares con dos decimales.

**Manejo de errores.** La llamada está envuelta en `try/catch/finally`. Si la API no responde, devuelve un estado distinto de 200 o un JSON inesperado, el selector queda deshabilitado con el texto "Cotización no disponible", se muestra un mensaje en rojo que aclara que el total en pesos sigue funcionando, el total en dólares queda en "—" y el botón "Actualizar cotización" permite reintentar. El resto del sitio no depende de la API.

### 11. Lógica de la calculadora de presupuestos

El catálogo es un arreglo `catalogo` de objetos `{ nombre, tarifa }` con 11 servicios y su tarifa por hora en pesos; llena el `select` y suma la opción "Otro (personalizado)", que habilita campos de nombre y tarifa propios. Las tarifas son valores de ejemplo y se ajustan en ese arreglo. El recargo por prioridad se resuelve con `if / else if` en `factorPrioridad`: Urgente ×1,30, Normal ×1,00 y Baja ×0,90. El subtotal de cada ítem es tarifa × horas × factor de prioridad, y un bucle `for` acumula las horas totales, el subtotal base y el total final; el recargo o descuento neto es la diferencia entre el total final y el subtotal base. Al agregar un ítem, el nombre no puede estar vacío y las horas y la tarifa deben ser mayores o iguales a 1; los campos incorrectos se marcan en rojo.

### 12. Arquitectura cliente-servidor

Los archivos del sitio los entrega un servidor web (Apache local con MAMP durante el desarrollo y un hosting estático en la versión publicada), y la cotización del dólar se pide a un segundo servidor, el de la API pública.

```
NAVEGADOR (Cliente)                SERVIDOR WEB (MAMP / hosting)
┌───────────────────┐              ┌──────────────────────────┐
│ Solicita          │              │ Sitio PresupuestoClaro   │
│ index.html        │    1. GET    │                          │
│                   │   ──────▶    │ Devuelve el archivo      │
│ Renderiza HTML,   │  2. 200 OK   │ (html, css, js, svg)     │
│ aplica CSS y      │   ◀──────    └──────────────────────────┘
│ ejecuta JS        │              
│                   │              API PÚBLICA (DolarApi.com)
│ Al abrir          │              ┌──────────────────────────┐
│ servicios.html:   │              │ GET /v1/dolares          │
│ pide cotización   │   3. fetch   │                          │
│ e inyecta en DOM  │   ──────▶    │ Devuelve cotizaciones    │
└───────────────────┘   4. JSON    │ del dólar en JSON        │
                        ◀──────    └──────────────────────────┘
```

1. El usuario escribe la dirección del sitio en el navegador (cliente).
2. El navegador arma una petición HTTP tipo GET pidiendo un recurso, por ejemplo `index.html`.
3. El servidor web recibe la petición y busca el archivo dentro de la carpeta del proyecto.
4. El servidor responde con un código de estado (200 OK si lo encuentra) y el contenido del archivo.
5. El navegador recibe el HTML y, al procesarlo, pide cada recurso enlazado: `recursos/style.css`, `recursos/funciones.js` y las imágenes SVG de `recursos/imagenes/`.
6. Con todos los recursos recibidos, el navegador renderiza la página, aplica los estilos y ejecuta el script: el evento `load` inicializa la interactividad.
7. En `servicios.html`, el script hace una petición adicional con `fetch` directamente a DolarApi.com, recibe la respuesta en JSON, la procesa y la inyecta en el DOM. A partir de ahí, los cálculos en pesos y en dólares ocurren íntegramente en el cliente.

Este ciclo de petición y respuesta se repite cada vez que el usuario navega a `servicios.html` o `contacto.html` desde el menú.

### 13. Wireframes (boceto por página)

#### 13.1 `index.html`

**Desktop**

```
┌──────────────────────────────────────────────────────────────────┐
│ LOGO                                  Inicio Servicios Contacto  │
├──────────────────────────────────────────────────────────────────┤
│ Título + texto de            │ Ilustración                       │
│ propuesta de valor           │ (agenda)                          │
│ [Botón: Ver servicios]       │                                   │
├──────────────────────────────────────────────────────────────────┤
│ Por qué trabajar con nosotros                                    │
│ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐   │
│ │ Tarjeta 1        │ │ Tarjeta 2        │ │ Tarjeta 3        │   │
│ └──────────────────┘ └──────────────────┘ └──────────────────┘   │
├──────────────────────────────────────────────────────────────────┤
│ ¿Con qué te podemos ayudar? (texto + enlace a Servicios)         │
├──────────────────────────────────────────────────────────────────┤
│ Marca | Redes sociales | Mapa del sitio                          │
└──────────────────────────────────────────────────────────────────┘
```

**Mobile (480px o menos, menú hamburguesa)**

```
┌──────────────────────────────────────┐
│ LOGO                             [≡] │
├──────────────────────────────────────┤
│ (menú oculto; al tocar ≡ se          │
│ despliega: Inicio · Servicios ·      │
│ Contacto)                            │
├──────────────────────────────────────┤
│ Título / Texto / [Botón]             │
├──────────────────────────────────────┤
│ Ilustración                          │
├──────────────────────────────────────┤
│ Tarjeta 1 · Tarjeta 2 · Tarjeta 3    │
├──────────────────────────────────────┤
│ Texto de cierre                      │
├──────────────────────────────────────┤
│ Footer (columnas apiladas)           │
└──────────────────────────────────────┘
```

#### 13.2 `servicios.html`

**Desktop**

```
┌──────────────────────────────────────────────────────────────────┐
│ LOGO                                  Inicio Servicios Contacto  │
├──────────────────────────────────────────────────────────────────┤
│ Nuestros servicios                                               │
│ [ Buscar servicio ] (filtra en tiempo real)                      │
│ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐   │
│ │ Servicio 1       │ │ Servicio 2       │ │ Servicio 3       │   │
│ └──────────────────┘ └──────────────────┘ └──────────────────┘   │
├──────────────────────────────────────────────────────────────────┤
│ Agenda de presupuesto                                            │
│ Fila: ítem · hs × tarifa · prioridad · $  │ Cómo funciona        │
│ Fila: ítem · hs × tarifa · prioridad · $  │ (aside)              │
│ Servicio [catálogo ▾ / Otro] Horas Prioridad                     │
│ [+ Agregar ítem]                                                 │
│ Horas · Subtotal · Recargos · Cotización aplicada                │
│ Tipo de dólar [Oficial ▾]  [Actualizar cotización]   ← API       │
│ "Se calcula con el dólar Oficial a $… · actualizada: …"          │
│ TOTAL ESTIMADO ($)                                               │
│ TOTAL ESTIMADO EN DÓLARES (US$)                                  │
├──────────────────────────────────────────────────────────────────┤
│ Marca | Redes sociales | Mapa del sitio                          │
└──────────────────────────────────────────────────────────────────┘
```

**Mobile (480px o menos, menú hamburguesa)**

```
┌──────────────────────────────────────┐
│ LOGO                             [≡] │
├──────────────────────────────────────┤
│ [ Buscar servicio ]                  │
├──────────────────────────────────────┤
│ Servicio 1 / Servicio 2 / Servicio 3 │
├──────────────────────────────────────┤
│ Fila ítem 1 ($) · Fila ítem 2 ($)    │
│ Servicio / Horas / Prioridad         │
│ [+ Agregar]                          │
│ Desglose y cotización aplicada       │
│ Tipo de dólar [▾]                    │
│ [Actualizar cotización]              │
│ Total ($)                            │
│ Total en dólares (US$)               │
├──────────────────────────────────────┤
│ Cómo funciona (aside)                │
├──────────────────────────────────────┤
│ Footer                               │
└──────────────────────────────────────┘
```

#### 13.3 `contacto.html`

**Desktop**

```
┌──────────────────────────────────────────────────────────────────┐
│ LOGO                                  Inicio Servicios Contacto  │
├──────────────────────────────────────────────────────────────────┤
│ Escribinos                            │ Otra forma de contacto   │
│ Nombre · Email · Teléfono · Mensaje   │ (texto + ilustración)    │
│ [Enviar mensaje]                      │                          │
├──────────────────────────────────────────────────────────────────┤
│ Marca | Redes sociales | Mapa del sitio                          │
└──────────────────────────────────────────────────────────────────┘
```

**Mobile (480px o menos, menú hamburguesa)**

```
┌──────────────────────────────────────┐
│ LOGO                             [≡] │
├──────────────────────────────────────┤
│ Nombre / Email / Teléfono / Mensaje  │
│ [Enviar]                             │
├──────────────────────────────────────┤
│ Otra forma de contacto               │
├──────────────────────────────────────┤
│ Footer                               │
└──────────────────────────────────────┘
```

Las tres páginas comparten la misma estructura semántica y la misma hoja de estilos; lo que cambia entre Desktop y Mobile es únicamente la distribución con Flexbox y los breakpoints de 720px y 480px definidos en `recursos/style.css`.

### 14. Cómo ejecutarlo

Se descarga o clona el repositorio y se abre `index.html` en el navegador. Para evitar restricciones de algunos navegadores con `file://`, conviene servirlo con un servidor estático, por ejemplo `python3 -m http.server 8000` y luego abrir `http://localhost:8000`. Se necesita conexión a internet para que la cotización del dólar funcione.

### 15. Despliegue (GitHub Pages)

1. Subir el proyecto a un repositorio público de GitHub, con `index.html` y `recursos/` en la raíz.
2. En el repositorio, ir a Settings → Pages.
3. En "Build and deployment", elegir "Deploy from a branch", seleccionar la rama `main` y la carpeta `/ (root)`, y guardar.
4. Esperar unos minutos: GitHub publica el sitio en `https://<usuario>.github.io/<repositorio>/`.
5. Cargar esa URL y la del repositorio en el Campus Virtual, y completar los datos de entrega del comienzo de este documento.

### 16. Guion sugerido para la exposición (5 minutos)

1. **Idea (30 s):** qué problema resuelve PresupuestoClaro y para quién.
2. **Arquitectura (1 min):** tres HTML, un CSS y un JS con responsabilidades separadas, sin librerías, y el esquema cliente-servidor con la API.
3. **Demo en vivo (2 min):** buscar un servicio; armar una agenda con un ítem urgente y uno personalizado; mostrar el total en pesos; cambiar entre dólar Oficial y Blue y ver cómo se recalcula el total en US$; probar la validación del formulario de contacto.
4. **API (1 min):** mostrar en `funciones.js` la función `cargarCotizaciones` (`fetch`, `await`, `try/catch`) y la respuesta JSON de la API.
5. **Cierre (30 s):** limitaciones y mejoras futuras.

### 17. Limitaciones y mejoras posibles

Las tarifas del catálogo son de ejemplo y no se guardan en un servidor; el formulario de contacto valida y confirma en pantalla pero no envía el mensaje a ningún backend; y la agenda no se conserva al recargar la página. El total en dólares depende de que DolarApi.com esté disponible: si no responde, el sitio sigue funcionando y solo ese dato queda sin mostrarse. Como mejoras futuras se podrían guardar las agendas con `localStorage`, exportar el presupuesto a PDF y conectar el formulario con un servicio de envío de correos.

### 18. Créditos

Las cotizaciones del dólar provienen de [DolarApi.com](https://dolarapi.com), un proyecto de código abierto con datos de fuentes públicas. Las ilustraciones son SVG propios del equipo. Materia: Programación Web I, UCES — Prof. Lic. Guido Varela Coletta.
