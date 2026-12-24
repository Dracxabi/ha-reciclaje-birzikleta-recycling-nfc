# ♻️ Recycling with NFC for Home Assistant

[Castellano](README.md) · [Euskara](README.eu.md) · **English**

Mark each recycling bin as emptied by holding your phone to an NFC tag stuck on it (or by pressing a button), and get a Telegram reminder listing the bins that are due. No calendar needed: it works from the number of days since each bin was last emptied.

## What it does

- One NFC tag per bin: scanning it saves the date and time it was emptied.
- Manual buttons in case someone forgets to scan.
- A dashboard card showing when each bin was last emptied, plus a table of days elapsed (⚠️ = due).
- A Telegram reminder at the times you choose (20:00 by default) listing the pending bins, or an "all up to date" message when there are none.

Example reminder:

```
♻️ Reciclaje
Toca vaciar:

🟤 Marrón - orgánico · 6 días
🟡 Amarillo - envases · 9 días

Cuando lo hagáis, escanead el tag o pulsad el botón.
```

The message text is in Spanish. To change it, edit the `mensaje` variable in automation 2.

## Requirements

- A recent Home Assistant (2024.10 or later).
- NTAG NFC tags (213 or 215) and the Home Assistant app on an NFC-capable phone (Android or iOS). They work fine on plastic bins; on metal, use tags made for metal.
- The **Telegram bot** integration set up.

## Bins and tags

The **tag ID** must match this table exactly. The **limit** is the number of days without emptying after which the bin shows up as pending.

| Tag ID | Bin | Helper | Limit (days) |
|:--|:--|:--|--:|
| `cubo_marron` | 🟤 Brown (organic) | `input_datetime.vaciado_marron` | 3 |
| `cubo_amarillo` | 🟡 Yellow (packaging) | `input_datetime.vaciado_amarillo` | 7 |
| `cubo_gris` | ⚪ Grey (general waste) | `input_datetime.vaciado_gris` | 5 |
| `cubo_azul` | 🔵 Blue (paper and cardboard) | `input_datetime.vaciado_azul` | 14 |
| `cubo_verde` | 🟢 Green (glass) | `input_datetime.vaciado_verde` | 30 |
| `pilas` | 🔴 Batteries | `input_datetime.vaciado_pilas` | 60 |
| `garbigune` | 🟣 Garbigune (recycling point) | `input_datetime.vaciado_garbigune` | 30 |
| `sigre` | 💊 SIGRE (medicines) | `input_datetime.vaciado_sigre` | 90 |

These are the bins used in the Basque Country. To adapt them to your area, change the names and limits in the helpers, the scripts, the card and the `cubos` list of automation 2.

## Layout

```
packages/reciclaje.yaml             helpers (date of the last emptying)
packages/reciclaje_botones.yaml     scripts: manual buttons
automations/1_cubo_vaciado.yaml     saves the date when a tag is scanned
automations/2_aviso_pendientes.yaml Telegram reminder
dashboard/tarjeta_reciclaje.yaml    card with buttons and a days table
extras/sensores_y_botones.yaml      optional, untested
```

## Installation

1. **Enable packages** in `configuration.yaml` (if you don't already):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. **Copy** `packages/reciclaje.yaml` and `packages/reciclaje_botones.yaml` to `/config/packages/` and restart Home Assistant.
3. **Write the NFC tags.** Each tag holds a URL record in this format, using the ID from the table:
   `https://www.home-assistant.io/tag/ID` (for example, `https://www.home-assistant.io/tag/cubo_marron`).
   You can do it from the Home Assistant app (*Settings → Tags → Create tag*, type the ID and press *Write*) or with the NFC Tools app (*Write → Add a record → URL/URI*). Then stick each tag on its bin.
4. **Create the automations.** In *Settings → Automations & scenes → Create automation → Create new automation*, open ⋮ → **Edit in YAML**, paste the contents of each file in `automations/` and save. In the second one, replace `CHAT_ID` with your Telegram chat ID.
5. **Add the card** to your dashboard: *Edit → Add card → Manual*, and paste `dashboard/tarjeta_reciclaje.yaml`.
6. **First use:** scan each tag (or press each button) once. Until then the helpers hold a 1970 date and the card shows "sin registrar" (not registered).

## Customizing

- **Day limits:** in the `cubos` list of `automations/2_aviso_pendientes.yaml` and in the one in `dashboard/tarjeta_reciclaje.yaml`. In the automation each entry has the format `icon|name|type|helper|limit`; in the card it is `('icon name', 'helper', limit)`. Change them in both places.
- **Reminder times:** the `triggers` block of automation 2. You can set several times: `at: ["06:00:00", "20:00:00"]`.
- **Message text:** the `mensaje` variable of automation 2.

## Testing

- **NFC:** in *Developer tools → Events*, listen to `tag_scanned` and scan a tag. The `tag_id` should appear.
- **Reminder:** open automation 2 and choose ⋮ → **Run actions**. You'll get whichever message applies at that moment.

## Troubleshooting

- **I get the reminder twice:** the automation exists twice. Search for "Reciclaje" under *Automations* and delete the duplicate.
- **I scan a tag and nothing happens:** the tag ID doesn't exactly match the table, or the tag has no URL record. Check it with the `tag_scanned` event.
- **I can't edit an automation from the UI:** automations defined in `packages/` can't be edited there. That's why this project's automations are pasted through the UI.

## Optional

`extras/sensores_y_botones.yaml` adds sensors with the days since each bin was last emptied, and buttons (`template`). It isn't needed for the project to work and hasn't been tested on every setup.

## License

MIT. See the [LICENSE](LICENSE) file.
