# MG Ingeniería — Sitio web

Sitio web de una sola página para **MG Ingeniería · Cálculo Estructural** (Curicó, Chile).
En línea en **https://mgingenieria.cl**.

Es un sitio **estático**: solo HTML, CSS y JavaScript. No necesita servidor, base de datos ni
instalar nada. Funciona abriendo `index.html` en cualquier navegador.

## Contenido

```
index.html                       Toda la página
assets/css/styles.css            Estilos (colores, tipografías, diseño responsivo)
assets/js/main.js                Interacción: formulario, cotizador, menú, animaciones
assets/img/logo-mg.png           Monograma MG de la cabecera
assets/img/logo-mg-lockup.png    Logo completo del pie de página
assets/img/favicon.png           Ícono de la pestaña del navegador
assets/img/og.jpg                Imagen que se ve al compartir el sitio en redes
assets/img/proy-*.jpg            Portadas de los modelos 3D de cada proyecto
proyectos/*.html                 Visor 3D interactivo de cada proyecto
CNAME                            El dominio, para GitHub Pages. No borrar
construir.py                     Arma la versión de un solo archivo
mg-ingenieria.html               Versión de un solo archivo, para abrir sin internet
```

## Secciones

1. **Portada** — "Ingeniería estructural para la obra", dirigida a constructoras e
   industria, con un sketch estructural que se
   dibuja solo siguiendo el orden real de obra: terreno, zapatas, pilares, vigas y losa,
   segundo nivel, cubierta y por último las cotas
2. **Valores** — Precisión · Seguridad · Experiencia · Compromiso
3. **Servicios** — Galpones y naves industriales, Estructuras industriales y mineras,
   Edificios de hormigón armado, Validación de estructuras existentes, Inspección técnica
   en obra, Modificaciones y asesoría técnica; más un acceso al cotizador habitacional
4. **Proceso** — las 4 etapas del trabajo
5. **Proyectos realizados** — una tarjeta por proyecto con su ficha técnica y el modelo
   estructural 3D, que se abre ahí mismo con "Explorar en 3D"
6. **Quiénes somos** — el ingeniero responsable y la capacidad técnica de la oficina, orientada a constructoras e industria. La foto aún no está:
   en su lugar van las iniciales "MA" dentro del círculo (`.about-mono`)
7. **Cotizador** — rango referencial al instante para viviendas y ampliaciones; para galpones
   y estructuras industriales reúne los datos y arma la solicitud de propuesta (sin precio)
8. **Solicitud de servicio** — formulario que se envía por WhatsApp o correo
9. **Preguntas frecuentes**
10. **Opiniones** — formulario con estrellas para que los clientes evalúen el servicio; las
    opiniones aprobadas se muestran como "Lo que dicen nuestros clientes" (desde 3)
11. **Contacto** — WhatsApp, correo, ubicación y horario
12. **Botón flotante de WhatsApp** siempre visible

## Cómo agregar un proyecto

1. Copia el visor 3D del proyecto a `proyectos/nombre-del-proyecto.html`.
2. Guarda una imagen del modelo como `assets/img/proy-nombre.jpg` (1280×800). El nombre no
   puede llevar carpetas: `construir.py` solo incrusta imágenes sueltas en `assets/img/`.
3. En `index.html`, sección Proyectos, duplica un `<article class="proj">` y cambia textos,
   imagen y ruta del modelo. Agrega `proj-rev` para alternar el lado de la imagen.
4. Si el proyecto tiene render de arquitectura, va como una segunda pestaña junto a
   "Modelo estructural 3D".

No publiques direcciones de clientes particulares: usa el nombre del proyecto.

## Cómo publicar una opinión de cliente

Las evaluaciones llegan por WhatsApp o correo e indican si el cliente autoriza publicarlas.
Publica solo las autorizadas. Agrégalas al arreglo `OPINIONES` al final de
`assets/js/main.js`:

```js
const OPINIONES = [
  { estrellas: 5, texto: 'Comentario tal como lo escribió', nombre: 'Juan Pérez, Constructora X' },
];
```

El bloque "Lo que dicen nuestros clientes" aparece solo cuando hay 3 o más. Para pedir una
evaluación, envía al cliente el enlace https://mgingenieria.cl/#opiniones

## Cómo llegan las solicitudes

El formulario **no usa servidor**. Al enviarlo, arma un mensaje ordenado con todos los datos y ofrece
tres caminos:

- **Enviar por WhatsApp** — abre WhatsApp (Web o la app) con el mensaje escrito. El cliente solo
  presiona enviar y a ti te llega como una conversación normal.
- **Enviar por correo** — abre el programa de correo del visitante con el mensaje listo.
- **Copiar resumen** — copia el texto al portapapeles.

Antes de enviar, el formulario valida los campos obligatorios y bloquea envíos automáticos de robots
mediante un campo oculto (*honeypot*).

## Qué se puede ajustar

Todo lo configurable está al inicio de `assets/js/main.js`, en el bloque `CONFIG`:

