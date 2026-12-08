# esphome-devices

My config files for my devices running esphome.

To update esphome:

```
pip3 install -U esphome
```

To enter venv:

```
source venv/bin/activate
```

Updating from ota password to ota encryption:

Add this to individual device config, run once, then remove:

```
ota:
  - platform: esphome
    encryption:
      allow_plaintext_upload: true
    password: !secret static_ota_password
```
