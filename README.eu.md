# ♻️ Birziklatzea NFC bidez Home Assistant-erako

[Castellano](README.md) · **Euskara** · [English](README.en.md)

Home-Assistant-eko automatizazioa markatzeko ontzi bakoitza hustu dela, bertan itsatsitako NFC etiketara mugikorra hurbilduz (edo botoi bat sakatuz). Horretaz gain, jaso Telegram bidezko abisu bat, zein ontzi hustu behar diren jakiteko. Ez du egutegirik behar: azken hustualdiaz geroztik igaro diren egunetan oinarritzen da.

## Zer egiten du

- NFC etiketa bat ontzi bakoitzeko: eskaneatzean, hustualdiaren data eta ordua gordetzen dira.
- Eskuzko botoiak, eskaneatzea ahaztuz gero.
- Aginte-paneleko txartela: ontzi bakoitzaren azken hustualdia eta igarotako egunen taula (⚠️ = hustu behar da).
- Telegram abisua zuk aukeratutako orduetan (lehenespenez, 20:00etan): hustu beharreko ontziak, edo "dena eguneratuta" mezua, bat ere ez badago.

Abisuaren adibidea:

```
♻️ Reciclaje
Toca vaciar:

🟤 Marrón - orgánico · 6 días
🟡 Amarillo - envases · 9 días

Cuando lo hagáis, escanead el tag o pulsad el botón.
```

Mezuaren testua gaztelaniaz dago. Aldatzeko, editatu automatizazioaren 2. `mensaje` aldagaia.

## Behar dena

- Home Assistant-en bertsio berri bat (2024.10 edo berriagoa).
- NTAG NFC etiketak (213 edo 215) eta Home Assistant-en aplikazioa NFC duen mugikor batean (Android edo iOS). Plastikozko ontzietan ondo dabiltza; metalezkoetan, erabili metalerako etiketak.
- **Telegram bot** integrazioa konfiguratuta.

## Ontziak eta etiketak

**Etiketaren IDa** taulako berbera izan behar da, hitzez hitz. **Muga**: hustu gabe zenbat egun igaro ondoren agertzen den ontzia zain gisa.

| Etiketaren IDa | Ontzia | Helper-a | Muga (egunak) |
|:--|:--|:--|--:|
| `cubo_marron` | 🟤 Marroia (organikoa) | `input_datetime.vaciado_marron` | 3 |
| `cubo_amarillo` | 🟡 Horia (ontziak) | `input_datetime.vaciado_amarillo` | 7 |
| `cubo_gris` | ⚪ Grisa (gainerakoak) | `input_datetime.vaciado_gris` | 5 |
| `cubo_azul` | 🔵 Urdina (papera eta kartoia) | `input_datetime.vaciado_azul` | 14 |
| `cubo_verde` | 🟢 Berdea (beira) | `input_datetime.vaciado_verde` | 30 |
| `pilas` | 🔴 Pilak eta bateriak | `input_datetime.vaciado_pilas` | 60 |
| `garbigune` | 🟣 Garbigunea | `input_datetime.vaciado_garbigune` | 30 |
| `sigre` | 💊 SIGRE (sendagaiak) | `input_datetime.vaciado_sigre` | 90 |

Automatizazioa Euskadiko ontzietan oinarrizen da. Zure zonaldera egokitzeko, aldatu izenak eta mugak helper-etan, script-etan, txartelean eta 2. automatizazioaren `cubos` zerrendan.

## Egitura

```
packages/reciclaje.yaml             helper-ak (azken hustualdiaren data)
packages/reciclaje_botones.yaml     script-ak: eskuzko botoiak
automations/1_cubo_vaciado.yaml     etiketa eskaneatzean data gordetzen du
automations/2_aviso_pendientes.yaml Telegram abisua
dashboard/tarjeta_reciclaje.yaml    botoiak eta egunen taula duen txartela
extras/sensores_y_botones.yaml      aukerakoa, probatu gabe
```

