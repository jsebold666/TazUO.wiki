# Spell Indicators
ℹ️ Version 3.9.0 and up required.  
We've added a customizable spell indicator system with the following options, configured per spell:  
[Range](#Range-indicator) - [Size/area indicator](#Spell-size-indicator) - [Casting time indicator](#Casting-time-indicator)

ℹ️ As always I recommend https://jsoneditoronline.org for editing json files.  

ℹ️ A general version of all spells will be maintained [here](https://gist.github.com/bittiez/c70ddcb58fc59f74a0c4d2c5b4fc6478)

## Features
### Range indicator
![Animation](https://github.com/bittiez/TazUO/assets/3859393/181684e7-76ca-4ca7-bc3f-78d5139a11d5)  
Color and size can be configured via `CastRange` and `Hue` properties  

### Spell size indicator
![Animation1](https://github.com/bittiez/TazUO/assets/3859393/91d5dc7b-e1a4-44a8-9c6e-5fafbd1d22c3)  
Color and size can be configured via `CursorSize`, `CursorHue`, and `IsLinear` properties  

### Casting time indicator  
![Animation](https://github.com/bittiez/TazUO/assets/3859393/2b99717c-ee0d-4e22-ba96-5ed5c6189499)  
Casting time can be configured via `CastTime` property in seconds

## Setup
After logging in once a new file will be created and populated with all spells, _**unconfigured**_ in `Data/Profiles/SpellVisualRange.json`  
ℹ️ You can remove any spells not desired.  
ℹ️ Range, Size and Cast time can be set to 0 if you want to disable any single feature of a specific spell.  
ℹ️ All spells are triggered from `PowerWords`, if those are set up wrong the spell will not trigger correctly.  

Open this file using a good JSON editor like https://jsoneditoronline.org and go to town!

If you want a good starting point make sure to check out [this version](https://gist.github.com/bittiez/c70ddcb58fc59f74a0c4d2c5b4fc6478)

### Example spell configuration
```json
{
  "ID": 24,
  "Name": "Wall of Stone",
  "PowerWords": "In Sanct Ylem",
  "CursorSize": 2,
  "CastRange": 0,
  "Hue": 32,
  "CursorHue": 10,
  "MaxDuration": 10,
  "IsLinear": true,
  "CastTime": 1.5,
  "ShowCastRangeDuringCasting": false
}
```
This config will create a linear area where your cursor is, based on the direction of your cursor with a `CursorSize` of 2, meaning 1 (Cursor tile + 1 = 2) tile away from the cursor tile so this will show a line that is 3 tiles in length.  

It's `CastRange` is set to 0 so we won't see a range indicator, and it's `CastTime` is 1.5 so it will show a progress bar for 1.5 seconds or until a target appears after casting.