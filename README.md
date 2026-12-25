# Lab Inventory Manager on Arduino Uno

A lab inventory database in C that runs entirely on an Arduino Uno. Records are kept in a linked list in RAM and saved to EEPROM, so the data survives a power cut. You control it from a serial terminal or from the included Excel workbook.

Course project for EL2008 *Pemecahan Masalah dengan Pemrograman* (Problem Solving with Programming), Institut Teknologi Bandung, 2026.

## Highlights

- **Fits the Uno's 1 KB EEPROM.** Each record takes 29 bytes, so 35 records plus a 2-byte counter use 1,017 of 1,024 bytes.
- **Compact codes.** Item name, category, location and status are stored as single characters and decoded only for display.
- **Low RAM use.** Text strings stay in flash memory (`PROGMEM`).
- **Modular C.** Data structure, storage, interface and decoding are separate modules.

## Commands

Open a serial terminal at 9600 baud with newline line endings, then send one command per line.

| Command | Format | Example |
| --- | --- | --- |
| Add an item | `1,ID,Code,Owner,PIC` | `1,A01,AM5AT,Lab,Budi` |
| Find an item | `2,ID` | `2,A01` |
| Delete an item | `3,ID` | `3,A01` |
| Change stock | `4,ID,T/D/R,Change` | `4,A01,T,-1` |
| Change status | `5,ID,T/D/R` | `5,A01,D` |
| Print all items | `6` | `6` |
| Show help | `7` | `7` |
| Show summary | `8` | `8` |
| Show memory use | `9` | `9` |

Limits: ID up to 5 characters, owner and PIC up to 7, stock from -128 to 127.

### Item code

`AM5AT` means Arduino Uno, microcontroller, 5 units, rack A, available.

| Position | Codes |
| --- | --- |
| Item | `A` Arduino Uno, `M` multimeter, `S` temperature sensor, `R` resistor, `C` capacitor, `O` oscilloscope |
| Category | `M` microcontroller, `U` measuring instrument, `S` sensor, `K` component |
| Quantity | a whole number |
| Location | `A`, `B` or `C` for the rack |
| Status | `T` available, `D` borrowed, `R` broken |

## Build and upload

Requires [PlatformIO](https://platformio.org/) and an Arduino Uno.

```sh
pio run                      # build
pio run --target upload      # upload to the board
pio device monitor -b 9600   # open the serial terminal
```

`Data.xlsx` holds a command guide and the worksheets for exchanging data with the board.

## Project structure

```
src/
  main.cpp          serial setup and program entry
  core/             record type and linked list
  database/         load and save interface
  storage/          EEPROM read and write
  ui/               serial menu, tables and summary
  utils/            code-to-text decoding
Data.xlsx           Excel workbook
platformio.ini      PlatformIO configuration
```

## Team

- Muhammad Adnan Habibi Handoyo
- Jesswinder Singh
