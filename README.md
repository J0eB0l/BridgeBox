<p align="center"><img alt="BridgeBox, powered by AFC. Use your Bambu AMS with Klipper. The closed BridgeBox case beside its board." src="assets/readme/hero-dark-2026-12-28.webp" width="100%"></p>

# BridgeBox

BridgeBox connects a stock Bambu AMS to a Klipper printer through AFC-Klipper-Add-On (AFC). No need to Open<sup>the</sup>AMS, replace its board, or change its firmware.

Running on hardware: AMS 1, AMS 2 Pro, AMS HT, AMS Lite, BMCU, and Bambu's filament switch.

Order one: **[BridgeBox at Pulsar 3D](https://pulsar-3d.com/products/bridgebox)**

The full page: **[bridgebox.dev](https://bridgebox.dev/)**

Setting it up with AFC: **[bridgebox.dev/docs](https://bridgebox.dev/docs/)**

## BridgeBox overview

[![Play the BridgeBox video: the case and its ports, how to hook it up, how AFC drives the AMS through it, drying, and the optional touchscreen](assets/readme/video-poster-2026-12-28.webp)](https://bridgebox.dev/#video)

<sub>Plays on bridgebox.dev. Or [download the MP4](assets/video/bridgebox-overview-2026-12-28-bmcu.mp4) (23 MB).</sub>

Two short simulated walkthroughs are [on the same page](https://bridgebox.dev/#setup-videos): [setting it up over WiFi](assets/video/bridgebox-wifi-install-2027-01-01.mp4) (82 seconds) and [two AMS units with a filament switch](assets/video/bridgebox-filament-switch-2027-01-01-b.mp4) (102 seconds).

## Why BridgeBox?

Bambu makes useful AMS hardware, but normally you need a Bambu printer to use it. You can't just plug an AMS into a Klipper machine and expect it to work.

BridgeBox gives Klipper users another option. Whether you're running a Voron, a custom build, or another AFC-compatible printer, you can use an AMS without swapping its electronics.

## How it works

BridgeBox plugs into the four-pin connector on the filament buffer, where a Bambu printer would normally connect. It communicates with the AMS over its existing connection while AFC handles everything from Klipper.

**Nothing on the AMS needs to change.** You don't have to replace a board, flash custom AMS firmware, or open the case. Want to use the AMS with a Bambu printer again? Disconnect BridgeBox and plug the AMS back into it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wiring-dark.webp">
  <img alt="Three wiring paths compared. With a Bambu printer, the printer drives the RS-485 bus to the filament buffer and on to the AMS. With BridgeBox, a Klipper host connects over USB or WiFi to BridgeBox, which drives the same RS-485 bus to the same unmodified buffer and AMS. An AMS Lite has no buffer, so BridgeBox is wired straight to it, in the place of the A1&#x27;s cable." src="assets/readme/wiring-light.webp" width="100%">
</picture>

<sub>BridgeBox uses the AMS's existing connections and firmware. The standard AMS keeps its original buffer and cables. The AMS Lite connects directly because it doesn't have a buffer.</sub>

## What BridgeBox supports

### Automatic filament changes

Print with multiple colors or materials using Klipper and AFC. AFC handles filament loading, unloading, and changes between tools.

### RFID spool detection

Insert a Bambu-tagged spool and BridgeBox reads its material, color, and temperature information automatically.

With Spoolman 0.27 or newer, each tag is linked to its spool with Spoolman's own tag links, so the spool is found again in whichever bay it goes into. Multi-color spools come in with every color and the way they run, from Bambu's list for Bambu spools and from SpoolmanDB for other brands. For a tag Spoolman doesn't know yet, open its Add tag dialog and put the spool in a bay: the scan fills it in. Or turn on `auto_spoolman_create` and AFC makes a new spool from the tag.

### Remaining filament tracking

On supported AMS models, a genuine Bambu RFID spool can be measured to estimate how much filament is left. The result appears in Spoolman and your printer's web interface.

The AMS rotates the spool and uses its encoder and RFID reader to calculate the remaining percentage from one revolution.

This measurement requires a genuine Bambu RFID tag. Other spools still work for printing, but their remaining weight must be entered or tracked separately. The AMS Lite doesn't support this measurement.

### Filament drying

For AMS models with built-in heaters, start or stop drying from your printer interface and monitor temperature and humidity.

Supported AMS models can also rotate spools during drying. The filament needs to be unloaded from the feeder so the spool can turn freely.

### Error detection and recovery

AFC detects failed loads and jams, retries when possible, and pauses the print if it can't recover.

If BridgeBox loses its connection during a print, AFC pauses the job. Short interruptions during a filament load have a separate timeout.

When filament runs out, AFC can pause the print or switch to a configured backup lane. The AMS can then feed out the remaining filament for removal, or the print can use it up first.

### Multiple AMS units

A single BridgeBox supports up to four AMS 1, AMS 2 Pro or BMCU units plus eight AMS HT units, for a total of 24 filament slots. This limit comes from the AMS bus addressing system.

You can add another BridgeBox if you need more slots. AFC keeps the units and tool assignments separate.

### Filament switch

Put Bambu's filament switch on the bus and any lane can load into either of two extruders. AFC sets the switch for every load, finds its inlets and outlets by feeding a lane through it, and moves a lane to the other extruder when a print calls for it. The switch can be plugged in or taken out while Klipper runs.

### BMCU

A BMCU runs beside Bambu's own units or by itself, on any BMCU firmware. It claims a bay, and its lanes and tool numbers come and go with it. AFC comes with BMCU firmware of its own that can hold each lane right at your splitter. The [BMCU section](#bmcu-support) has the rest.

### AMS firmware updates

Update an AMS 1, AMS 2 Pro or AMS HT to Bambu's own firmware from your printer's web interface or the touchscreen display, with no Bambu printer. Pick the unit, then one of the two newest versions for its model. The printer downloads the image directly from Bambu's servers, or uses one you saved beside the updater if it has no internet: BridgeBox itself hosts no Bambu firmware. Klipper keeps running, and only the units on that BridgeBox read offline until it is done.

When BridgeBox first sees a unit on older firmware, it offers the newest version. Choose Not now and it won't ask about that unit again.


## AMS model comparison

All five work with BridgeBox and AFC. The differences below come from each unit's hardware and filament path.

| Feature | AMS 1 | AMS 2 Pro | AMS HT | AMS Lite | BMCU |
|---|---|---|---|---|---|
| Spool slots | 4 | 4 | 1 | 4 | 4 |
| Connection | Stock buffer; shared bus | Stock buffer; shared bus | Stock buffer; shared bus | Direct cable; dedicated BridgeBox | Shared bus, like an AMS 1 |
| Multiple units | Up to 4 enclosed units total | Up to 4 enclosed units total | Up to 8 HT units | One Lite per BridgeBox | Counts toward the 4 enclosed units |
| Toolhead sensing | AMS buffer; printer sensors configured in AFC | AMS buffer; printer sensors configured in AFC | AMS buffer; printer sensors configured in AFC | Optional toolhead sensor; odometer can detect arrival | Optional toolhead sensor; buffer and odometer can detect arrival |
| Buffer / hub | Stock AMS buffer | Stock AMS buffer | Stock AMS buffer | No stock buffer; optional external buffer | A buffer of its own in every lane |
| RFID tags | Material, color, temperatures, spool identity | Material, color, temperatures, spool identity | Material, color, temperatures, spool identity | Material, color, temperatures, UID and reel UUID | No tag reader |
| Untagged spools | Supported; set lane details | Supported; set lane details | Supported; set lane details | Supported; set lane details | Supported; set lane details |
| Drying | No built-in heater | Built-in heater; up to 65 °C | Built-in heater; up to 85 °C | No built-in heater | No built-in heater |
| Temperature / humidity | Model-dependent reporting | Temperature and humidity reporting | Temperature and humidity reporting | No built-in humidity sensor | No built-in sensors |
| Remaining filament | Estimate on supported tagged spools | Estimate on supported tagged spools | Estimate on supported tagged spools | Uses Spoolman or manually set weight | Uses Spoolman or manually set weight |
| Load / unload | Controlled through AFC | Controlled through AFC | Controlled through AFC | Controlled through AFC; parks filament clear of splitter | Controlled through AFC; lanes can wait at the splitter |
| Path management | Learns path on first load | Learns path on first load | Learns path on first load | Learns path on first load via odometer | Learns path on first load via odometer |
| Overfeed protection | AFC loading limits and sensor checks | AFC loading limits and sensor checks | AFC loading limits and sensor checks | Stops 250 mm past learned path | AFC loading limits and sensor checks |
| Jam handling | AFC detects and handles failed loads | AFC detects and handles failed loads | AFC detects and handles failed loads | AMS Lite stall reporting and AFC handling | AFC detects and handles failed loads |
| Filament grip / clogs | Printer/AFC sensor configuration | Printer/AFC sensor configuration | Printer/AFC sensor configuration | Odometer checks movement and can trigger AFC pause | Every load is checked for grip and fed again if it slipped |
| Stuck spool | AMS errors handled by AFC | AMS errors handled by AFC | AMS errors handled by AFC | AMS Lite reports stuck/tangled spool | Handled by AFC |
| Firmware updates | Bambu's firmware, from the printer or the display | Bambu's firmware, from the printer or the display | Bambu's firmware, from the printer or the display | Not through BridgeBox | Over its own USB port; AFC comes with firmware for it |

## AMS Lite support

The AMS Lite is the four-spool system used with the Bambu A1 series. Since it doesn't have a buffer or built-in dryer, its setup is different from the enclosed AMS models.

**It has its BridgeBox to itself.** BridgeBox goes on the AMS Lite's cable in the A1's place. Nothing else can share that bus, and AFC refuses a setup that tries, so boxed units and HTs go on a second BridgeBox on the same printer.

**A toolhead sensor is optional.** A boxed AMS feels the filament arrive at its buffer. An AMS Lite has nothing like that, so it feeds until the filament reaches the toolhead, then lets go and the extruder pulls, the same way an A1 runs it. Its four tubes meet at a splitter at the toolhead. A filament switch after the splitter, before the extruder gears, ends every load for all four trays, and on a Snapmaker U1 the U1's own sensor counts. Without one, the AMS Lite's own odometer ends the load: when the tip reaches the extruder gears it stops moving, and the feed stops there.

**It learns its own path.** On the first load it measures the run from the AMS Lite to the sensor, or to the gears, with its odometer and keeps that figure. After that, a load that runs well past it without arriving is stopped, instead of pushing filament somewhere it shouldn't go. A feed that stops well short of it isn't taken as arrived. BridgeBox waits for the AMS Lite's own stall report and only then fails the load as a jam, so a brief hesitation never stops a print.

**The odometer keeps watch.** The AMS Lite counts the filament leaving each tray, even with its motor off. Once a load ends, the extruder takes over, and the count has to move with it. That proves the gears have hold of the filament; if the count stands still, the load fails instead of printing into the air. While printing, an extruder that keeps pushing while the count stands still means a clog, and AFC pauses the print. The AMS Lite reports a stuck or tangled spool itself, and BridgeBox stops the load and names the tray.

**Tags work as on the other units.** When a spool goes in, BridgeBox asks the AMS Lite to read its tag, the way an A1 does. A Bambu tag brings the material, color, temperatures and spool weight, along with the tag's own UID and the reel's UUID, so Spoolman links the spool and finds it again in any tray. An untagged spool loads and prints the same; you set the lane.

**It doesn't measure what's left.** A boxed AMS can turn a tagged spool to measure it. The AMS Lite can't, and it doesn't on an A1 either, so its lanes keep the weight Spoolman or you set.

**Unloads stop short.** Its spring-loaded holders take back only a little filament, so it never reels the tube home. With a sensor, it pulls back until the sensor clears, then 30 mm more (set that to clear your splitter). Without one, it pulls back a set distance, counted on the odometer. Either way it parks there, out of the other trays' way and ready for its next load. To take a spool out, eject the lane: the AMS Lite lets go and you pull the filament out by hand.



<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/ams-lite-dark.webp">
  <img alt="An AMS Lite&#x27;s four trays, not to scale. Four tubes run from the AMS Lite to a splitter at the toolhead, then one path through an optional toolhead sensor to the extruder gears. Tray 1 is loaded and stops at the sensor, or at the gears where its odometer stalls when there is no sensor; the other three are parked back in their own tubes, clear of the splitter. The path length from the AMS Lite is learned on the first load. An eject lets the tray go so the filament can be pulled out by hand." src="assets/readme/ams-lite-light.webp" width="100%">
</picture>

<sub>Not to scale. All four trays share the splitter and the toolhead sensor, if there is one. A load ends at the sensor, or without one where the odometer stalls at the extruder gears, and an unload pulls back just far enough to clear the splitter instead of reeling the tube home.</sub>

## BMCU support

The BMCU is a community-built feeder for four spools that stands in for an AMS 1. BridgeBox runs it on the same bus as Bambu's own units, or by itself.

**It takes a bay like any other unit.** A BMCU counts as one of the four boxed units a BridgeBox runs, in any mix with AMS 1 and AMS 2 Pro units, with up to eight AMS HTs beside them. AFC recognizes it by itself. Its lanes and tool numbers show up without a config edit and come back the same after a restart.

**Any BMCU firmware works.** Keep the one your BMCU has, or flash the one that comes with AFC. AFC's firmware takes its address from BridgeBox, slows the feed as the filament reaches the extruder, and can hold each lane right at your splitter. It is built from Paweł Jarczak's BMCU-C and comes with its source.

**A toolhead sensor is optional.** With one, the BMCU feeds until the sensor sees the filament, then presses it into the extruder gears. Without one, the lane ends the load itself: at the gears its buffer fills up and its odometer stops, and the feed stops there.

**Every load is checked.** The extruder turns, and the lane has to see the filament move with it. That proves the gears have hold of it. If they don't, AFC backs the lane off and feeds it again. A lane that still won't load is pulled back, and AFC pauses the print and says why.

**Lanes wait at your splitter.** With AFC's firmware, you set how far from the BMCU each lane waits. A new spool is fed to that point as soon as it goes in, and an unload stops there, so a filament change only runs the last stretch. On other firmware, an unload pulls back the length that firmware was built with, and AFC learns that length from the first one.

**It learns its own path.** On the first load, the lane's odometer measures the run from the BMCU to the extruder, and AFC keeps that figure for the unit. After that, a load that runs well past it is stopped.

**Spools come from Spoolman or from you.** Pick a lane's spool in Spoolman, or set its material and color by hand, and AFC counts its weight down as it prints. When the spool ends, AFC pauses the print or changes to the lane's backup.

The [BMCU page](https://bridgebox.dev/docs/bridgebox/bmcu.html) of the documentation covers wiring, setup and AFC's firmware.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/bmcu-dark.webp">
  <img alt="A BMCU&#x27;s four lanes, not to scale. Each lane has a feeder and a buffer of its own. Four tubes run from the BMCU to a splitter, then one tube runs into the toolhead, through an optional toolhead sensor to the extruder gears. Lane 1 is loaded: its load ended at the gears, where its buffer filled up and its odometer stopped. The other three lanes are parked just short of the splitter. The path length from the BMCU to the extruder is learned on the first load. An eject pulls the filament all the way back to the BMCU." src="assets/readme/bmcu-light.webp" width="100%">
</picture>

<sub>Not to scale. Each lane has a feeder, an odometer and a buffer of its own, and all four share the splitter and the toolhead sensor, if there is one. A load ends where the lane's buffer fills up at the extruder gears, and an unload parks the lane short of the splitter, ready for its next load.</sub>

## TPU feed assist support

Print soft TPU beside your AMS. Bambu Lab's TPU Feed Assist Module takes its power from the BridgeBox and pushes the filament to the toolhead you pick, and one command sets it all up.

**Popups lead the way.** Run `AFC_TPU_ASSIST` and pick the extruder the module is on. AFC unloads that toolhead, shows each step, feeds the TPU slowly to the nozzle and asks whether it came out.

**TPU gets a tool number of its own.** Slice for it like for any other filament. The lanes of your AMS units keep theirs, and the other toolheads keep working as before.

**On when you need it, off when you don't.** Run the command again to unload the TPU or turn the module off. AFC then gives the toolhead back to its usual lanes. It stays on over a restart, so a spool of TPU can stay loaded.

The [TPU Feed Assist page](https://bridgebox.dev/docs/bridgebox/tpu-assist.html) of the documentation has every step and option.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tpu-assist-dark.webp">
  <img alt="Three popups in Fluidd's style: one asks which extruder the TPU feed assist module is connected to, one lists the four steps to load TPU, and one asks whether TPU came out of the nozzle, with the buttons Yes and No, feed again." src="assets/tpu-assist-light.webp" width="100%">
</picture>

<sub>AFC's own popups, shown in Fluidd.</sub>

## What you'll need

### A Klipper printer running AFC

BridgeBox works with [AFC-Klipper-Add-On](https://github.com/AFCProject/AFC-Klipper-Add-On). If you already run AFC with a BoxTurtle or similar, an AMS becomes another thing it can drive.

### A 24 V 2–4 A supply

The AMS was powered by the printer; now it needs its own, which is not in the box. Any 24 V adapter from 2 to 4 A does it: the draw stays under 1 A even with an AMS 2 Pro drying on it, and a 2 A fuse on the board holds the ceiling whatever you plug in. The barrel matches an AMS 2 Pro's own adapter, so a spare one goes straight in. Buying rather than raiding a drawer? One AMS 2 Pro can dry off this supply; any other unit drying at the same time needs an adapter of its own.

### A 4-pin buffer cable

It connects the filament buffer to BridgeBox, in the place of the Bambu printer's own cable. It is not included. An AMS Lite has no buffer and connects with its own cable instead.

### One dryer can run off the bridge

One AMS 2 Pro can dry on the bridge's own supply, over the same wire as everything else. A second one heating off that wire would pull the supply down and reset every unit on it, so AFC won't start it while the first is drying on bridge power. Plug an adapter into either one, even mid-cycle, and the block lifts. An AMS HT always needs its own mains cord to heat.

### USB or WiFi, with nothing to type

Plug BridgeBox in over USB and AFC finds it by itself, with no serial port to look up. For WiFi, join the hotspot BridgeBox puts up, pick your network on the page it shows, and Klipper gives it a private key, so there is no key to type. Start it on USB and it moves over to WiFi by itself once it has joined. To move it to another printer, AFC clears its WiFi, or plug it into the new printer over USB.

### One config section, then swap units freely

This is a maker's product, not an appliance, so there is Klipper config to set up. Only once, though: AFC's installer writes one BridgeBox section, and that section builds every unit, bay and sensor for you. After that the hardware is yours to rearrange. Plug an AMS in or pull one out while everything is running and it claims its own bays there and then — spare bays are held open for exactly that, so the ones you already had never shift and your Spoolman spools and tool numbers stay put.

### An AMS Lite needs a BridgeBox of its own

Nothing else can share its bus, so boxed units and HTs go on a second BridgeBox. A toolhead sensor is optional: a filament switch after the splitter its four tubes share ends each load (on a Snapmaker U1, the U1's own sensor), and without one the AMS Lite's odometer finds the extruder gears. The [AMS Lite section](#ams-lite-support) has the rest.

## Technical specifications

| | |
|---|---|
| **Works with** | Bambu Lab AMS 1 · AMS 2 Pro · AMS HT · AMS Lite, all stock and unmodified; BMCU, on any BMCU firmware; Bambu Lab's filament switch and TPU Feed Assist Module |
| **How many** | 4 boxed units (AMS 1, AMS 2 Pro or BMCU) + 8 HT per BridgeBox, 24 bays (Bambu's limit, not ours), or one AMS Lite on its own. A printer can run more than one BridgeBox |
| **Connects at** | The filament buffer's 4-pin socket, the printer's own plug. On an AMS Lite, its cable in the A1's place |
| **Bus** | RS-485, half-duplex, 1,228,800 baud |
| **Link to the printer** | USB or WiFi, plain text. Found by itself on USB; WiFi set up from its own hotspot, with no key to type. The host never touches the bus |
| **Power** | 24 V, 2–4 A adapter (not included). 2 A fuse on the board. Same barrel as an AMS 2 Pro's. One AMS 2 Pro may dry on it; other dryers need their own supply |
| **Addressing** | Boxed units claim 0x00–0x03, HT units 0x80–0x87, at power-up. An AMS Lite has the bus to itself |
| **If the link drops** | Print pauses after 5 s of silence; a load in progress rides out 12 s |
| **Enclosure** | 3D-printed enclosure; STL files included |
| **Updates** | Over USB, or over the air on WiFi. Ships flashed |
| **Reversible** | Nothing on the AMS is modified. Unplug it and it goes back on a Bambu printer |

## Optional touchscreen display

Use a compatible 5-inch touchscreen to check filament slots, loaded spools, and drying status without opening Mainsail or Fluidd.

**This one is firmware, not hardware.** It is an image you flash onto a BTT Panda Touch or K-Touch — the same board under two names, sold as a Bambu accessory — which turns it into a display for your printer instead. If one is already sitting in a drawer since you stopped using it, that is the whole cost of this.

It follows every unit on the bridge, all twelve if you have them, one on the screen at a time. The Unit button at the top opens a list of them with each bay's color and material, so you can see the whole chain at a glance and tap the one you want.

**Not only the AMS.** Tick *All AFC units* in that list and every other unit AFC runs joins it: Box Turtle, Night Owl, Quattro Box, EMU, HTLF, ViViD, Claymore, ACE, ACE 2, OpenAMS, a toolchanger's tools. Each gets the same card, with its lanes, spools and weights, the box temperature and humidity when it reports them, and its buffer when it has one. A lane with an AFC RFID reader, on an ACE 2, an OpenAMS, a ViViD or a Box Turtle, gets Scan Tag too, which reads the tag where the spool sits and fills in the lane. A unit with more than four lanes pages through them four at a time.

Every bay tile shows the filament, how full the spool is, its print temperatures and Spoolman spool. Its T# / Runout button sets the tool number and the infinite-runout lane from any lane on the printer, and Scan Tag reads the spool's tag. Tap the spool itself to load, unload or eject it, or reset the lane. It dims itself when it has been left alone, and a tap brings it straight back.

**Heater control on the units that have one.** An AMS 2 Pro, an AMS HT, an Anycubic ACE and an ACE 2 each get a Dryer Menu on their card: it works like OrcaSlicer's AMS drying window. Pick the filament type and it sets the temperature and time from OrcaSlicer's drying table for that unit, which you can still change. Next checks the spools in the unit and marks any that would soften at that temperature, and Start drying shows OrcaSlicer's start steps until the unit reports that it is drying. It offers only what each unit accepts: up to 65 °C on an AMS 2 Pro, 85 °C on an HT, the ACE's configured ceiling, and spool rotation where the AMS supports it. The AMS HT card shows the dryer's state as a ring with the humidity, temperature and time left. Units without a heater show their temperature and humidity only.

**Every printer you run.** The printer button in the top bar names the printer on screen, the way Mainsail or Fluidd name it, and opens a list of every printer the panel has logged into, up to eight, each with its state and print progress. Tap one and the panel switches to it on the spot, on the same WiFi. Add printer asks for a new one's address, and a swipe left on a saved printer deletes it. Settings has Change WiFi, which keeps the saved printers, beside Log out.

**The filament switch.** A unit on a filament switch carries a chip naming the extruders it feeds, each bay says which one its lane loads to, and Load on a lane that can go either way asks which extruder to use.

**AMS firmware from the panel.** Settings > Flash AMS lists each AMS unit with the firmware it runs and whether Bambu has a newer one. Pick a unit and a version, confirm, and the printer's AMS updater writes it while Klipper keeps running. The panel's own update page has the same on its AMS card.

The touchscreen connects over Wi-Fi and doesn't control the filament bus directly. Disconnecting the display won't interrupt a print.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/panel-dark-169.webp">
  <img alt="Eight screens from the BridgeBox touchscreen. First, the home screen: a status bar with the BridgeBox name, the bridge firmware version, Online, a Unit button reading AMS 1, a settings cog and a printer button reading Voron Trident, and below it one AMS 2 Pro card with humidity, chamber temperature, status, a buffer gauge and a Dryer Menu button, beside four bay tiles. Each tile shows its tool number and lane, a ring in the spool's color showing how full it is, the filament, weight, temperatures, a Spool ID button, a T# / Runout button and a Scan Tag button; the third is marked In tool. Second, the Units list with All AFC units ticked: an AMS 2 Pro, an AMS HT, a Box Turtle, an ACE 2 drying at 50 C and an OpenAMS, each row with a chip per lane in its spool color. Third, the AMS HT card drying: one lane of PA6-CF, and beside it the dryer's ring at 85 C target, Drying, with humidity 6 percent, temperature 85 C and 7 hours 12 minutes left, above the Dryer Menu button. Fourth, the Dryer Menu: the unit's state on the left, and on the right twelve filament type buttons with PA-CF picked, temperature 85 C and time 12 hours with minus and plus buttons, the line PA-CF preset on an AMS HT: 85 C, 12 h, and Stop and Next. Fifth, the popup a tapped spool opens, with Load, Unload, Eject and Reset lane. Sixth, the Printers list: four saved printers with their addresses, the one on screen marked Showing, one printing at 42 percent, one paused at 77 percent and one offline, with Add printer at the top. Seventh, Load through the filament switch: E0, the extruder the lane is set to, or E1, which moves the lane to it. Eighth, the Flash AMS list from Settings: two units, each with its model and firmware, the first marked 05.00.22.22 is out." src="assets/readme/panel-light-169.webp" width="520">
</picture>

<sub>The panel's own screens, rendered from its firmware. One unit fills the screen at a time; the Unit button opens a list of every unit on the bridge, and with All AFC units ticked, every other AFC unit on the printer too, like the ACE 2. Units with a heater have a Dryer Menu that sets the temperature and time from the filament type, as on the AMS HT. Tap a spool for Load, Unload, Eject and Reset lane. The printer button switches between printers, Load through a filament switch asks for the extruder, and Settings > Flash AMS shows each AMS unit's firmware and offers Bambu's newer one.</sub>

## BridgeBox on HelixScreen

Run your AMS from [HelixScreen](https://github.com/prestonbrown/helixscreen). The open source touchscreen interface for Klipper controls BridgeBox through AFC, advanced features included: drying, hot-swapped units, the filament switch and spool tags are all on your printer's screen.

- **Hot-swap.** Connect another AMS and it joins the screen by itself, bays, spools and dryer included. Unplug it and it leaves just as cleanly.
- **Drying.** Start and stop drying on an AMS 2 Pro or AMS HT, choose the temperature and a time of up to 24 hours, and turn the spools while they dry. Chamber temperature and humidity are on the same screen.
- **Drawn to match.** Each unit is drawn as the model it is, down to the BMCU, with every spool in its own color.
- **Filament switch.** Load a lane that sits behind a filament switch and HelixScreen asks which toolhead it should feed, then sets the switch for you.
- **Spool tags.** Tap a slot and choose Scan Spool Tag to read the spool where it sits and fill in the lane.
- **Everyday use.** Filament changes, Spoolman spools and the rest of your printer's controls live on the same touchscreen.

HelixScreen is made by Preston Brown and runs on many printers' own screens, a Raspberry Pi, or a separate device on your network. BridgeBox support is in version 1.2 and newer. [Get HelixScreen on GitHub](https://github.com/prestonbrown/helixscreen).

## Development status

All features described here have been tested and proven functional. Development is ongoing, and while these features are working, some may not be fully integrated or available in the initial release. Additional functionality will be introduced as development continues.

## Developed in collaboration with AFC

BridgeBox was developed in conjunction with the AFC team to bring Bambu AMS support to Klipper-based printers. The AFC-Klipper-Add-On, including all of its BridgeBox code, is open source under the GNU GPLv3. The firmware on the BridgeBox itself is proprietary. A big thank you to the AFC team for their collaboration, support, and contributions throughout development.

A special thank you to a member of our community who has chosen to remain anonymous. They redesigned the BridgeBox board and its case and refined every detail of both, and the hardware is far better for their skill and generosity.

- [AFC-Klipper-Add-On on GitHub](https://github.com/AFCProject/AFC-Klipper-Add-On)
- [AFC documentation](https://www.afcproject.dev/)

BridgeBox units are produced and distributed exclusively by

<a href="https://pulsar-3d.com/products/bridgebox"><img src="assets/pulsar3d.webp" alt="Pulsar 3D" width="240"></a>

---

**BridgeBox** — use your Bambu AMS with Klipper. [Available now from Pulsar 3D](https://pulsar-3d.com/products/bridgebox).

BridgeBox is an independent product. It is not made by, affiliated with or endorsed by Bambu Lab. Bambu Lab's product names are used only to say which units it works with.
