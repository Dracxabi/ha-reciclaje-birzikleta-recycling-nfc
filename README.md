# ♻️ Reciclaje con NFC para Home Assistant

**Castellano** · [Euskara](README.eu.md) · [English](README.en.md)

Automatización para Home Assistant para marcar cada contenedor como vacio acercando el móvil a un tag NFC pegado en él (o pulsando un botón correspondiente en el panel de HACS). Además de la automatización, envia una notificación diaria via Telegram con los contenedores que toca vaciar. No necesita calendario: se basa en los días que han pasado desde el último vaciado.

## Qué hace

- Un tag NFC por contenedor: al escanearlo se guarda la fecha y la hora del vaciado.
- Botones manuales por si se olvida escanear.
- Tarjeta de dashboard con el último vaciado de cada contenedor y una tabla con los días transcurridos (⚠️ = ya toca).
- Aviso por Telegram a las horas que elijas (por defecto, las 20:00) con los contenedores pendientes, o un mensaje de "todo al día" si no hay ninguno.

Ejemplo del aviso:

```
♻️ Reciclaje
Toca vaciar:

🟤 Marrón - orgánico · 6 días
🟡 Amarillo - envases · 9 días

Cuando lo hagáis, escanead el tag o pulsad el botón.
```

## Requisitos

- Home Assistant reciente (2024.10 o posterior).
- Tags NFC NTAG (213 o 215) y la app de Home Assistant en un móvil con NFC (Android o iOS). En contenedores de plástico van bien; en metal, hay que usar tags específicos para metal.
- La integración **Telegram bot** configurada.

## Contenedores y etiquetas

El **ID de la etiqueta** tiene que ser exactamente el de esta tabla. El **límite** es el número de días sin vaciar a partir del cual el contenedor aparece como pendiente.

| ID de la etiqueta | Contenedor | Helper | Límite (días) |
|:--|:--|:--|--:|
| `cubo_marron` | 🟤 Marrón (orgánico) | `input_datetime.vaciado_marron` | 3 |
| `cubo_amarillo` | 🟡 Amarillo (envases) | `input_datetime.vaciado_amarillo` | 7 |
| `cubo_gris` | ⚪ Gris (resto) | `input_datetime.vaciado_gris` | 5 |
| `cubo_azul` | 🔵 Azul (papel y cartón) | `input_datetime.vaciado_azul` | 14 |
| `cubo_verde` | 🟢 Verde (vidrio) | `input_datetime.vaciado_verde` | 30 |
| `pilas` | 🔴 Pilas y baterías | `input_datetime.vaciado_pilas` | 60 |
| `garbigune` | 🟣 Garbigune | `input_datetime.vaciado_garbigune` | 30 |
| `sigre` | 💊 SIGRE (medicamentos) | `input_datetime.vaciado_sigre` | 90 |

La automatizacion esta basada en los contenedores de Euskadi. Para adaptarlos a tu zona, cambia los nombres y los límites en los helpers, los scripts, la tarjeta y la lista `cubos` de la automatización 2.

## Estructura

```
packages/reciclaje.yaml            helpers (fecha del último vaciado)
packages/reciclaje_botones.yaml    scripts: botones manuales
automations/1_cubo_vaciado.yaml    guarda la fecha al escanear un tag
automations/2_aviso_pendientes.yaml aviso por Telegram
dashboard/tarjeta_reciclaje.yaml   tarjeta con botones y tabla de días
extras/sensores_y_botones.yaml     opcional, sin probar
```

## Instalación

1. **Activa los paquetes** en `configuration.yaml` (si no los tienes ya):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. **Copia** `packages/reciclaje.yaml` y `packages/reciclaje_botones.yaml` a `/config/packages/` y reinicia Home Assistant.
3. **Escribe las etiquetas NFC.** Cada etiqueta lleva un registro URL con este formato, usando el ID de la tabla:
   `https://www.home-assistant.io/tag/ID` (por ejemplo, `https://www.home-assistant.io/tag/cubo_marron`).
   Puedes hacerlo desde la app de Home Assistant (*Ajustes → Etiquetas → Crear etiqueta*, escribe el ID y pulsa *Escribir*) o con la app NFC Tools (*Escribir → Añadir un registro → URL/URI*). Después pega cada etiqueta en su contenedor.
4. **Crea las automatizaciones.** En *Ajustes → Automatizaciones y escenas → Crear automatización → Crear nueva*, pulsa ⋮ → **Editar en YAML**, pega el contenido de cada archivo de `automations/` y guarda. En la segunda, sustituye `CHAT_ID` por el ID de tu chat de Telegram.
5. **Añade la tarjeta** en tu dashboard: *Editar → Añadir tarjeta → Manual* y pega `dashboard/tarjeta_reciclaje.yaml`.
6. **Primer uso:** escanea cada etiqueta (o pulsa cada botón) una vez. Hasta entonces los helpers tienen la fecha de 1970 y la tarjeta muestra "sin registrar".

## Personalizar

- **Límites de días:** en la lista `cubos` de `automations/2_aviso_pendientes.yaml` y en la de `dashboard/tarjeta_reciclaje.yaml`. En la automatización cada elemento tiene el formato `icono|nombre|tipo|helper|límite`; en la tarjeta, `('icono nombre', 'helper', límite)`. Cámbialos en los dos sitios.
- **Horas del aviso:** bloque `triggers` de la automatización 2. Puedes poner varias horas: `at: ["06:00:00", "20:00:00"]`.
- **Textos del mensaje:** variable `mensaje` de la automatización 2.

## Probar

- **NFC:** en *Herramientas para desarrolladores → Eventos*, escucha `tag_scanned` y escanea una etiqueta. Debe aparecer el `tag_id`.
- **Aviso:** abre la automatización 2, pulsa ⋮ → **Ejecutar acciones**. Llegará el mensaje que corresponda en ese momento.

## Problemas frecuentes

- **Me llega el aviso duplicado:** la automatización está creada dos veces. Busca "Reciclaje" en *Automatizaciones* y elimina la repetida.
- **Escaneo y no pasa nada:** el ID de la etiqueta no es exactamente el de la tabla, o la etiqueta no tiene el registro URL. Compruébalo con el evento `tag_scanned`.
- **No puedo editar una automatización desde la interfaz:** las que están en `packages/` no se pueden editar ahí. Por eso las automatizaciones de este proyecto se pegan desde la interfaz.

## Opcional

`extras/sensores_y_botones.yaml` añade sensores con los días desde el último vaciado y botones (`template`). No hace falta para que el proyecto funcione y no está probado en todas las instalaciones.

## Licencia

MIT. Mira el archivo [LICENSE](LICENSE).
