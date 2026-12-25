<div align="center">

# PiEEG-8

**Turn a Raspberry Pi into an 8-channel brain-computer interface.**

Open-source Raspberry Pi shield for measuring EEG, EMG and ECG with the TI ADS1299.<br>
PiEEG-server · Linux app · Python SDK

[📖 Documentation](https://docs.pieeg.com/hardware/devices/pieeg-8/) ·
[🚀 How to Start](https://docs.pieeg.com/hardware/devices/pieeg-8/setup/) ·
[🛒 Buy](https://pieeg.com/) ·
[💬 Discord](https://discord.gg/5Ps24p47)

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_on_pi.jpg" alt="PiEEG-8 shield on a Raspberry Pi" width="420">

</div>

> [!WARNING]
> PiEEG-8 is **not a medical device** and has not been certified by any regulator for use with the human body. It is a tool for research, education and engineering. You use it at your own risk.

> [!CAUTION]
> **Battery only.** The Raspberry Pi, the shield and everything cabled to them (monitor, keyboard) must run from a **5 V power bank** while electrodes are on a person. Never use a wall charger or a mains-powered monitor or computer. The board has **no isolation**. Read the [Safety page](https://docs.pieeg.com/hardware/devices/pieeg-8/safety/) and the [liability notice](https://pieeg.com/liability/).

## Software for PiEEG-8

There are three ways to use the board.

| | [1. PiEEG-server](#1-pieeg-server) | [2. Linux app](#2-linux-app) | [3. Python SDK](#3-python-sdk) |
|---|---|---|---|
| **Best for** | Watching in a browser on any device, or feeding other programs | Seeing and recording EEG in a window on the Raspberry Pi | Writing your own Python code |
| **Coding** | None to watch, a little to use the data | None | Python |
| **You get** | Live dashboard, recording, WebSocket, LSL, VRChat OSC, webhooks | Live channels, spectrum, head map and recording | Live graph, recording scripts, raw data |
| **Install** | One command | One command | `git clone` |

PiEEG-8 also works with [BrainFlow](https://brainflow.readthedocs.io/en/stable/SupportedBoards.html#pieeg): use `BoardIds.PIEEG_BOARD` (ID 56) and build BrainFlow on the Pi with `--build-periphery`.

Only one program can use the board at a time.

## Connect the board

1. **Mount** the shield on the Raspberry Pi's 40-pin header, with the Pi switched off.
2. **Connect** electrodes to channels 1–8, and one ear clip each to reference and bias. See [Wiring](#wiring).
3. **Power** the Pi from a 5 V power bank. The LED on the shield lights up.

## 1. PiEEG-server

The server reads the board and sends the data to your network. You watch in a browser, on any device in the same network.

![PiEEG dashboard with 8 live channels, spectrum and head map](Supplementary%20files/pieeg8-live-data.png)

*Simulated signal.*

### Install

Paste this in a terminal on the Raspberry Pi. It restarts at the end.

```bash
curl -sSL https://raw.githubusercontent.com/pieeg-club/PiEEG-server/main/install.sh | bash && \
sudo sed -i '/^ExecStart=/ s/$/ --device pieeg8/' /etc/systemd/system/pieeg-server.service && \
sudo reboot
```

The second line sets the server to PiEEG-8, because it starts in 16-channel mode otherwise.

### Start

1. After the restart the server is already running. It starts by itself every time.
2. On a phone, tablet or computer in the same network, open **http://raspberrypi.local:1617**
3. Click **Connect**. Close your eyes and watch the alpha rhythm rise at the back of the head.

If that address does not open, use the IP address of the Raspberry Pi. `hostname -I` shows it.

| Command | What it does |
|---|---|
| `sudo systemctl stop pieeg-server` | Stops the server, for example before you use the Python SDK |
| `sudo systemctl start pieeg-server` | Starts it again |
| `pieeg-server doctor` | Finds setup problems |

### Use the live data in your own program

Every sample is sent as JSON over a WebSocket on port 1616. Install the library with `sudo apt install -y python3-websockets`, then:

```python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:1616") as ws:
        async for message in ws:
            frame = json.loads(message)
            if "channels" in frame:
                print(frame["channels"])   # 8 values in microvolts

asyncio.run(main())
```

This runs on the Raspberry Pi. From another computer, replace `127.0.0.1` with the address of the Raspberry Pi.

To use OpenViBE, MNE or BCI2000, stream the data over LSL: `pieeg-server --device pieeg8 --lsl`.

More options: [PiEEG-server](https://github.com/pieeg-club/PiEEG-server).

## 2. Linux app

See and record all 8 channels in one window, without a browser. It also works with PiEEG-16 and PiEEG-24.

![Start PiEEG in three steps, then see the live data](Supplementary%20files/pieeg8-linux-easy-start.png)

### Install

Needs the 64-bit Raspberry Pi OS with desktop, Bookworm or newer. Paste this in a terminal. The Raspberry Pi restarts at the end.

```bash
cd ~ && wget -O pieeg_0.52.1_arm64.deb https://github.com/pieeg-club/PiEEG-24/releases/download/v0.52.1/pieeg_0.52.1_arm64.deb && {
sudo systemctl disable --now pieeg-server 2>/dev/null
sudo raspi-config nonint do_spi 0
sudo apt update
sudo apt install -y ./pieeg_0.52.1_arm64.deb && sudo reboot
}
```

This turns off PiEEG-server if you installed it, because both need the board. To go back to it, close the app and run `sudo systemctl enable --now pieeg-server`.

### Start

1. Open **PiEEG** from the menu.
2. Choose **PiEEG-8**.
3. Press **Start**.

Press **Record** to save a CSV file. **File > Open recordings folder** shows your files.

No board yet? Choose **Demo signal**.

### Linux PC

The [Linux PC version](https://github.com/pieeg-club/PiEEG-24/releases/download/v0.52.1/pieeg_0.52.1_amd64.deb) is for Ubuntu and Debian. It shows the data of a Raspberry Pi on your network, or a demo signal. The board itself always plugs into a Raspberry Pi.

## 3. Python SDK

Scripts for learning the ADS1299, raw data and custom register settings. They are in the [PiEEG repository](https://github.com/pieeg-club/PiEEG), folder [`1.GUI`](https://github.com/pieeg-club/PiEEG/tree/main/1.GUI).

**Install** (recent Raspberry Pi OS needs a virtual environment):

```bash
git clone https://github.com/pieeg-club/PiEEG.git
cd PiEEG
python3 -m venv --system-site-packages ~/pieeg-env
source ~/pieeg-env/bin/activate
pip install spidev matplotlib scipy pandas openpyxl

# Raspberry Pi 5 — pick one:
sudo apt install -y python3-libgpiod      # for 1.8_ch_Pi5.py
pip install gpiod==1.5.4                  # for 1.8_ch_Pi5_gpiod_1_5_4.py

# Raspberry Pi 4:
pip install RPi.GPIO
```

**Run.** Close the Linux app, or stop PiEEG-server, first:

```bash
cd 1.GUI
python 1.8_ch_Pi5.py          # or 1.8_ch_Pi4.py
```

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_gui.jpg" alt="Live 8-channel graph" width="500">

Details, troubleshooting and the data format: **[Software docs](https://docs.pieeg.com/hardware/devices/pieeg-8/software/)** · **[Specification](https://docs.pieeg.com/hardware/devices/pieeg-8/specification/)**

| Script | Pi | What it does |
|---|---|---|
| [`1.8_ch_Pi5.py`](https://github.com/pieeg-club/PiEEG/blob/main/1.GUI/1.8_ch_Pi5.py) | Pi 5 | Live 8-channel graph, band-pass filtered (system `python3-libgpiod`) |
| [`1.8_ch_Pi5_gpiod_1_5_4.py`](https://github.com/pieeg-club/PiEEG/blob/main/1.GUI/1.8_ch_Pi5_gpiod_1_5_4.py) | Pi 5 | Same, for `pip install gpiod==1.5.4` |
| [`1.8_ch_Pi4.py`](https://github.com/pieeg-club/PiEEG/blob/main/1.GUI/1.8_ch_Pi4.py) | Pi 4 | Live 8-channel graph, band-pass filtered |
| [`Raw_data_1Ch_Pi5.py`](https://github.com/pieeg-club/PiEEG/blob/main/1.GUI/Raw_data_1Ch_Pi5.py) | Pi 5 | Raw view of one channel |
| [`save_data_short_Pi5.py`](https://github.com/pieeg-club/PiEEG/blob/main/1.GUI/save_data_short_Pi5.py) | Pi 5 | Save raw µV to Excel |
| [`save_data_gpiod_1_5_4.py`](https://github.com/pieeg-club/PiEEG/blob/main/1.GUI/save_data_gpiod_1_5_4.py) | Pi 5 | Save raw µV to Excel, `gpiod==1.5.4` |
| [`save_data_short_Pi4.py`](https://github.com/pieeg-club/PiEEG/blob/main/1.GUI/save_data_short_Pi4.py) | Pi 4 | Save raw µV to Excel |

# Hardware

## At a glance

| | |
|---|---|
| **Channels** | 8 biosignal inputs, plus reference and bias |
| **Converter** | TI ADS1299, 24-bit, simultaneous sampling |
| **Sample rate** | 250 SPS (default) |
| **Signals** | EEG, EMG, ECG |
| **Host** | Raspberry Pi 4 or Raspberry Pi 5 |
| **Link to the Pi** | SPI0 on the 40-pin header, DRDY on GPIO 26 |
| **Electrodes** | Dry or wet Ag/AgCl, 2.54 mm header |
| **Power** | 5 V power bank, 3 A, up to 10,000 mAh |
| **Software** | [PiEEG-server](#1-pieeg-server), [Linux app](#2-linux-app), [Python SDK](#3-python-sdk), [BrainFlow](https://brainflow.readthedocs.io/en/stable/SupportedBoards.html#pieeg) |

## How it works

```
 Electrodes 1–8 ─┐
 Reference (ear) ┼─► PiEEG-8 ─SPI─► Raspberry Pi ─► PiEEG Server
 Bias (ear) ─────┘   (ADS1299)      4 or 5          ├ dashboard :1617
                                      ▲             ├ WebSocket :1616
             5 V power bank ──────────┘             └ CSV · LSL · OSC
```

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_setup.png" alt="PiEEG-8 setup: cap, shield on the Pi, power bank, monitor, keyboard and mouse" width="700">

## Wiring

| Input | Electrode | Purpose |
|---|---|---|
| **Channels 1–8** | EEG electrodes in a cap (10-20 system) | Signal |
| **Reference** | Ear clip on one earlobe | Common 0 µV point for all channels |
| **Bias** | Ear clip on the other earlobe | Cancels common-mode noise (mains hum) |

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_connection.png" alt="Wiring of channels 1–8, reference and bias" width="700">

The head map in the software expects channels 1–8 at Fp1, Fp2, C3, C4, T5, T6, O1, O2. T5 and T6 are also called P7 and P8. You can change the positions with the ⚙ button on the head map.

### Raspberry Pi pinout

| Header pin | GPIO | Signal |
|---|---|---|
| 19 | GPIO 10 | SPI0 MOSI |
| 21 | GPIO 9 | SPI0 MISO |
| 23 | GPIO 11 | SPI0 SCLK |
| 24 | GPIO 8 | SPI0 CE0 |
| 37 | GPIO 26 | DRDY (data ready) |

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_pinout.png" alt="PiEEG-8 SPI and DRDY pins on the 40-pin header" width="600">

# Data and projects

## Example signals

**EEG: alpha rhythm** (eyes closed)

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_alpha.png" alt="Alpha rhythm with eyes closed" width="700">

**EEG: chewing and blinking artifacts**

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_artifacts.png" alt="Chewing and blinking artifacts" width="700">

**EMG** and **ECG**

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_emg.jpg" alt="EMG" width="49%"> <img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/pieeg8_ecg.png" alt="ECG" width="49%">

## What's in this repository

This is the first PiEEG code, for reading the board in C, C++ and Python. For new projects, use the software above.

| File or folder | Content |
|---|---|
| [`1.1.Read_data.c`](1.1.Read_data.c), [`1.2.Read_data.cpp`](1.2.Read_data.cpp), [`1.3.Read_data.py`](1.3.Read_data.py) | Read the board in C, C++ and Python |
| [`1.4.Save_data.py`](1.4.Save_data.py) | Save data |
| [`GUI`](GUI) | Real-time graph with a C library |
| [`Robot_control`](Robot_control) | Control a toy robot by blinking |
| [`dataset`](dataset) | Raw data: shorted input for noise, blinking and chewing |
| [`Supplementary files`](Supplementary%20files) | Images |

In the [PiEEG repository](https://github.com/pieeg-club/PiEEG):

| Folder | Content |
|---|---|
| [`1.GUI`](https://github.com/pieeg-club/PiEEG/tree/main/1.GUI) | Python SDK: live graphs and saving data for Raspberry Pi 4 and 5 |
| [`1.GUI/dataset`](https://github.com/pieeg-club/PiEEG/tree/main/1.GUI/dataset) | Raw EEG with chewing and blinking (4-3-2-1 times), plus plotting scripts |
| [`Datasets`](https://github.com/pieeg-club/PiEEG/tree/main/Datasets) | Raw EEG with dry Ag/AgCl electrodes, 250 SPS |
| [`2.Software`](https://github.com/pieeg-club/PiEEG/tree/main/2.Software) | Legacy PiEEG desktop app and data-conversion scripts |
| [`ML_application`](https://github.com/pieeg-club/PiEEG/tree/main/ML_application) | Machine-learning example: record → alpha power → classifier |
| [Quick-start manual](https://github.com/pieeg-club/PiEEG/blob/main/Manual.%20Conenction%20and%20start%20-%20PiEEG1.pdf) | Printable PDF |
| [Wet EEG cap](https://github.com/pieeg-club/PiEEG/blob/main/Wet%20EEG%20cap%20-%20How%20to%20use%20it.pdf) | How to use the wet-electrode cap, PDF |

## Documentation

| Page | |
|---|---|
| [PiEEG-8 Intro](https://docs.pieeg.com/hardware/devices/pieeg-8/) | Overview and specs at a glance |
| [What's in the Box](https://docs.pieeg.com/hardware/devices/pieeg-8/required-equipment/) | What you need besides the shield |
| [How to Start](https://docs.pieeg.com/hardware/devices/pieeg-8/setup/) | Step-by-step setup and first signal checks |
| [Electrodes & Pinout](https://docs.pieeg.com/hardware/devices/pieeg-8/connections/) | Wiring, montage, GPIO pins |
| [Software](https://docs.pieeg.com/hardware/devices/pieeg-8/software/) | PiEEG Server, Python SDK, BrainFlow |
| [Signals & Datasets](https://docs.pieeg.com/hardware/devices/pieeg-8/examples/) | Example recordings, datasets, ML example |
| [Specification](https://docs.pieeg.com/hardware/devices/pieeg-8/specification/) | Data frame, µV conversion, ADS1299 registers |
| [Troubleshooting](https://docs.pieeg.com/hardware/devices/pieeg-8/troubleshooting/) | Fixes for SPI, GPIO, software and noise |
| [Safety](https://docs.pieeg.com/hardware/devices/pieeg-8/safety/) | Battery-only operation and responsible use |


## Citation

If you use PiEEG-8 in research, please cite:

```
I. Rakhmatulin et al. PIEEG: Turn a Raspberry Pi into a Brain-Computer-Interface
to measure biosignals. arXiv:2201.02228, 2022.

I. Rakhmatulin et al. Raspberry Pi Shield – for measure EEG (PIEEG). 2021 5th International
Conference on Electrical, Electronics, Communication, Computer Technologies and Optimization
Techniques (ICEECCOT), pp. 410–413. DOI: 10.1109/ICEECCOT52851.2021.9707969
```

## License

Software and SDK: **MIT**. Hardware use is subject to the [PiEEG liability notice](https://pieeg.com/liability/).

## Contact

- 🌐 [pieeg.com](https://pieeg.com/)
- 📖 [docs.pieeg.com](https://docs.pieeg.com/)
- 💬 [Discord](https://discord.gg/5Ps24p47)
- ✉️ [pieeg@pieeg.com](mailto:pieeg@pieeg.com)
