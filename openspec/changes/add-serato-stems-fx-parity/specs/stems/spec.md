## ADDED Requirements

### Requirement: Stem Brake
`[ChannelN],stem_fx` value 5 SHALL be Brake: the sent stems vinyl-stop over `[ChannelN],stem_fx_beats` beats, pitch falling with them, while stems not sent play on. Letting go SHALL fade the sent stems back to the dry playhead without a click. Switching Brake on SHALL NOT click.

#### Scenario: Instrumental brake
- **WHEN** drums, bass and other are sent into Brake and vocals are not
- **THEN** the instrumental stems slow to a stop and the vocals play on in time

#### Scenario: Split drums
- **WHEN** the same happens on a track whose drums are split into Kick and HiHat
- **THEN** Kick and HiHat both brake

### Requirement: Stems Pad FX
The STEMS page SHALL offer Vocal Echo, Drum Echo, Instrumental Echo and Instrumental Braker. Each SHALL toggle: on, that pad's stems go into the deck's stem effect (Echo, or Brake for Instrumental Braker) as specified; off, they return dry. Instrumental Echo and Instrumental Braker SHALL leave the vocals playing.

#### Scenario: Instrumental Echo
- **WHEN** Instrumental Echo is pressed
- **THEN** drums (including split hi-hats), bass and other echo out and the vocals play dry

#### Scenario: Vocal Echo
- **WHEN** Vocal Echo is pressed
- **THEN** the vocals echo out and the other stems play dry

### Requirement: Acapella and Instrumental controls
`[ChannelN],acapella` and `[ChannelN],instrumental` SHALL toggle the same isolation the STEMS pads and the deck-bar buttons already show: Acapella plays only vocals, Instrumental everything but; a second press brings every stem back. Each control SHALL light while that isolation is in effect.

#### Scenario: Acapella control
- **WHEN** `acapella` is switched on
- **THEN** vocals play and the other stems are muted
