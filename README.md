# CuteRemote

<img src="images/icon.png" width="120" align="right" alt="CuteRemote icon">

**Your Icom on your Mac or Windows PC: over the network, or over one USB cable.**

by Pieter Ibelings (N4IP)

CuteRemote runs an IC-7300MK2, IC-705, IC-7760 or IC-7610 from your computer. You get the radio's live
spectrum and waterfall, its controls, and its audio both ways. FT8, JS8, APRS, SSTV and
digital voice are built in, so there are no virtual audio cables to set up and no second
program to run.

It's the sister of [SpectraRemote](https://github.com/ibelinp/spectraremote), my Mac app,
rebuilt so it runs on **Windows** too, and so it works with a plain **USB cable** as well
as the network.

![CuteRemote on an IC-705, watching APRS packets on 2 meters](images/main.png)

## Download

| | | Tested |
|---|---|---|
| **[Mac](https://github.com/ibelinp/cuteremote/releases/latest/download/CuteRemote-mac.dmg)** | Apple silicon (M1 or later), macOS 14 or later | ✅ Yes, on my own radios, every day |
| **[Windows](https://github.com/ibelinp/cuteremote/releases/latest/download/CuteRemote-windows.zip)** | Windows 10 or 11, 64-bit (x64) | ✅ Yes, with a radio |

> **Windows users:** the Windows version is the same program, built from the same code, and it
> has now been tried with a radio. It still gets less use than the Mac one, so please
> [tell me how it went](https://github.com/ibelinp/cuteremote/issues), good or bad.

This is a **beta**. It's free to use, and it isn't open source: this page has the program,
not the code. Updating keeps your settings.

> ⚠️ **CuteRemote comes as is, with no warranty.** It can make your radio transmit, so a
> control operator must be present whenever it's connected: see [On the air](#on-the-air).

**Mac:** open the DMG and drag CuteRemote to Applications.

**Windows:** unzip the folder anywhere you like (Documents is fine) and run
`CuteRemote.exe`. Keep the files together: the program needs the ones beside it. There's no
installer: to remove it, delete the folder. The first
time, Windows SmartScreen says it "protected your PC", because the program isn't signed. Click
**More info**, then **Run anyway**.

## Which radios

| Radio | Network | USB cable |
|---|---|---|
| **IC-7300MK2** | ✅ Ethernet | should work, not yet tried |
| **IC-705** | ✅ Wi-Fi | ✅ |
| **IC-7300** (the original) | no network port | should work, not yet tried |
| **IC-7760** | new in 0.1.4, not yet tried: [setup](SETUP_IC-7760.md) | should work, not yet tried |
| **IC-7610** | new in 0.1.5, not yet tried: [setup](SETUP_IC-7610.md) | should work, not yet tried |

The ✅s are what I run here. "Should work" means the radio speaks the same language over
USB, but I haven't had one on my desk. If you try one, please
[let me know](https://github.com/ibelinp/cuteremote/issues). Other Icom radios aren't
supported yet.

**Network or USB?** USB is the simplest: one cable, no menus about IP addresses, and the
cleanest audio. The network lets you sit anywhere in the house. **The IC-705's only network
connection is Wi-Fi**, so some packets get dropped on the way: you may hear short gaps, and your
transmit audio can break up. Keep the radio close to your access point, or use the USB cable.

## Set up the radio

The radio needs a few menu settings, once. The steps for your radio and connection:

- [IC-7300MK2 on the network](SETUP_IC-7300MK2.md)
- [IC-705 on Wi-Fi](SETUP_IC-705.md)
- [IC-7760 on the network](SETUP_IC-7760.md) (new, not yet tried with a radio)
- [IC-7610 on the network](SETUP_IC-7610.md) (new, not yet tried with a radio)
- [Any of them on a USB cable](SETUP_USB.md)

On the network, click **Find** beside the address in the Connect window: it looks for Icom
radios on your network and names them, so you don't have to look up the address.

## What it does

- **Tune by eye.** Click or scroll on the spectrum or waterfall. With **AUTO** on, the levels set
  themselves. Pick from dozens of colour maps.
- **Run the radio.** Bands, modes, filters, split, power, tuner and meters on one screen.
- **Shape the filter.** SHIFT and WIDTH slide and narrow the passband while you listen.
- **Talk** with your computer's microphone. Hold PTT, or hold the **space bar**, or **LOCK** it on.
- **Work FT8 and JS8** without another program.
- **Use APRS** on 2 meters with the IC-705: a map, weather, beacons and messages.
- **See where the band is open**, worked out from the FT8 stations you hear.
- **Talk in digital voice:** [RADE V1 and V2, Mondrian, NORA, PACE and Escher](#digital-voice), with
  nothing else to install.
- **Find digital voice on the band:** **FIND DV** tells you when RADE, NORA, PACE or Mondrian is on
  the air, [and which](#find-dv).
- **Send and receive SSTV pictures.**
- **Record** what you hear as a WAV file.
- **Identify** with one click: **CW ID** in Morse, or **FFT ID**, which draws your callsign on the
  other station's waterfall.
- **Share the radio** with WSJT-X, fldigi and other Hamlib programs (rigctld on port 4532).

## Digital voice

Five kinds are built in, all for both receive and transmit. Click one, and when a signal comes
in you hear the voice instead of the radio's audio. To talk, hold PTT as usual. In Mondrian,
NORA and Escher, wait for the green **TALK** light first. In PACE you can talk at once.

| | Where | Who you can talk to |
|---|---|---|
| **RADE V1 and V2** | HF, on SSB | anyone using [FreeDV](https://freedv.org) RADE |
| **[Mondrian](https://ibelinp.github.io/mondrian-vocoder-demo/)** | HF, on SSB | other Mondrian stations |
| **[NORA](https://github.com/ibelinp/nora-vocoder)** V1 and V2 | HF, on SSB, narrower | other NORA stations on the same version |
| **[PACE](https://github.com/ibelinp/pace-vocoder)** | HF, on SSB, 0.6 kHz wide | other PACE stations on the same version |
| **[Escher](https://ibelinp.github.io/escher-vocoder-demo/)** | FM, on 10 meters and up | other Escher stations |

CuteRemote and SpectraRemote use the same digital voice, so they can talk to each other.

- **RADE** listens for V1 and V2 at the same time. You pick which one to send; V2, the one
  FreeDV 3.0 uses, is the default. **CLEAN** keeps a V2 signal inside its own channel, with far
  less splatter beside it.
  **V2EXP** sends the same V2 signal, but receives V2 with RADE2-RX, my own experimental
  receiver: a neural network that goes straight from the received carriers to speech. Switch
  between V2 and V2EXP while listening to compare; it reads the V2 callsign too.
- **Mondrian** is my own neural digital voice for HF: clear, full speech with no hiss, in an
  ordinary SSB channel, and it gets rougher little by little instead of cutting out.
  [Hear it next to SSB and RADE](https://ibelinp.github.io/mondrian-vocoder-demo/).
- **NORA** is a narrower experiment based on Mondrian. **V2**, the default, is about 0.8 kHz
  wide and V1 about 1.4 kHz. Mondrian can't hear either, and V1 and V2 can't hear each other,
  so both ends must pick NORA and the same version. SpectraRemote 0.9.13 has V1 only.
- **PACE** is my narrowest digital voice yet, about 0.6 kHz wide. It can't hear Mondrian or
  NORA, nor they it. It sends your callsign by itself at both ends of every over and in your
  pauses, so there's no wait before you talk.
- **Escher** is the same idea for FM channels.
  [Hear it next to ordinary FM](https://ibelinp.github.io/escher-vocoder-demo/). It was designed
  for a software-defined radio. Here it goes through the radio's normal FM audio, so it needs a
  much stronger signal than on the Escher page.

Your callsign goes out with every over in RADE V2, Mondrian, NORA, PACE and Escher, and the panel shows
the station you're hearing. Tick **REPORT** to show your station on the public
[FreeDV Reporter](https://qso.freedv.org) (RADE) or
[HF Digital Voice Reporter](https://hamdv.rfcake.com) list. It's off until you do.

### FIND DV

Click **FIND DV** in the spectrum's top-right corner, and CuteRemote listens in USB for RADE V1 and
V2, NORA V1 and V2, PACE and Mondrian. When it hears one, a bar in the mode's colour marks the
signal, a tag shows the mode, an SNR estimate and how far off tune it is, and that mode's button
lights up with its version. Click the lit button to listen. FIND DV only tells you: it never changes
your mode, tuning or any radio setting. It's N4IP's digital voice detector, as in SpectraRemote.

## On the air

You are the control operator, and you are responsible for everything your station transmits.
CuteRemote is provided as is, with no warranty of any kind (see [LICENSE.txt](LICENSE.txt)).

- **Be there whenever it can transmit.** Some modes transmit by themselves: the timed APRS
  beacon, APRS replies and acknowledgements, and FT8 and JS8 auto-sequencing. Don't leave a
  station running unattended.
- **Set your radio's own Time-Out Timer (TOT)**, so the radio unkeys itself whatever happens
  to the network or the computer. A remote over Wi-Fi can lose its link in the middle of a
  transmission.
- **Start with low power**, and keep an eye on the radio when you transmit. FFT ID and CW ID
  transmit as soon as you click them.

## Something not working?

Check the setup page for your radio first; it's nearly always one setting. If that doesn't fix
it, [open an issue](https://github.com/ibelinp/cuteremote/issues) with:

- your radio, and network or USB;
- Mac or Windows, and its version;
- the version number at the top of the window;
- what you did and what happened. **Settings › Help › Show log file** helps a lot.

Please leave out passwords. Reports of things that work are welcome too, especially from Windows.

## License

Free for personal, non-commercial use. CuteRemote is **not open source**: these are release
copies to download and enjoy. Please share the link to this page rather than the files. Later
versions may have different terms. See [LICENSE.txt](LICENSE.txt), and
[THIRD_PARTY.md](THIRD_PARTY.md) for the open-source work it builds on, with thanks.

GitHub adds "Source code" links to every release. They contain only these pages.

CuteRemote is not made, endorsed or supported by Icom. Icom and its model names are trademarks
of Icom Inc.

73, Pieter N4IP
