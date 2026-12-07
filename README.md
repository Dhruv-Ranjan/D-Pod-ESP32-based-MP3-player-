
# D-Pod — ESP32-Based Portable MP3 Player

D-Pod is a small, battery-powered MP3 player built around the ESP32-WROOM. I designed it to play music stored on a MicroSD card and send the audio to regular wired earphones through a 3.5 mm jack.

I built and tested the first version on a breadboard. I have also designed a PCB in EasyEDA Standard. The PCB has not been manufactured yet, so the working prototype is the breadboard build—not a completed custom PCB.

## What it does

- Plays MP3 files stored on a MicroSD card.
- Uses an SH1106 OLED display for the player interface.
- Uses a rotary encoder for physical user input.
- Sends digital audio from the ESP32 to a PCM5102A DAC over I2S.
- Passes the DAC's analog audio output through a TDA1308 headphone amplifier.
- Drives wired earphones through a 3.5 mm audio connection.
- Runs from a 3.7 V, 500 mAh LiPo battery, with a TP4056 charging module.

## Hardware

| Part | Role |
|---|---|
| ESP32-WROOM | Main microcontroller and audio playback controller |
| MicroSD card and reader | Local music storage |
| PCM5102A | I2S digital-to-analog converter |
| TDA1308 amplifier board | Headphone amplification |
| 1.3-inch SH1106 OLED | Display |
| Rotary encoder | Physical controls |
| TP4056 module | LiPo charging |
| 3.7 V, 500 mAh LiPo | Battery |
| 3.5 mm audio connection | Wired headphone output |

## Audio path

**MicroSD card → ESP32 → I2S → PCM5102A → TDA1308 → 3.5 mm earphones**

The ESP32 reads the music file from the MicroSD card and handles playback. It sends digital audio to the PCM5102A over I2S. The DAC converts that signal to analog audio, and the TDA1308 amplifier drives the wired earphones.

## Schematic

The schematic is included in `D-Pod_Schematic.pdf`.

![D-Pod schematic](https://github.com/user-attachments/assets/bd914ef7-71bd-4f8c-ba1c-7a1828eaeede)

## Project files

| File | What it contains |
|---|---|
| `D-Pod.ino` | ESP32 firmware |
| `D-Pod.epro` | Editable EasyEDA Pro project |
| `D-Pod_Gerbers.zip` | PCB manufacturing files |
| `D-Pod_Schematic.pdf` | Circuit schematic |
| `D-Pod_BOM.csv` | Bill of materials |

The Gerber files are provided for manufacturing.

## Build and validation status

- **Breadboard prototype:** assembled and tested.
- **Audio output:** tested with wired earphones.
- **PCB design:** completed digitally.
- **PCB manufacturing:** not done yet.
- **Custom PCB validation:** pending.

## Notes

The design is still a prototype. The breadboard version has been tested, but the final PCB layout has not yet been validated through fabrication. Battery runtime and long-duration reliability should also be measured on the completed build rather than assumed from the component specifications.
