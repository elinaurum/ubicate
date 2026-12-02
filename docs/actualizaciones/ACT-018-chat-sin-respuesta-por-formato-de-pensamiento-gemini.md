# ACT-018 — Corregir el chat que no respondía con Gemini

| Campo | Valor |
|---|---|
| Fecha | 2026-12-01 |
| Versión | 2.5.2 |
| Tipo | corrección |
| Autor | Claude Code, a pedido del equipo |
| Revisado por | |

## Qué se pidió

Al preguntar «¿En qué sala y horario se dicta Ciencia de los Datos?» el chat
respondía «Tuve un problema para responder en este momento», aunque las fuentes
correctas aparecían en «De dónde saqué esto».

## Qué se hizo

- `src/ubicate/chat/proveedores.py` — `config_pensamiento` envía el ajuste de
  pensamiento con el formato que espera el endpoint compatible de Gemini:
  `"google"` dentro de un `"extra_body"` del JSON. Antes llegaba suelto y Gemini
  respondía `400 Invalid JSON payload received. Unknown name "google"`.
- `src/ubicate/chat/proveedores.py` — `_rechaza_pensamiento` también reconoce el
  rechazo de un campo desconocido (`Unknown name` / `Cannot find field`). Así, si
  Gemini vuelve a cambiar el formato, el chat reintenta sin el ajuste y responde,
  en vez de mostrar el error.
- `tests/test_proveedores.py` — pruebas actualizadas y tres nuevas (ver abajo).

## Por qué así

- La búsqueda en la base de conocimiento funcionaba bien; el problema estaba
  solo en la llamada al modelo. `scripts/probar_proveedor.py` mostró el error
  400 exacto, y la clave de API sí estaba bien: listaba los modelos disponibles.
- Se probaron contra el servicio real cuatro variantes: sin ajuste (funciona),
  formato anterior (400), `"google"` dentro de `"extra_body"` (funciona) y
  `reasoning_effort` (funciona). Se eligió `extra_body` porque mantiene el
  control fino del ajuste (`thinking_level` o presupuesto numérico) que ya
  documenta la configuración `UBICATE_NIVEL_PENSAMIENTO`.
- El respaldo ya existía, pero solo se activaba si el mensaje de error decía
  «thinking», y este no lo decía. Ampliarlo a «campo desconocido» es seguro: el
  único campo opcional que se agrega a la petición es el de pensamiento. Un 400
  por otra causa (por ejemplo, una clave inválida) sigue mostrándose como error.

## Cómo se probó

- `test_json_enviado_lleva_google_dentro_de_extra_body`: el JSON que sale no
  lleva `google` suelto.
- `test_campo_desconocido_tambien_activa_el_respaldo`: con el mensaje real de
  Gemini el chat reintenta sin el ajuste y responde.
- `test_otro_error_400_no_se_confunde_con_el_pensamiento`: una clave inválida no
  activa el respaldo.
- `make ci` en verde: ruff, 82 pruebas y validación de datos.
- Manual, contra Gemini (`gemini-3.6-flash`), con el motor completo:
  - «¿En qué sala y horario se dicta Ciencia de los Datos?» → sala G301,
    cátedra martes y jueves 10:15–11:45, auxiliar viernes 14:30–16:00.
  - «¿Dónde puedo encontrar al profesor Celis el martes al mediodía?» → B06,
    con el encuadre «según su horario de docencia publicado».

## Impacto

| Aspecto | Detalle |
|---|---|
| ¿Rompe algo existente? | No |
| ¿Cambia el esquema de `data/`? | No |
| ¿Requiere variables de entorno nuevas? | No |
| ¿Requiere migración? | No |

## Al desplegar

Ninguno. Al subir el cambio, Streamlit Cloud redespliega solo.

## Qué quedó pendiente

- Cada respuesta con Gemini tarda unos 13 segundos. Conviene medir si bajar
  `UBICATE_NIVEL_PENSAMIENTO` o cambiar de modelo lo acorta.
- Al revisar el Anexo A de la solicitud se detectó que tres preguntas no se
  responden bien porque la base de conocimiento separa las listas de su título:
  cómo pedir hora en el SEMDA, el contacto de la Oficina de Mediación y el
  correo de Administración Docente. Queda para una corrección aparte.
