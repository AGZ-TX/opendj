# Proposal

Planned for: **v1.0**

## Why

openDJ already mutes stems, plays an acapella or instrumental, and echoes a vocal or the drums out. Serato DJ Pro's Stems Pad FX also echo the whole instrumental and vinyl-brake it while the vocals keep playing. Those two pads, and Brake as a stem effect, are the remaining gap.

## What Changes

- `[ChannelN],stem_fx` value 5 is Brake: a vinyl-stop of the sent stems, using the existing Brake DSP, timed by `stem_fx_beats`.
- STEMS pads gain Instrumental Echo and Instrumental Braker, alongside Vocal Echo and Drum Echo.
- Acapella and Instrumental become deck controls (`[ChannelN],acapella` and `[ChannelN],instrumental`) so the screen, the deck bar and mappings share them.
- Both 4-stem NI `.stem.mp4` files and 5-stem `split_drums` tracks (Kick + HiHat) take the drums as a whole.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `stems`: Brake stem effect, Instrumental Echo, Instrumental Braker, registry toggles for Acapella and Instrumental

## Out of Scope

- Changing FLX4 or other controller pad layouts.
- New stem sources or models.

## Impact

engine stem FX and deck controls, STEMS pad grid (and the tablet's copy), stems user guide, `supported-controls.txt`.
