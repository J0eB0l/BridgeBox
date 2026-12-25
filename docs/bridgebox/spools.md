# Spools, RFID and Spoolman

The AMS has its own RFID readers and reads Bambu tags itself. BridgeBox passes what it reads to AFC, so a tagged spool
fills in its lane with no extra hardware.

## Tagged spools

When a spool with a Bambu tag goes into a bay, the AMS reads the tag and AFC fills in the lane:

- material and color;
- print temperatures;
- spool weight;
- the tag's identity, used to find the same spool again later.

A spool without a tag loads and prints the same way. Set its material, color and weight on the lane yourself, or pick
its spool in Spoolman.

!!! note

    The AMS reads genuine Bambu tags. An NTAG215 or other third-party tag will not read in a Bambu bay.

## Spoolman

Add the Spoolman section to link tags to spools:

```ini
[AFC_BambuAMS_rfid]
```

It needs Spoolman set up in `moonraker.conf`. With it:

- **Each tag is linked to its spool.** With Spoolman 0.27 or newer, AFC uses Spoolman's own tag links, so the spool
  is found again in whichever bay it goes into. A tag on an archived spool moves to the spool it is read on now, and a
  tag linked to a filament finds that filament's only spool, or makes one when it has none. An older Spoolman keeps
  the tags in the spool's `card_uids` field, and tags an older AFC left there are linked natively the next time the
  spool is touched.
- **New spools from a tag.** For a tag Spoolman doesn't know yet, open the spool's **Add tag** dialog in Spoolman and
  put the spool in a bay: the scan fills it in. Or turn on `auto_spoolman_create` and AFC makes a new spool from the
  tag by itself:

    ```ini
    [AFC_BridgeBox Chain_1]
    auto_spoolman_create: True
    ```

- **Remaining weight.** What the AMS measures is written back to the spool. Set `sync_measured_to_spoolman: False` in
  the chain section to stop that.

## Multi-color spools

A tag doesn't say whether a multi-color spool's colors run along its length (a gradient) or side by side (coaxial), and
an AMS reports only the first color. AFC fills in every color and the direction for the lane and for a spool it creates
in Spoolman:

- **Bambu spools.** AFC carries Bambu's list of its multi-color filaments and finds the spool by the color code on its
  tag. It works with no Spoolman and no internet. From an AMS bay it uses the code the BridgeBox passes along
  (firmware AFC-3.06 and newer), or else the tag's material and first color.
- **Other brands.** AFC searches Spoolman's own copy of SpoolmanDB (Spoolman 0.26 or newer) for the brand's filaments of
  that material, and takes the direction of the one that holds every color on the tag. Spoolman keeps that copy on
  disk, so it still answers when the printer is offline. If Spoolman has none yet, AFC tries again 10 minutes later.
- **Anything else.** A spool neither one knows goes in as coaxial when its name says silk, otherwise as a gradient.

A direction already set on the Spoolman filament is kept. To set a lane's yourself, use
`SET_COLOR LANE=<lane> COLORS=<color>,<color> COLOR_MODE=<gradient|coaxial>`.

## Measuring what is left

On the boxed units and the AMS HT, the AMS can turn a spool with a genuine Bambu tag and work out how much filament is
left from one revolution, using its encoder and the tag's data. The result shows up in Spoolman and in your printer's
web interface.

=== "On insert"

    `measure_on_insert` is on by default. Each tagged spool is measured when it goes in. The unit pulls filament for 8
    to 25 seconds to do it. Turn it off per model in a model section:

    ```ini
    [AFC_BridgeBox ht]
    measure_on_insert: False
    ```

=== "On demand"

    Measure a lane at any time, whatever `measure_on_insert` is set to:

    ```
    AFC_BAMBU_CAPSCAN LANE=lane2
    ```

!!! note

    Untagged spools can't be measured. They keep the weight Spoolman or you set, and AFC counts it down as it prints.
    The AMS Lite does not measure either; see [AMS Lite](ams-lite.md). A [BMCU](bmcu.md) neither measures nor reads
    tags.

## Re-reading a tag

To read a tag again on a spool that is already seated, or every tag in a unit:

```
AFC_BAMBU_SCAN LANE=lane2
AFC_BAMBU_SCAN UNIT=Bambu_AMS_1
```

A scan the unit can't run yet waits for its turn.

[Next step: Drying](drying.md){ .md-button }
