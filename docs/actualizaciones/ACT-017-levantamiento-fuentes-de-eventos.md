# ACT-017 — Levantamiento: de dónde se pueden sacar los eventos

| Campo | Valor |
|---|---|
| Fecha | 2026-09-17 |
| Versión | 2.5.1 |
| Tipo | documentación |
| Autor | Claude Code (a pedido de Alexia Roa) |
| Revisado por | |

> **Esta nota no cambia código.** Registra lo averiguado en una conversación de
> diseño, para poder retomarla sin repetir el trabajo. La conversación quedó
> abierta en una pregunta que solo puede responder el equipo; está al final.

## Qué se preguntó

Si es posible revisar diariamente los eventos de U-Campus, extraerlos y
guardarlos para que los use el chatbot, sabiendo que **no hay una API formal**.
Con una intuición de diseño del equipo: algunos eventos duran un día (una
charla) y otros un semestre (una clase), así que algunos habría que guardarlos
solo hasta que pase su fecha.

## Lo que se verificó

### Hay tres fuentes distintas, no una

Es el hallazgo principal. Los dos ejemplos que dio el equipo —charlas y
clases— vienen de lugares distintos, con dificultad muy distinta:

| Fuente | Qué trae | Estado verificado |
|---|---|---|
| [Agenda pública FCFM](https://ingenieria.uchile.cl/agenda) | Charlas, seminarios, actividades | **Pública, sin login.** Se puede leer hoy |
| `ucampus.uchile.cl/m/fcfm_eventos/` | Los eventos que interesan al equipo | **HTTP 401: exige sesión.** Bloqueado |
| U-Campus académico | Cursos, secciones, bloques, salas | Bloqueado, y el más sensible |

### La agenda pública está en mejor forma de lo esperado

Comprobado leyendo el HTML que entrega el servidor:

- **Los eventos vienen en el HTML**, no cargados por JavaScript. Basta una
  petición simple; no hace falta simular un navegador.
- Cada evento trae fecha (encabezado `mod-cal-result__date-title`), hora
  (`mod-cal-result__item-hour`), título y lugar
  (`mod-cal-result__item-placer`), en etiquetas separadas.
- Cada evento tiene **identificador estable** en su enlace
  (`/agenda/244691/charla-prof-felix-zamora…`). Sirve para saber si un evento
  es nuevo, cambió o se canceló, sin adivinar.
- Direcciones limpias por rango: **`/agenda/7dias` y `/agenda/30dias`**. Una o
  dos peticiones diarias cubren todo.
- **El lugar ya nombra lugares del catálogo**: "Auditorio Enrique D'Etigny
  (Beauchef 851, Santiago)". El puente evento → marcador del mapa no necesita
  trabajo extra.

Lo que **no** tiene, y hay que asumir:

- Sin RSS ni `.ics`. (Apareció un "rss" en el HTML, pero era parte del título
  de un evento: "Transporte y rrss". Falsa alarma.)
- **Sin datos etiquetados** (schema.org / JSON-LD). La extracción dependería de
  los nombres de clase del HTML: **el día que rediseñen el sitio se rompe, y en
  silencio**, que es lo peligroso.
- **Sin `robots.txt`** (esa dirección devuelve el 404 del sitio): no hay regla
  explícita que lo prohíba ni que lo permita.
- La página ofrece suscribirse a **"Mañana en la FCFM"**. Si es un correo
  diario con las actividades, podría ser una fuente más estable y pensada para
  ser consumida. **Sin verificar.**

### La página que pidió el equipo exige sesión

`https://ucampus.uchile.cl/m/fcfm_eventos/` responde **HTTP 401** y entrega la
cáscara de inicio de sesión, no los eventos. No se intentó entrar ni buscar
maneras de rodear ese control.

Leerla automáticamente exigiría las credenciales de una persona, con tres
problemas: la aplicación queda atada a la contraseña de alguien, un proceso
automático entrando a diario a un sistema institucional es justo lo que sus
administradores no quieren ver, y si detrás del login hay datos de personas se
estarían extrayendo — al revés de lo que promete `PRIVACIDAD.md`.

### Existe una puerta oficial, pero no sirve para esto

El **Centro Tecnológico Ucampus** recibe solicitudes de integración. Su sistema
documentado, [U-Pasaporte](https://github.com/Ucampus/upasaporte-server-demo),
dice: *"Los desarrolladores que deseen utilizar U-Pasaporte deben solicitar
acceso al Centro Tecnológico Ucampus"*, y tras aceptarla *"configurará el
acceso y entregará un identificador de servicio"*.

**Cuidado con confundirlo:** U-Pasaporte es **solo autenticación** —sirve para
saber quién entra, no para consultar datos—. Con él **no** se obtienen los
eventos.

Sí resuelve otro pendiente del proyecto: sería la forma de reemplazar la clave
compartida (`user` / `developer`) por inicio de sesión real con la cuenta
U-Campus, que es lo que [ADR-0010](../decisiones/ADR-0010-puerta-de-acceso-sin-cuentas.md)
dejó anotado como deuda.

O sea, al Centro Tecnológico hay que pedirle **dos cosas distintas**, y conviene
no mezclarlas: acceso de lectura a los eventos, y U-Pasaporte para las cuentas.

## Dónde podría correr esto

**El despliegue actual no sirve para la parte diaria.** Streamlit Community
Cloud tiene el disco efímero (`DESPLIEGUE.md` §8 ya lo advierte para el
registro de consultas), la aplicación se duerme sin visitas, y no hay
programador de tareas.

La salida que mejor calza con el proyecto: **una tarea programada de GitHub
Actions**, que corra una vez al día, extraiga y deje el resultado como un
archivo más del repositorio. Los datos ya viven en el repositorio (`data/*.json`)
y Streamlit Cloud redespliega con cada cambio. Un servidor con cron y base de
datos es más de lo necesario hoy, y alguien tiene que pagarlo y cuidarlo.

## Diseño esbozado (no implementado)

- **Dos formas de evento, no una con fecha de término:**

  | | Ejemplo | Cómo se guarda |
  |---|---|---|
  | Puntual | Charla el 3 de octubre, 15:00–17:00 | Fecha y rango de hora. Se archiva al pasar |
  | Recurrente | Clase, martes y jueves 10:15, todo el semestre | Una **regla** (día + hora) con ventana de vigencia |

  Una clase de un semestre no son 32 eventos: es una regla con inicio y
  término. El ROADMAP §1 ya la tiene modelada como entidad **Bloque**.

- **La vigencia ya tiene precedente en el proyecto:** `data/kb/` usa
  `vigencia: vence:AAAA-MM-DD`, `make validar` avisa lo vencido y el prompt
  ordena advertirlo. La misma idea se extiende a eventos.

- **Los horarios no entran al prompt como texto.** Ya decidido en ROADMAP §1:
  van a una base consultada por función y el modelo solo redacta.

- **Riesgo principal (regla 3.1):** un proceso automático puede empezar a traer
  basura en silencio. Necesita validar lo que llega antes de guardarlo,
  **negarse a reemplazar datos buenos por una extracción vacía o rara**, y
  mostrar "actualizado el X" para que un dato viejo se note.

## La pregunta que quedó abierta

**Solo el equipo puede responderla**, porque requiere sesión iniciada:

> Abrir `ucampus.uchile.cl/m/fcfm_eventos/` y compararlo con
> [la agenda pública](https://ingenieria.uchile.cl/agenda).
> **¿Los eventos que interesan aparecen también en la agenda pública, o hay en
> U-Campus bastante que no está ahí?**

Define todo el trabajo:

- **Si se parecen** → no hace falta permiso de nadie. Se empieza con la agenda
  pública, que ya se verificó que es fácil de leer y cuyos lugares calzan con
  el mapa.
- **Si U-Campus tiene bastante más** → hay que pedirlo, y la agenda pública
  sirve igual como primera versión mientras llega la respuesta.

En los dos casos, el modelo de eventos, la vigencia, el archivado y la rama del
chat son los mismos venga el dato de donde venga.

## Opciones para retomar

1. **Construir todo menos la extracción** — modelo, vigencia, archivado,
   validación y la rama del chat para "¿qué hay hoy?", cargado a mano con una
   lista de ejemplo. Cuando llegue la fuente, se enchufa.
2. **Redactar la solicitud al Centro Tecnológico Ucampus** — qué datos, para
   qué, con qué frecuencia, qué **no** se va a guardar (que `PRIVACIDAD.md`
   prometa no guardar datos de personas juega a favor al pedir), y los formatos
   posibles ordenados de más fácil a más difícil para ellos.
3. **Montar la tarea diaria de GitHub Actions** con la agenda pública.

## Qué se hizo en el sitio de la facultad

Unas 5 peticiones de lectura a `ingenieria.uchile.cl` y 1 a
`ucampus.uchile.cl`, para verificar lo de arriba. Nada de escritura, ningún
intento de inicio de sesión.

## Qué quedó pendiente

- La comparación de arriba, que es de quien tenga sesión.
- Verificar qué es "Mañana en la FCFM" (¿correo diario con las actividades?).
- Todo lo de ROADMAP §1, que sigue igual de válido.
