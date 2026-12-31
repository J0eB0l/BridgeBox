# Configuration

Everything a BridgeBox needs is in one section, `[AFC_BridgeBox <chain>]`, in `AFC/AFC_BridgeBox_1.cfg` (the second
chain's in `AFC/AFC_BridgeBox_2.cfg`, and so on). At startup it
builds an `[AFC_BambuAMS]` unit, its `[AFC_lane]` and `[AFC_hub]` sections, a temperature and humidity sensor for each
recorded unit, and one `[AFC_buffer]` for the chain.

!!! warning

    Write none of the `[AFC_BambuAMS]`, `[AFC_lane]`, `[AFC_hub]` or `[AFC_buffer]` sections for Bambu units yourself,
    and keep your other units off the Bambu lane numbers and bay names. A clash can stop Klipper from starting.

## A basic configuration

```ini
[AFC_BridgeBox Chain_1]
serial_port: auto
extruder: extruder
pool_ams: 4
pool_ht: 8
auto_drop: True
```

That is enough for most setups. The rest of this page covers the options you may want to change.

## Extruder

```ini
extruder: extruder
```

The `[AFC_extruder]` this chain feeds. One chain feeds one extruder. Each AMS feeds a load until that extruder's
`pin_tool_start` sensor sees filament, so the extruder needs a toolhead sensor.

??? tip "No toolhead sensor"

    The chain's buffer also watches the AMS odometer, so it can stand in for a toolhead sensor. Set
    `pin_tool_start: buffer` in the `[AFC_extruder]` the chain feeds:

    ```ini
    [AFC_extruder extruder]
    pin_tool_start: buffer
    ```

!!! note "Snapmaker U1"

    On a U1, the chain turns off the U1's own automatic loading (`FEED_AUTO ... AUTO=0`) on every head its lanes feed,
    so the head doesn't try to load filament the AMS is already loading.

## Chain options

| Option | Default | Description |
|--------|---------|-------------|
| `serial_port` | required | `auto`, a USB port, or `tcp://<address>:8888`. See [USB and WiFi](connection.md). |
| `connection` | `usb` | `wifi` moves a USB BridgeBox to WiFi once it has joined a network, falling back to USB while the cable is in. |
| `wifi_ssid`, `wifi_password` | empty | With `connection: wifi`, the network Klipper gives the BridgeBox over USB, instead of setting it up from the hotspot. |
| `extruder` | `extruder` | The `[AFC_extruder]` this chain feeds. |
| `pool_ams` | `4` | Four-lane AMS bays to build, at most 4. Set it to the most AMS you will run: raising it later moves every HT lane up. |
| `pool_ht` | `8` | One-lane AMS HT bays to build. Keep it at 8 or below. |
| `ams_names` | `Bambu_AMS_1` ... `Bambu_AMS_4` | Names of the AMS bays, lowest lanes first, with no spaces or colons. Only four are used. |
| `ht_names` | `Bambu_AMS_HT_1` ... `Bambu_AMS_HT_8` | Names of the AMS HT bays, lowest lanes first, with no spaces or colons. |
| `unit_prefix` | `Bambu_AMS` | Prefix of the default bay names. On a second chain it is `Bambu_AMS_<chain>`. |
| `lane_base` | `0` | First Bambu lane number. `0` picks one past every other unit's lanes at the first start and saves it. |
| `roster` | empty | A `model:uid` list of known units. Leave it unset and the chain records each unit it sees. |
| `auto_drop` | `False` | Drop an unplugged unit's lanes and `T#` live once it has been offline for `release_grace`. Never during a print or while one of its lanes is loaded to the toolhead. The template sets it to `True`. |
| `release_grace` | `10` | Seconds offline before `auto_drop` drops a unit (minimum 2). |
| `enroll_grace` | `15` | Seconds a unit must stay online before its bay is saved for it. |
| `buffer_type` | `bambu` | `bambu` follows the AMS buffer's tension and also watches the AMS odometer, so the buffer can stand in for a toolhead sensor. `FPS_PSF` follows the tension only. |
| `led_bridge_ready` | half bright green | Color of the [BridgeBox's light](hardware.md#the-light-on-the-bridgebox) while units are connected and nothing is loaded: `R,G,B,W` from 0 to 1, or `rainbow`. |
| `led_bridge_tool_loaded` | half bright blue | The same for filament loaded to a toolhead. |
| `dry_max_temp` | `0` | Drying ceiling in °C for every heated unit. `0` uses each model's own (AMS 2 Pro 65, AMS HT 85). A higher value never raises it. |
| `state_file` | this file | Where the chain keeps [what it learns](#saved-state). With the section in `printer.cfg`, the default is `AFC/AFC_BridgeBox_1.cfg`. |

??? note "Settle these before the first start"

    `pool_ams`, the bay names and `lane_base` decide which lanes each unit gets. Changing them later can move lanes,
    and moved lanes lose their saved details. See [Bays, Lanes and Hot-Swap](bays.md).

## Unit options

Any `[AFC_BambuAMS]` option set in the chain section applies to every unit the chain builds. A few you may want:

```ini
[AFC_BridgeBox Chain_1]
# Create a Spoolman spool for a tag Spoolman does not know yet.
auto_spoolman_create: True
# On a jam mid-print, unload, reload the same spool and resume.
auto_error_recovery: True
auto_error_recovery_limit: 1
```

| Option | Default | Description |
|--------|---------|-------------|
| `auto_spoolman_create` | `False` | Create a Spoolman spool from a Bambu tag Spoolman does not know yet. Needs `[AFC_BambuAMS_rfid]`. |
| `auto_error_recovery` | `True` | On a jam mid-print, unload, reload the same spool and resume the print. `False` leaves the print paused. |
| `auto_error_recovery_limit` | `1` | How many resumes in a row it may make by itself before it leaves the print paused. `0` recovers the filament but never resumes. |
| `measure_on_insert` | `True` | Measure how much filament a tagged spool holds when it is inserted. See [Spools, RFID and Spoolman](spools.md). |
| `auto_scan` | `True` | Ask the unit to read a spool's tag as soon as it goes in. |
| `sync_measured_to_spoolman` | `True` | Write the remaining weight the AMS measures back to Spoolman. |
| `finish_tail_on_runout` | `False` | Print the filament left in the tube when a spool ends, before changing to the runout lane or pausing. See [When a spool runs out](spools.md#when-a-spool-runs-out). |
| `tail_size` | `0` | Length of that tail in mm, for an extruder without a toolhead sensor. `0` uses the path the unit measured. |
| `purge_tail` | `True` | Purge the rest of the tail when a tool change comes before it is used up. `False` pauses for you to pull it out. |
| `dist_hub` | `60` | On a [BMCU](bmcu.md#unloading) with AFC's firmware, how far past its own lane switch each lane waits, in mm. |

The three tail options can also go in `[AFC]`, where they apply to every unit on the printer.

On a [BMCU](bmcu.md), `measure_on_insert` and `auto_scan` start off, since it neither measures a spool nor reads
its tag. Setting either in a section turns it back on.

!!! warning

    Keep `unit_uid`, `ams_index` and the `mc_*` options out of the chain section. `unit_uid` stops Klipper, and the
    others address a single unit, not a whole chain.

## TPU feed assist

The `tpu_*` options for Bambu Lab's TPU Feed Assist Module go in the first chain's section and count for the whole
printer. They are all optional and are listed under [TPU Feed Assist](tpu-assist.md#options).

## Model and bay sections

A section named after a model applies to every unit of that model. A section named after a bay applies to that bay
alone. These win over the chain section.

```ini
# Every AMS HT
[AFC_BridgeBox ht]
measure_on_insert: False

# Every AMS 2 Pro
[AFC_BridgeBox ams2]
measure_on_insert: False

# Every AMS 1
[AFC_BridgeBox ams1]
measure_on_insert: False

# One bay
[AFC_BridgeBox Bambu_AMS_2]
measure_on_insert: False
```

!!! danger

    Never give a model or bay section a `serial_port`. A section with one is a second chain.

## Spoolman

```ini
[AFC_BambuAMS_rfid]
```

The AMS reads Bambu tags itself, so the units load, scan and name their filament without this section. Add it for the
Spoolman side: matching each spool by its tag and writing the remaining weight back to it. It needs Spoolman set up in
`moonraker.conf`. See [Spools, RFID and Spoolman](spools.md).

## A second BridgeBox

Add another section below the first, with its own `serial_port` and `extruder`:

```ini
[AFC_BridgeBox Chain_2]
serial_port: auto
extruder: extruder1
```

With `serial_port: auto`, it takes the BridgeBox no other chain uses. Its units are named `Bambu_AMS_Chain_2_1` and
so on by themselves. Leave `ams_names` and `ht_names` out of it, or give it names of its own. The installer's
additional unit menu writes this section for you.

## Saved state

The chain saves what it learns (the units it has seen, their names, lanes, `T#` and measured path lengths) at the end
of the file that holds its section, as lines starting with `#~#`. Klipper reads them as comments. A chain whose section
is in `printer.cfg` saves them in `AFC/AFC_BridgeBox_1.cfg` instead.

!!! warning

    Leave the `#~#` lines alone and keep your own lines above them. Everything below the managed-state marker line is
    rewritten by the chain.

[Next step: Bays, Lanes and Hot-Swap](bays.md){ .md-button }
