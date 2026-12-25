# Set up the IC-7760

> **New in CuteRemote 0.1.4, not yet tried with a radio.** These settings come from Icom's
> IC-7760 manuals and CI-V reference guide. If something here doesn't match your radio, please
> tell me.

The IC-7760 is two boxes. Run an Ethernet cable from your router to the **RF deck's [LAN]**
port. The controller connects only to the RF deck, with its own control cable: **don't plug the
controller into your router or a switch.** Then work down this list. Settings in **bold** are
the ones that usually cause trouble.

| On the radio | Setting | Set to |
|---|---|---|
| `MENU » SET > Network` | DHCP | ON (as shipped) |
| | Default Gateway | your router's address, if DHCP is OFF |
| `… Network > Remote Settings` | **Network Control** | ON (ships OFF) |
| | Control / Serial / Audio Port | 50001 / 50002 / 50003 |
| | Shutdown Function | Standby/Shutdown, optional: lets you switch the radio on remotely |
| `… Remote Settings > Network User1` | ID | your choice; upper and lower case matter |
| | Password | 8 to 16 characters, no spaces or `\`, not all the same |
| | Administrator | YES |
| `MENU » SET > Connectors > MOD Input` | **DATA1 MOD** | **LAN**: FT8, JS8, digital voice, SSTV and APRS all transmit in DATA1 |
| | **DATA OFF MOD** | **LAN**: to talk in SSB, AM or FM from the computer. Ships as MIC,USB,ACC, which leaves out LAN |
| | **LAN MOD Level** | 50% (as shipped), not 0% |
| `… Connectors > LAN AF/IF Output` | Output Select | AF |
| | **AF SQL** | OFF (Open) |
| `… Connectors > CI-V` | CI-V Transceive | ON |

**Now turn the radio off and on.** DHCP and Network Control do nothing until you do.

In `MENU » SET > Network`, note **IP Address (LAN)**. That's the address CuteRemote connects
to; the Controller and RF Deck addresses are only for the link between the two boxes. In
CuteRemote, click **Connect**, choose **IC-7760**, and enter the address, port `50001`, and the
user ID and password you just made. **Find** beside the address fills it in for you. It helps
to reserve that address in your router so it doesn't change.

When CuteRemote connects to an IC-7760, it reads DATA OFF MOD, DATA1 MOD and LAN MOD Level, and
says in the status bar if one of them would stop your transmit audio. It only reads them; it
never changes them.

## If it doesn't work

| What happens | Try |
|---|---|
| No connection | Network Control ON, radio restarted, connecting to IP Address (LAN), the router cable in the RF deck |
| Login refused | Upper and lower case in the user ID |
| Keys up but no power in FT8, digital voice or any data mode | DATA1 MOD to LAN |
| Keys up but no power in SSB | DATA OFF MOD to LAN |
| Keys up but no power at all | LAN MOD Level above 0% |
| Received audio cuts in and out | AF SQL to OFF (Open) |
| Transmit audio too low or too high | Set the app's mic gain below clipping, then adjust LAN MOD Level on the radio |

CuteRemote shows the main receiver only; the IC-7760's sub receiver isn't used.
