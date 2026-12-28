# Design

## Brake as a stem effect

`StemFx` already sends selected stems through one `Instance` (Echo, Reverb, Roll, Trans). Brake is the same slot at `stem_fx` 5, reusing `Kind::Brake`: a delay line played back at falling speed, no allocation on the audio thread.

Roll and Trans replace the sent stems and cut the moment nothing is sent. Brake also replaces them (`y - x` added to the dry mix), but letting go fades that replacement out over the FX fade so a stopped stem does not jump back to full level. While that fade runs, the last sent stems stay fed into the effect so the dry signal is there to fade towards.

`stem_fx_beats` is the stop length in beats (the control's 1/16 to 1 range). The existing Brake pad FX still maps 1–8 beats on its own parameter; stem Brake uses the beat count directly.

Starting a brake resets the DSP so speed is 1, then fades the replacement in, so an empty delay line does not drop the dry stems.

## Instrumental pads

Instrumental Echo is Echo on every non-vocal stem (drums/kick+hi-hat, bass, other) with those stems muted after the usual one-echo capture, vocals dry.

Instrumental Braker is Brake on the same stems, not muted: they slow in place while vocals play on.

Drums still carry the split hi-hats (`drums_split`), as mute and echo already do.

## Controls

Six toggles on `[ChannelN]`: `acapella`, `instrumental`, `vocal_echo`, `drum_echo`, `instrumental_echo`, `instrumental_brake`. The engine applies mute/FX on a value change and writes the derived state back so lights match the mutes. The four Pad FX are exclusive. Acapella / Instrumental in `stem_fx_mode` still echo out what they remove.

## STEMS grid

The on-screen STEMS page keeps the eight pads it has and adds a third row: Instrumental Echo, Instrumental Braker, and the Stems FX layer switch that was only on controllers. Acapella and Instrumental stay on the pad grid and on the deck bar; both drive the new controls.
