# UpWheel – Firmware (code/UpWheel-Controller)

Firmware ESP32 per il controllo della carrozzina UpWheel: gestione motori, sensori, comunicazione e fail-safe.

## Hardware di riferimento

- **MCU:** ESP32
- **Sensori:** VL53L1X (ToF, distanza/ostacoli), NEO-6M (GPS), accelerometro
- **Comunicazione:** WiFi/BLE verso l'app, ESP-NOW verso il radiocomando fisico
- **Driver motori:** vedi `/hardware/cerioPCB/upWheelController`

## Requisiti

- [Arduino IDE](https://www.arduino.cc/en/software) oppure [ESP-IDF](https://docs.espressif.com/projects/esp-idf/)
- Board package ESP32 installato
- Librerie:
  - `VL53L1X` (sensore ToF)
  - `TinyGPSPlus` o equivalente (NEO-6M)
  - `ESP-NOW` (inclusa nel core ESP32)

## Come compilare e flashare

1. Apri il progetto nell'IDE scelto.
2. Seleziona la board ESP32 corretta (es. `ESP32 Dev Module`) e la porta seriale.
3. Verifica/compila il progetto.
4. Carica il firmware sulla scheda.
5. Apri il monitor seriale (115200 baud) per verificare i log di avvio.

## Struttura del codice

```
code/UpWheel-Controller/
├── src/            # logica principale (loop di controllo, gestione stati)
├── sensors/        # lettura ToF, GPS, accelerometro
├── comms/          # ESP-NOW (radiocomando) e WiFi/BLE (app)
├── motors/         # driver motori e logica di sterzata
└── failsafe/        # arresto motori in caso di perdita segnale/batteria critica
```

> Aggiorna questa struttura man mano che il codice si consolida, così resta uno specchio fedele delle cartelle reali.

## Target di progetto

| Requisito                | Target        |
| ------------------------ | ------------- |
| Latenza comando → azione | < 250 ms      |
| Autonomia batteria       | ≥ 60 min      |
| Portata radiocomando     | ≥ 20 m indoor |

## Note per chi contribuisce

- Testa sempre il fail-safe (perdita segnale, batteria scarica) prima di aprire una PR.
- Documenta i pin utilizzati per ogni sensore/attuatore in un file `pinout.md` in questa cartella, per evitare conflitti con chi lavora sul PCB.