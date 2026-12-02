# Registro de cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).
Versionado [SemVer](https://semver.org/lang/es/): `MAYOR.MENOR.PARCHE`.

Convención del proyecto:

* **MAYOR** — cambia el esquema de `data/` o rompe la configuración existente.
* **MENOR** — funcionalidad nueva compatible hacia atrás.
* **PARCHE** — corrección de errores, datos o contenidos.

Cada versión enlaza su nota de actualización en `docs/actualizaciones/`, donde
queda el detalle: qué se cambió, por qué, cómo se probó y qué hay que hacer al
desplegar.

---

## [2.5.2] — 2026-12-01

El chat volvió a responder con Gemini.
Nota completa: [ACT-018](docs/actualizaciones/ACT-018-chat-sin-respuesta-por-formato-de-pensamiento-gemini.md).

### Corregido

* **El chat respondía «Tuve un problema para responder»** a todas las
  preguntas con Gemini. El ajuste de pensamiento se enviaba con un formato que
  Gemini rechaza (`Unknown name "google"`). Ahora va en el formato correcto.
* **El respaldo ante ese tipo de rechazo no se activaba**, porque solo
  reconocía errores que dijeran «thinking». Ahora también reconoce el rechazo
  de un campo desconocido, y en ese caso responde sin el ajuste.

---

## [2.5.1] — 2026-09-17

Levantamiento de las fuentes posibles de eventos. Solo documentación.
Nota completa: [ACT-017](docs/actualizaciones/ACT-017-levantamiento-fuentes-de-eventos.md).

### Documentación

* **De dónde se pueden sacar los eventos**: son tres fuentes distintas, no una.
  La agenda pública de la FCFM se puede leer hoy; `fcfm_eventos` de U-Campus
  responde 401 y exige el permiso institucional; los horarios de clases son un
  tercer pedido, más sensible.
* Queda anotado que **U-Pasaporte es solo autenticación**: no entrega datos,
  pero sí serviría para cambiar la clave compartida del ADR-0010 por cuentas
  reales.
* `docs/ROADMAP.md` §1 recoge el estado del levantamiento y la pregunta que
  quedó abierta.

---

## [2.5.0] — 2026-09-17

Pantallas de carga arregladas, plano de entrada y la suite de pruebas completa
en verde.
Nota completa: [ACT-016](docs/actualizaciones/ACT-016-pantallas-de-carga-mapa-de-entrada-y-ci-verde.md).

### Corregido

* **`make ci` vuelve a pasar completo** (79 pruebas, sin exclusiones).
  `tests/test_proveedores.py` llevaba varias entregas bloqueando la suite: no
  era un import roto, era que **`config_pensamiento` nunca se implementó** y
  con ella faltaban dos comportamientos que las pruebas ya especificaban.
* **`UBICATE_NIVEL_PENSAMIENTO` ahora hace algo.** Estaba documentada en la
  configuración pero no la usaba nadie. Limita cuánto razona Gemini antes de
  contestar, que es presupuesto que se le quita a la respuesta visible.
* **Si el modelo rechaza esa opción, se sigue sin ella** en vez de dejar al
  usuario sin respuesta por un ajuste opcional.
* **Reintento ante respuesta cortada.** Se detecta también cuando el texto
  llega a medias aunque el proveedor la declare completa, que es lo que hace
  Gemini. Si vuelve cortada, el error explica que conviene subir
  `UBICATE_MAX_TOKENS`.
* **La portada no tapaba la pantalla de acceso**: sus estilos vivían en el CSS
  general, que esa pantalla no inyecta.
* **La bienvenida aparecía ya desvanecida**: Streamlit reutiliza el mismo nodo
  para las dos pantallas y, con el mismo nombre de animación, el navegador la
  daba por consumida. Cada pantalla trae ahora su propia animación.
* Una prueba leía el `.env` de quien la corriera, así que fallaba en cualquier
  máquina con API key configurada sin que hubiera nada roto.

### Cambiado

* **El plano del 851 se muestra de entrada** en la versión de desarrollo, sin
  tener que buscar una sala primero.

---

## [2.4.0] — 2026-09-17

Legibilidad del chat, pantallas de carga y un solo mapa por versión.
Nota completa: [ACT-015](docs/actualizaciones/ACT-015-legibilidad-pantallas-de-carga-y-vista-de-desarrollo.md).

### Corregido

* **El texto del chat no se leía.** Salía azul oscuro sobre azul: **1,9:1** de
  contraste. La regla de las tarjetas blancas le ganaba a la de la burbuja.
  Además la burbuja pasa de `#7391B5` a `#3F5C86`: el azul de la maqueta deja
  el texto blanco en 3,3:1, bajo el mínimo accesible; el nuevo llega a
  **6,8:1**. Medido en el navegador, no estimado.
* **Enlaces ilegibles** dentro de las respuestas (celeste sobre azul) y el
  desplegable "De dónde saqué esto", que quedaba oscuro sobre oscuro.
* **El botón del chat parecía un mensaje**: misma forma que una burbuja. Ahora
  tiene texto centrado y relieve que se hunde al pulsarlo.
* **El ícono de quien pregunta** se veía como un cuadro oscuro. Ahora es una
  silueta blanca.

### Cambiado

* **Un solo mapa por versión.** En desarrollo se ve solo el plano interior —lo
  que se está construyendo—; en la estable, solo el mapa del campus. Antes el
  plano interior colgaba de un desplegable bajo el otro mapa.

### Agregado

* **Portada** ("U-BÍCATE") antes de pedir la clave y **bienvenida** (con la
  mascota) al entrar, una vez por sesión. Son una capa que se desvanece sola:
  no bloquean la sesión y la aplicación carga por detrás.
* **La mascota** ya está en `assets/`: la cara como avatar del asistente y en
  el botón del chat, el cuerpo entero en la bienvenida.

---

## [2.3.0] — 2026-09-17

La navegación de la maqueta, sugerencias al escribir y la mascota.
Nota completa: [ACT-014](docs/actualizaciones/ACT-014-navegacion-de-la-maqueta-y-sugerencias.md).
Decisión: [ADR-0011](docs/decisiones/ADR-0011-el-mapa-como-pantalla-principal.md).

### Cambiado

* **El mapa es la pantalla principal.** Se elimina el selector
  "Preguntar / Mapa": al chat se entra con el botón de la mascota y se vuelve
  con "← Volver al mapa". ADR-0011 supera a ADR-0006 en el control de
  navegación; su fundamento —una vista a la vez, para el teléfono— sigue igual.
* **El buscador sugiere mientras escribes.** Escribir "B0" despliega B01–B09.
  Se puede seguir escribiendo cualquier cosa: lo que no esté en el catálogo lo
  resuelve la búsqueda tolerante a erratas de siempre.

### Agregado

* **La mascota** como avatar del asistente y dentro del botón que abre el chat.
  Si el archivo no está en `assets/`, la aplicación funciona igual: el avatar
  cae al emoji y el botón se ve sin imagen.

---

## [2.2.0] — 2026-09-17

La aplicación completa toma la identidad visual de la maqueta del equipo.
Nota completa: [ACT-013](docs/actualizaciones/ACT-013-identidad-visual-de-la-maqueta.md).

### Cambiado

* **Toda la aplicación sigue la maqueta**: fondo azul noche, chincheta con la U
  en la cabecera, tarjetas blancas para la conversación y la ficha del destino,
  campos y botones en pastilla, burbujas del asistente en azul y de quien
  pregunta en gris.
* `.streamlit/config.toml`: el tema base de Streamlit con los mismos colores.

### Agregado

* `ui/tema.py`: la paleta, la chincheta y el CSS de la aplicación en un solo
  lugar. Cambiar el rojo de la marca es editar una línea.

---

## [2.1.0] — 2026-09-17

Pantalla de acceso con clave compartida, mientras no hay cuentas.
Nota completa: [ACT-012](docs/actualizaciones/ACT-012-pantalla-de-acceso.md).
Decisión: [ADR-0010](docs/decisiones/ADR-0010-puerta-de-acceso-sin-cuentas.md).

### Agregado

* **Pantalla de acceso.** La aplicación ya no se abre sin clave. El diseño
  sigue la maqueta del equipo: fondo azul noche, chincheta con la U, campos
  blancos redondeados y botón rojo.
* **Dos versiones según la clave.** `user` muestra la aplicación estable;
  `developer` muestra además el plano interior del piso, que está en obra.
  La barra lateral dice cuál se está viendo y permite salir.
* `ubicate/acceso.py`: `Rol` y `rol_para()`, fuera de `ui/` para probarse sin
  Streamlit. Comparación en tiempo constante.
* `UBICATE_CLAVE_USUARIO`, `UBICATE_CLAVE_DESARROLLO` y
  `UBICATE_ACCESO_ACTIVO` en la configuración.

### Seguridad

* **La puerta no es autenticación y no debe confundirse con una.** La clave
  por defecto está en el repositorio, una clave compartida no se revoca por
  persona y no hay límite de intentos. **En cualquier despliegue expuesto hay
  que reemplazar las claves por entorno** (`docs/DESPLIEGUE.md` §5). Detrás de
  la puerta no hay datos personales: es un portón, no una caja fuerte.
* No se registra ningún intento de acceso ni el correo que se escriba, para no
  romper lo que promete `docs/PRIVACIDAD.md`.

---

## [2.0.0] — 2026-09-15

Vista interior del piso -1 del edificio 851, separada del mapa exterior y
dibujada como vector.
Notas: [ACT-009](docs/actualizaciones/ACT-009-vista-interior-piso-menos1-851.md)
(diseño inicial),
[ACT-010](docs/actualizaciones/ACT-010-vista-vectorial-y-escala-del-plano.md)
(rediseño vectorial y corrección de escala; **corrige medidas publicadas en
ACT-009**) y
[ACT-011](docs/actualizaciones/ACT-011-piso-completo-como-recintos.md)
(el piso completo, recinto por recinto).
Decisión: [ADR-0009](docs/decisiones/ADR-0009-vista-interior-de-piso.md).

### Agregado

* **Plano interior del piso -1 (851).** Nueva vista, aparte del mapa exterior,
  con **el piso completo dibujado como vector**: 193 recintos —salas,
  pasillos, halls, servicios— cada uno una figura con su borde y su relleno,
  con la forma que tiene en el plano. Se abre desde un desplegable en la ficha
  de la sala.
* **Las 9 salas `B01`–`B09` con su contorno real**, incluidas las hexagonales.
  Los recintos se reconstruyen a partir de los muros del plano, no se dibujan
  a mano ni se aproximan. `B09` se agregó al confirmar el equipo su código y su
  departamento.
* **24 referencias del piso** tomadas del rótulo del plano: la piscina, 2
  camarines, 7 vestíbulos de baño, 4 halls de ascensor y 8 escaleras. **15 de
  ellas se dibujan como figura** (todos los baños, los camarines, la piscina y
  3 escaleras); el resto queda como símbolo porque el plano no les da un
  recinto propio.
* **La piscina, 25,00 × 12,50 m**, derivada del rectángulo cerrado de sus
  cuatro muros: los andariveles dibujados dentro la fragmentaban.
* **Resaltado verde bajo el cursor.** Todo el piso es gris; el verde se usa
  solo para indicar sobre qué destino está el cursor.
* `data/plantas.json` y los modelos `PlantaInterior`, `PuntoInteres` y
  `TipoPunto` (`modelos.py`): esquema de los planos interiores por piso.
* `Sala.coord_interior` y `Sala.poligono_interior`: posición y contorno de una
  sala dentro del plano de su piso, en metros, sistema propio de cada planta.
* `mapa/interior.py`: construcción del mapa interior (mismo patrón que
  `mapa/render.py`, ver ADR-0004), sin importar Streamlit.
* `scripts/extraer_planta_dxf.py`: herramienta para sacar de un plano DXF el
  marco del piso, sus recintos (`--recintos`), el contorno de una sala y sus
  referencias. Se corre a mano, una vez por piso; no es dependencia de la
  aplicación (`pip install .[planos]`).

### Corregido

* **Escala del plano de arquitectura.** El DXF declara milímetros y está en
  centímetros: el piso -1 figuraba como 49,65 × 12,70 m cuando mide
  101,82 × 71,15 m, y las coordenadas de `B01`–`B08` estaban mal. Corregido,
  con medidas de control en el script y pruebas que lo cazan si reaparece.
  No alcanzó a desplegarse. Detalle en ACT-010.

### Seguridad

* **Tooltips sin escapar en los mapas.** `folium` inserta el texto del tooltip
  tal cual: un rótulo con `<script>` en `data/` se ejecutaba en el navegador.
  Afectaba también a `mapa/render.py`, el mapa exterior ya en producción. Los
  popups siempre se escaparon; los tooltips no. Corregido en ambos módulos,
  con prueba de regresión.
* **`GeoJsonTooltip` sin escapar.** Misma familia de problema por otra vía: el
  valor termina insertado con `innerHTML`, así que un rótulo con
  `<img src=x onerror=…>` se ejecutaba. Se escapa al construir las *features*.

### Cambiado

* `docs/DATOS.md` §6: esquema de `plantas.json`, aviso sobre la escala del DXF
  y procedimiento para agregar un piso nuevo.

### Datos

* `docs/DEUDA_DATOS.md` D-06 resuelta para `B01`–`B08` (correspondencia con el
  plano confirmada en terreno por el equipo); sigue abierta para 2 salas del
  mismo piso sin código oficial confirmado.

---

## [1.4.2] — 2026-09-08

Mejora de la calidad de las respuestas del chat.
Nota completa: [ACT-007](docs/actualizaciones/ACT-007-calidad-de-respuestas.md).

### Corregido

* **Fuentes irrelevantes.** La recuperación ignoraba mal las palabras de
  pregunta ("puedo", "dónde", "cómo", "hay"…), así que "dónde puedo estudiar"
  traía el fragmento "Dónde puedo conseguir paletas de ping pong". Nueva lista
  `VACIAS_TEXTO` en `chat/conocimiento.py`.
* **Respuestas cortadas.** `ProveedorOpenAI` devolvía el texto a medias cuando
  Gemini interrumpía la generación (filtro de "recitación"). Ahora revisa
  `finish_reason` y degrada con un mensaje claro en vez de una frase truncada.

### Cambiado

* El prompt pide reformular con palabras propias y no copiar el contexto tal
  cual (`VERSION_PROMPT` 1.1.0 → 1.2.0). Mejora el estilo y evita el corte por
  recitación de Gemini.
* `docs/DATOS.md` §5: guía para redactar títulos de fragmento que la búsqueda
  aproveche.

---

## [1.4.1] — 2026-09-08

Preparación para publicar el prototipo en Streamlit Community Cloud.
Nota completa: [ACT-006](docs/actualizaciones/ACT-006-despliegue-en-streamlit-cloud.md).

### Cambiado

* `requirements.txt` incluye `openai` (lo usa el cliente de Gemini/Groq). Antes
  estaba comentado y, sin instalarlo, la aplicación caía a modo eco en silencio.

### Agregado

* `docs/DESPLIEGUE.md` §8: cómo desplegar el prototipo en Streamlit Community
  Cloud, con la configuración de secretos y sus limitaciones.

---

## [1.4.0] — 2026-09-08

El chat deja de saltar solo al mapa: ofrece cada lugar como un botón y el
estudiante elige cuál abrir. Una consulta puede sugerir varios lugares.
Nota completa: [ACT-005](docs/actualizaciones/ACT-005-botones-de-lugar-en-el-chat.md).

### Cambiado

* Cuando el asistente identifica lugares, aparece **un botón "📍" por lugar**
  bajo la respuesta. El mapa se abre —y la vista cambia— solo al pulsarlo.
  Antes se fijaba un único lugar y se saltaba al mapa automáticamente.
* El asistente puede marcar **varios lugares** en una respuesta, no uno solo
  (`VERSION_PROMPT` 1.0.0 → 1.1.0).
* Las citas ("de dónde saqué esto") quedan guardadas por mensaje y se
  redibujan al recargar el historial, no solo en la última respuesta en vivo.
* [ADR-0007](docs/decisiones/ADR-0007-varios-lugares-con-botones.md) supera a
  ADR-0002 y revierte el salto automático de ACT-004.

### Interno

* `Respuesta.destino` → `Respuesta.destinos` (tupla); `destino` queda como
  propiedad (el primero) para las métricas.
* `Mensaje` gana `citas` y `lugares`; `Conversacion.agregar` los acepta como
  parámetros opcionales. `Destino.etiqueta_corta` para el texto de los botones.

---

## [1.3.0] — 2026-09-08

Interfaz reorganizada para uso en el teléfono, que es el contexto real: se
pregunta dónde queda algo mientras se camina, no sentado frente a un computador.
Nota completa: [ACT-004](docs/actualizaciones/ACT-004-interfaz-para-telefono.md).

### Cambiado

* El chat y el mapa ya no comparten pantalla. Un selector arriba ("Preguntar" /
  "Mapa") muestra uno a la vez, a pantalla completa. Layout centrado y barra
  lateral cerrada al entrar.
* El puente chat → mapa ahora **lleva** al usuario al plano cuando el asistente
  identifica un lugar, en vez de actualizar un mapa que quedaba fuera de pantalla.
* El selector "¿Dónde estás ahora?" pasa de la barra lateral al panel del mapa,
  junto al buscador.
* Piso de `streamlit` sube de 1.36 a 1.50 (`st.segmented_control`).
* [ADR-0006](docs/decisiones/ADR-0006-navegacion-una-vista-a-la-vez.md): por qué
  una vista a la vez y por qué no pestañas.

---

## [1.2.0] — 2026-09-08

Herramientas para diagnosticar por qué falla el chat.
Nota completa: [ACT-003](docs/actualizaciones/ACT-003-diagnostico-de-proveedor.md).

### Agregado

* `scripts/probar_proveedor.py` (`make probar`): diagnostica la conexión con el
  proveedor, traduce el error a una causa concreta y lista los modelos que la
  key tiene disponibles.
* Reintento con espera creciente ante errores de límite de velocidad (429).
* `CLAUDE.md`: instrucciones permanentes para trabajar con Claude Code.

### Cambiado

* Fuera de producción, la interfaz muestra el detalle técnico del error del
  proveedor bajo la respuesta. En producción se mantiene el mensaje genérico.

---

## [1.1.0] — 2026-09-08

Soporte para proveedores con capa gratuita, para poder trabajar sin presupuesto.
Nota completa: [ACT-002](docs/actualizaciones/ACT-002-proveedores-gratuitos.md).

### Agregado

* Proveedores `gemini` y `groq`, que usan sus endpoints compatibles con OpenAI y
  no requieren código propio.
* Proveedor `compatible` con `UBICATE_BASE_URL`, para modelos locales (Ollama),
  OpenRouter o un proxy institucional.
* Recetas de configuración listas para copiar en `.env.example`.
* [ADR-0005](docs/decisiones/ADR-0005-proveedores-compatibles-openai.md) y cinco
  pruebas de selección y degradación de proveedor.

### Cambiado

* `ProveedorOpenAI` toma su URL base de la configuración y reporta el nombre del
  proveedor real en las métricas, en vez de decir siempre "openai".
* `UBICATE_MODELO_LLM` queda vacío por defecto: cada proveedor tiene sus nombres
  de modelo y no hay un valor razonable para todos.

---

## [1.0.0] — 2026-09-08

Reescritura completa del prototipo sobre una arquitectura por capas, apuntando a
uso real de la facultad. Nota completa: [ACT-001](docs/actualizaciones/ACT-001-reestructuracion.md).

### Agregado

* Arquitectura por capas en `src/ubicate/`: dominio, datos, búsqueda, mapa, chat,
  observabilidad e interfaz, con dependencias en una sola dirección.
* Modelos de dominio validados con pydantic. Los JSON se validan al arrancar y la
  aplicación falla con un mensaje concreto en vez de reventar frente al usuario.
* Configuración centralizada por variables de entorno (`UBICATE_*`) con `.env`.
* Búsqueda tolerante: `B-04`, `b 04`, `sala B04` y `B04` resuelven al mismo
  destino. Desambiguación cuando hay varias coincidencias y sugerencias por
  similitud ante errores de tipeo.
* Base de conocimiento fragmentada en `data/kb/` con metadatos de fuente,
  fecha de actualización y vigencia, más recuperación BM25 por consulta.
* Puente automático chat → mapa: la respuesta del asistente enciende el marcador
  sin que el usuario copie el nombre al buscador. Cierra el Objetivo 3.
* Selección manual del punto de partida ("¿dónde estás ahora?"), el respaldo
  previsto en la sección 9.3 de la documentación mientras no haya geolocalización.
* Modo **eco**: la aplicación es plenamente usable sin API key ni modelo de
  lenguaje. Es el plan de continuidad si el proveedor falla o se agota el
  presupuesto.
* Registro de consultas en JSONL, incluyendo las que quedan sin responder, para
  priorizar el crecimiento de la base con datos y no con intuición.
* Límites por sesión de mensajes y frecuencia.
* Logging estructurado, con salida JSON opcional para producción.
* 30 pruebas automatizadas, linter y validación de datos en CI (GitHub Actions).
* `Dockerfile` con usuario sin privilegios y healthcheck.
* Documentación: arquitectura, datos, operación, despliegue, privacidad, deuda de
  datos, guía de contribución y cuatro ADR.

### Cambiado

* El origen de la ruta ya no se deduce del prefijo del id (`id.startswith("851_")`)
  sino de un campo explícito `acceso` en cada edificio.
* `piso` pasa de texto (`"-1"`) a entero, validado.
* Los alias dejan de enumerar variantes ortográficas: eso lo resuelve la
  normalización. Solo quedan los alias con significado propio.
* La imagen del plano se incrusta en base64. La ruta relativa
  `assets/mapa_beauchef.png` no resolvía dentro del iframe del mapa.
* El mapa se renderiza como HTML cacheado por combinación destino × origen, en
  vez de reconstruirse en cada interacción.

### Corregido

* **Plano en blanco.** El `ImageOverlay` apuntaba a una ruta relativa inaccesible
  desde el navegador.
* **Inyección de HTML.** Las descripciones e instrucciones de los JSON se
  insertaban sin escapar en los globos del mapa.
* **Alias corruptos.** Las salas `E111`, `E213`–`E216` tenían alias con comillas
  tipográficas dentro del string (`E-111”, “e 111`), que no coincidían con nada.
* **Alias ambiguo `auditorio`.** Apuntaba a la vez al Gorbea (850) y al d'Etigny
  (851); la última coincidencia ganaba en silencio. Ahora la interfaz pregunta.
* **Duplicado Gorbea.** `GORBEA_SALA` y `850_AUDITORIO` eran el mismo lugar en dos
  tablas, compitiendo por la misma clave de búsqueda. Se fusionaron en el edificio.
* **Búsqueda distingue mayúsculas y guiones.** `B-04` no encontraba nada pese a
  estar el alias, porque la comparación era por igualdad literal.
* **Estado compartido entre usuarios.** Los datos se recargaban por sesión; ahora
  se cargan una vez por proceso y el estado por usuario queda aislado.

### Seguridad

* Escapado de todo contenido de datos que llega al HTML del mapa.
* `enableXsrfProtection` activo y `showErrorDetails` desactivado en la
  configuración de Streamlit.
* El identificador de sesión de las métricas es aleatorio por visita y no permite
  reidentificar personas ni enlazar visitas (ver `docs/PRIVACIDAD.md`).

### Pendiente (documentado, no implementado)

Integración con U-Campus, mapa 3D con ruteo interior, geolocalización del usuario
y persistencia entre sesiones. Ver [docs/ROADMAP.md](docs/ROADMAP.md).

---

## [0.1.0] — prototipo original

Aplicación Streamlit de un archivo (`app.py`) con mapa folium sobre el plano,
búsqueda exacta por id o alias, trazado de ruta desde el acceso 850 u 851, y un
marcador de posición para el chat. Base de conocimiento en un documento maestro
usado como contexto del modelo.
