# Datei-Integrität (JSON-Dateien)

JSON-Dateien haben keine Kommentare, daher stehen ihre SHA256-Prüfsummen (über die komplette Datei) hier. Prüfen: `sha256sum <datei>`.

| Datei | SHA256 |
|---|---|
| `custom_components/notification_center/manifest.json` | `d248675c6103ed4912de374af40cfa400ba9fbdad7ed71b85fde84587b9b38fc` |
| `custom_components/notification_center/strings.json` | `dfdb76c5009513765f9dba2014d697898a1d32e69e3662e424319bedb824792f` |
| `custom_components/notification_center/translations/de.json` | `58896c1c4c565a24a159429b59bc8c983e25639c2c9d462b7fd8475e192f2dab` |
| `custom_components/notification_center/translations/en.json` | `dfdb76c5009513765f9dba2014d697898a1d32e69e3662e424319bedb824792f` |
| `custom_components/notification_center/translations/es.json` | `af603a3a6ac9c2669379b0243180b3427fdf52010bdbfc1d195268d3b801fec6` |
| `custom_components/notification_center/translations/fr.json` | `28dadc25c0f20f687b1336e0b098f6880e5f5c9ad7bd04ad45770db54cc4ee91` |
| `custom_components/notification_center/translations/nl.json` | `48574c7e70c0f17797904fffe1843d07f19dfca8b775c0d7885f63481b974889` |
| `hacs.json` | `a0cfb91e3538f5e1c8c07957acb30c43379f66cac8269621205b38d4dd7d624d` |

`.py`, `.js` und `.yaml` tragen ihren Hash in Zeile 1: `tail -n +2 datei.py | sha256sum`.
