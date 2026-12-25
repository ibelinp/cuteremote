# Set up the IC-7610

> **New, not yet tried with a radio.** These settings come from Icom's IC-7610 manual and
> wfview's IC-7610 definitions. If something here doesn't match your radio, please tell me.

Run an Ethernet cable from your router to the radio's **[LAN]** port, then work down this
list. Settings in **bold** are the ones that usually cause trouble.

| On the radio | Setting | Set to |
|---|---|---|
| `MENU » SET > Network` | **DHCP** | ON. Ships OFF, with a fixed address (192.168.0.10) that most home networks don't use |
| | **Default Gateway** | your router's address |
| | **Network Control** | ON (ships OFF) |
| | Power OFF Setting (for Remote Control) | Standby/Shutdown, optional: lets you switch the radio on remotely |
| | Control / Serial / Audio Port (UDP) | 50001 / 50002 / 50003 |
| `… Network > Network User1` | Network User1 ID | your choice; upper and lower case matter |
| | Network User1 Password | 8 to 16 characters, no spaces or `\`, not all the same |
| | Network User1 ID Administrator | YES |
| `MENU » SET > Connectors > MOD Input` | **DATA1 MOD** | **LAN**: FT8, JS8, digital voice, SSTV and APRS all transmit in DATA1 |
| | **DATA OFF MOD** | **LAN**: to talk in SSB, AM or FM from the computer. Ships as MIC,ACC, which leaves out LAN |
| | **LAN MOD Level** | 50% (as shipped), not 0% |
| `… Connectors > LAN AF/IF Output` | Output Select | AF |
| | **AF SQL** | OFF (Open) |
| `… Connectors > CI-V` | CI-V Transceive | ON |

**Now turn the radio off and on.** The network settings do nothing until you do.

Find the radio's address in your router's list of devices, or click **Find** beside the
address in CuteRemote's Connect window. In CuteRemote, click **Connect**, choose **IC-7610**,
and enter the address, port `50001`, and the user ID and password you just made. It helps to
reserve that address in your router so it doesn't change.

When CuteRemote connects to an IC-7610, it reads DATA OFF MOD, DATA1 MOD and LAN MOD Level, and
says in the status bar if one of them would stop your transmit audio. It only reads them; it
never changes them.

## If it doesn't work

| What happens | Try |
|---|---|
| No connection | DHCP ON, gateway filled in, Network Control ON, radio restarted |
| Login refused | Upper and lower case in the user ID |
| Keys up but no power in FT8, digital voice or any data mode | DATA1 MOD to LAN |
| Keys up but no power in SSB | DATA OFF MOD to LAN |
| Keys up but no power at all | LAN MOD Level above 0% |
| Received audio cuts in and out | AF SQL to OFF (Open) |
| Transmit audio too low or too high | Set the app's mic gain below clipping, then adjust LAN MOD Level on the radio |

CuteRemote shows the main receiver and its scope; the IC-7610's sub receiver isn't used.