## Instalazioa

1. **Gaitu paketeak** `configuration.yaml` fitxategian (oraindik ez badituzu):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. **Kopiatu** `packages/reciclaje.yaml` eta `packages/reciclaje_botones.yaml` `/config/packages/` karpetara, eta berrabiarazi Home Assistant.
3. **Idatzi NFC etiketak.** Etiketa bakoitzak URL erregistro bat izan behar du, formatu honekin, taulako IDa erabiliz:
   `https://www.home-assistant.io/tag/ID` (adibidez, `https://www.home-assistant.io/tag/cubo_marron`).
   Home Assistant-en aplikaziotik egin dezakezu (*Ezarpenak → Etiketak → Sortu etiketa*, idatzi IDa eta sakatu *Idatzi*) edo NFC Tools aplikazioarekin (*Idatzi → Gehitu erregistroa → URL/URI*). Ondoren, itsatsi etiketa bakoitza bere ontzian.
4. **Sortu automatizazioak.** *Ezarpenak → Automatizazioak eta eszenak → Sortu automatizazioa → Sortu berria* atalean, sakatu ⋮ → **Editatu YAML moduan**, itsatsi `automations/` karpetako fitxategi bakoitzaren edukia eta gorde. Bigarrenean, ordezkatu `CHAT_ID` zure Telegram txataren IDarekin.
5. **Gehitu txartela** zure aginte-panelean: *Editatu → Gehitu txartela → Eskuz*, eta itsatsi `dashboard/tarjeta_reciclaje.yaml`.
6. **Lehen erabilera:** eskaneatu etiketa bakoitza (edo sakatu botoi bakoitza) behin. Ordura arte, helper-ek 1970eko data dute eta txartelak "sin registrar" erakusten du.

## Pertsonalizatu

- **Egun-mugak:** `automations/2_aviso_pendientes.yaml` fitxategiko `cubos` zerrendan eta `dashboard/tarjeta_reciclaje.yaml` fitxategikoan. Automatizazioan, elementu bakoitzak formatu hau du: ikonoa|izena|mota|helper-a|muga; txartelean, ('ikonoa izena', 'helper-a', muga). Aldatu bi lekuetan.
- **Abisuaren orduak:** 2. automatizazioaren `triggers` blokea. Ordu bat baino gehiago jar dezakezu: `at: ["06:00:00", "20:00:00"]`.
- **Mezuaren testuak:** 2. automatizazioaren `mensaje` aldagaia.

## Probatu

- **NFC:** *Garapen-tresnak → Gertaerak* atalean, entzun `tag_scanned` eta eskaneatu etiketa bat. `tag_id` agertu behar da.
- **Abisua:** ireki 2. automatizazioa eta sakatu ⋮ → **Exekutatu ekintzak**. Momentu horretan dagokion mezua helduko da.

## Ohiko arazoak

- **Abisua bikoiztuta iristen zait:** automatizazioa bi aldiz sortuta dago. Bilatu "Reciclaje" *Automatizazioak* atalean eta ezabatu errepikatua.
- **Eskaneatzen dut eta ez da ezer gertatzen:** etiketaren IDa ez da taulakoa hitzez hitz, edo etiketak ez du URL erregistroa. Egiaztatu `tag_scanned` gertaerarekin.
- **Ezin dut automatizazio bat interfazetik editatu:** `packages/` karpetan daudenak ezin dira han editatu. Horregatik, proiektu honetako automatizazioak interfazean itsasten dira.

## Aukerakoa

`extras/sensores_y_botones.yaml` fitxategiak azken hustualditik igarotako egunen sentsoreak eta botoiak gehitzen ditu (`template`). Ez da beharrezkoa proiektuak funtziona dezan, eta ez dago instalazio guztietan probatuta.

## Lizentzia

MIT. Ikusi [LICENSE](LICENSE) fitxategia.