```js
whatsapp: '56996761602',        // sin "+" ni espacios
email:    'maguayo@mgingenieria.cl',
ufValor:  41146.83,             // solo respaldo: la UF se consulta sola
habitacional: [ ... ],          // tabla de precios por tramo y materialidad
ampliacion:   [ ... ],          // tabla propia bajo 100 m², luego igual a vivienda
adicionales:  { eett: {...}, cubicacion: {...} },
holgura: 0.25                   // cuánto se abre el rango hacia arriba
```

> El correo y el WhatsApp también aparecen escritos dentro de `index.html`: en las tarjetas de
> contacto, en el pie de página, en el botón flotante y en el bloque de datos estructurados del
> final. Si cambias uno, cámbialos todos.

Otros datos que quizás quieras cambiar:

| Qué | Dónde |
|---|---|
| Textos, servicios, preguntas frecuentes | `index.html` |
| Horario de atención | `index.html`, sección Contacto y bloque de datos estructurados al final |
| Colores | `assets/css/styles.css`, variables `--navy-*` y `--gold*` al inicio |

Después de cualquier cambio, regenera la versión de un solo archivo con `python3 construir.py`.

### Qué precios están publicados y cuáles no

El cotizador usa los **precios al cliente** de la tabla vigente del sistema de cotizaciones
de la oficina (diciembre 2026), netos + IVA, para proyectos habitacionales y ampliaciones, más dos
adicionales (especificaciones técnicas y cubicación de materiales). Cada precio es el valor
en el tope del tramo, con planos en AutoCAD incluidos, neto y para 1 piso. Entre un tope y
el siguiente el valor se interpola en línea recta, igual que en el sistema, así no hay
saltos al cambiar de tramo. Muros de piedra usa los valores de albañilería confinada.

**Deliberadamente no incluye nada de uso interno**: ni factores de ajuste, ni criterios de
recargo, ni precios objetivo. Este archivo lo puede abrir cualquiera desde el navegador,
así que todo lo que se ponga en él queda público, no solo lo que se ve en pantalla.

Tampoco están las tablas de estructura industrial, torres de acero ni acceso vehicular:
esas consultas se canalizan por el formulario.

El resultado se muestra como **un rango que parte en el precio de tabla y se abre un 25%
hacia arriba** (`holgura`), nunca por debajo, para dejar espacio a alcance, antecedentes y
condiciones de cada obra. Sobre 500 m² muestra "A convenir" e invita a escribir.

Las tarifas publicadas se compararon caso a caso contra el sistema de cotizaciones
(vivienda y ampliación, 20 a 500 m², todas las materialidades) y coinciden. Cuando cambien
los precios en el sistema, hay que actualizarlas en `CONFIG` y volver a publicar.

### El valor de la UF se actualiza solo

El cotizador consulta la UF del día a **mindicador.cl**, una API pública chilena
gratuita y sin registro. Bajo el resultado aparece una etiqueta con el valor y la fecha
usados, para que el visitante sepa con qué se calculó.

El valor se guarda en el navegador por el resto del día, así una segunda visita no vuelve
a pedirlo. Si la consulta falla —sin internet o servicio caído— se usa el número de
`ufValor` y la etiqueta avisa que es un valor de referencia. Conviene refrescar ese número
de vez en cuando para que el respaldo no quede muy viejo.

## Cómo está publicado

**GitHub Pages**, sirviendo la rama principal desde la raíz (*Settings → Pages → Deploy from a
branch*). El archivo `CNAME` de la raíz es el que le dice a Pages cuál es el dominio: si se
borra, el sitio vuelve a la dirección `*.github.io`.

El **DNS está en Cloudflare**, con los registros A del dominio apuntando a GitHub Pages y un
CNAME para `www`. El certificado HTTPS lo emite GitHub automáticamente y cubre las dos
direcciones: `www.mgingenieria.cl` redirige sola a `mgingenieria.cl`.

> La dirección que conviene compartir en tarjetas, firmas y redes es
> **https://mgingenieria.cl**, sin `www`: es la principal y la más corta.

Los archivos de documentación (`README.md`, `CLAUDE.md`, `TRASPASO.md`) y `construir.py`
no se publican en el dominio: los excluye `_config.yml`. Siguen visibles en el repositorio
de GitHub, que es público.

Para ver el sitio en tu computador antes de publicar un cambio, abre `index.html` con doble clic.

## Detalles técnicos

- Diseño responsivo: se adapta a celular, tablet y escritorio. Verificado de 320 a 1920 px.
- Accesibilidad: navegación por teclado, textos alternativos, contraste alto y respeto por la
  preferencia del sistema de *reducir animaciones*.
- SEO: metaetiquetas, Open Graph para redes sociales y datos estructurados `ProfessionalService`
  para que Google entienda el negocio, la ubicación y los servicios.
- Sin dependencias ni frameworks. Lo único externo es la tipografía Montserrat de Google Fonts;
  si no carga, el sitio usa una tipografía de sistema equivalente.

Si vas a trabajar el sitio con un asistente de IA, `CLAUDE.md` tiene el contexto técnico y las
advertencias de lo que conviene no romper.
