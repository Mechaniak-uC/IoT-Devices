# IoT Devices

Strona z opisami urządzeń IoT oraz serwer aktualizacji dla ich oprogramowania.
Publikowana przez GitHub Pages: https://mechaniak-uc.github.io/IoT-Devices/

## Układ repozytorium

```
index.html                     lista urządzeń
devices.json                   spis urządzeń i adresów manifestów (dla aplikacji)
assets/style.css               wspólny wygląd stron
<urządzenie>/index.html        strona opisu urządzenia
<urządzenie>/firmware/         manifest.json i aktualny plik .bin
<urządzenie>/app/              manifest.json aplikacji mobilnej (APK w wydaniach)
```

## Firmware

Plik `.bin` leży bezpośrednio w Pages, bo urządzenie pobiera go bez przekierowań.
Manifest:

```json
{
  "device": "led_string",
  "version": "1.2.4",
  "url": "https://mechaniak-uc.github.io/IoT-Devices/led-string/firmware/led_string-1.2.4.bin",
  "sha256": "<suma SHA-256 całego pliku .bin>",
  "notes": "<opis zmian>"
}
```

W Pages zostaje tylko aktualna wersja. Każda wersja trafia też do wydania
`<urządzenie>-fw-<wersja>`, więc starsze pliki są dostępne w wydaniach.

## Aplikacje mobilne

APK ma kilkanaście MB, więc leży wyłącznie w wydaniu `<urządzenie>-app-<wersja>`.
Manifest `app/manifest.json` podaje `versionCode`, `versionName`, adres APK i sumę SHA-256.

## Nowe urządzenie

1. Folder `<urządzenie>/` ze stroną `index.html` oraz podfolderami `firmware/` i `app/`.
2. Karta urządzenia w `index.html`.
3. Wpis w `devices.json`.
