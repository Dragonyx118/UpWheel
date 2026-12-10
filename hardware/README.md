# UpWheel – Hardware/PCB (hardware/cerioPCB/upWheelController)

PCB personalizzata per il controllo della carrozzina UpWheel: alimentazione, driver motori, interfacce sensori.

## Contenuto della cartella

- Schemi elettrici
- Layout PCB
- Distinta componenti (BOM)
- Gerber files (per la produzione)

> Specifica qui quale EDA è stato usato (es. KiCad) e la versione, così chi apre il progetto sa subito con cosa lavorare.

## Requisiti per aprire il progetto

- [Nome EDA + versione, es. KiCad 8.x]
- Eventuali librerie di componenti custom usate (indica dove trovarle: repo esterno, cartella `libs/`, ecc.)

## Specifiche principali

- **MCU:** ESP32 (montato su modulo o integrato in scheda, specificare)
- **Alimentazione:** [batteria/tensione prevista, da completare]
- **Interfacce:** VL53L1X (ToF), NEO-6M (GPS), driver motori, LED indicatore batteria, buzzer allarme

## Target di costo

| Requisito               | Target  |
| ------------------------ | ------- |
| Costo totale componenti  | ≤ 100 € |

## Come generare i Gerber / ordinare la scheda

1. Apri il progetto nell'EDA indicato sopra.
2. Esegui il controllo elettrico (ERC) e il controllo di design (DRC) prima di ogni export.
3. Esporta i Gerber + file di foratura (drill).
4. Verifica la BOM aggiornata prima di inviare l'ordine al produttore.

## Note per chi contribuisce

- Prima di modificare il layout, controlla il `pinout.md` del firmware (vedi `code/UpWheel-Controller`) per evitare disallineamenti tra schema elettrico e codice.
- Versiona ogni revisione della scheda (es. `v0.1`, `v0.2`) e annota le modifiche in un changelog in questa cartella.