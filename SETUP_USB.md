# Set up a USB cable

One cable carries everything: control, the waterfall, and audio both ways. There's no login and
no network to set up. Use the radio's own USB cable (USB-B on the IC-7300 and IC-7300MK2, USB-C
on the IC-705), straight into the computer rather than through a hub if you can.

The IC-705 on USB is what I run here. The IC-7300 and IC-7300MK2 should work the same way but
haven't been tried yet: [tell me](https://github.com/ibelinp/cuteremote/issues) how it goes.

## On the radio

All of these are under `MENU » SET > Connectors`. Settings in **bold** are the ones that usually
cause trouble.

| Menu | Setting | Set to |
|---|---|---|
| `CI-V` | **CI-V USB Port** | Unlink from [REMOTE] |
| | CI-V USB Baud Rate | Auto, or 115200 |
| | CI-V Transceive | ON |
| `MOD Input` | **DATA MOD** | USB, to transmit FT8, digital voice and the rest from the computer |
| | DATA OFF MOD | MIC, or a choice with USB to talk in SSB from the computer |
| `USB AF/IF Output` | Output Select | AF |
| | **AF SQL** | OFF (Open) |

## On the computer

**Mac:** nothing to install.

**Windows:** if no new COM port shows up when you plug the radio in, install the USB driver for
your radio from Icom's website, then plug it in again.

In CuteRemote, click **Connect** and set **Connection** to **USB cable**. Then:

| Field | Choose |
|---|---|
| Serial port | the radio's. On a Mac it's called `cu.usbmodem…`, `cu.usbserial…` or `cu.SLAB_USBtoUART`; on Windows, a COM port. **The IC-705 shows two: the first one is CI-V.** Click **Refresh** if you plugged in after opening the window |
| Baud rate | 115200, unless you set a fixed rate on the radio |
| Sound card in / out | the radio's sound card, called **USB Audio CODEC** |

The app reads which radio it is from the radio itself.

## If it doesn't work

| What happens | Try |
|---|---|
| "No CI-V answer" | CI-V USB Port to Unlink from [REMOTE]; on the IC-705, the other serial port |
| No serial port listed | A different cable or USB socket (some cables only charge), the driver on Windows, then **Refresh** |
| Waterfall but no sound | Sound card in set to USB Audio CODEC, and AF SQL to OFF (Open) |
| PTT works but no power in FT8 or digital voice | DATA MOD to USB |
| Transmit audio too low or too high | Set the app's mic gain below clipping, then adjust USB MOD Level on the radio |
