# HXR Jam for Ableton Live 11 - v1.0

Maschine Jam controller script for Ableton Live 11 hacked by Haxor.

Note: This is unofficial script and author has no connection to Native Instruments. Script is provided as is without support or warranty and users install and use it with their own responsibility.

# Installation

TODO Copy files + _NativeInstruments_ folders etc


# Instructions

## Mapping Layout

### Layout Overview

| SONG  | SCENE BUTTONS 1-8  |  VU LEDs |
| :------------: | :------------: | :------------: |
| Step<br/>Pad<br/>Clear<br/>Duplicate<br/>Navigation  | 8x8 CLIPSLOTs  |  Mst/Grp<br/>In1/Cue<br/>MAIN KNOB |
| NOTE REPEAT  | TRACK BUTTONS A-H  | BROWSE  |
|  Macro<br/>Level<br/>Aux<br/>Control<br/>Auto | TouchStrips  | Perform<br/>Notes<br/>Lock<br/>Tune<br/>Swing  |
| SHIFT  | Play, Rec, <, >, Tempo, Grid, Solo, Mute  | SELECT  |
|   |   |   |


### Maschine JAM Buttons

[`SONG`]

* GLOBAL: Toggle between 'ArrangementMode' and 'SessionMode'.

[`SCENE BUTTONS 1-8`]

* SessionMode: Trigger Scene
* ArrangementMode: Trigger Cue Point

[`STEP`]

* Enable 'StepMode' for selected track & scene. New clip will be created if slot is empty.
If track contains DrumRack then 'DrumStepMode' is activated instead.

[`PAD MODE`]

* Enable 'PadMode' for selected track & scene. New clip will be created if slot is empty.

[`CLEAR`]

* SessionMode: Press `CLEAR` + clip slot to delete clip from selected slot.
* SessionMode: Press `SHIFT` + `CLEAR` to clear automation for selected clip.

[`DUPLICATE`]

* SessionMode: Press `DUPLICATE` + `CLIPSLOT` to duplicate the clip contents (double length).

[`NAVIGATION LEFT/RIGHT/UP/DOWN`]

* SessionMode: move controller focus area `LEFT/RIGHT/UP/DOWN` by 8 steps
* SessionMode: With `SHIFT` pressed move controller focus area `LEFT/RIGHT/UP/DOWN` by 1 step
* StepMode: move visible edit area `LEFT/RIGHT/UP/DOWN`
* DrumStepMode: move visible edit area `LEFT/RIGHT`
* DrumStepMode: move selected drum rack pads `UP/DOWN`
* PadMode: Select used Note Scale with `LEFT/RIGHT`
* PadMode: Select root Note with `UP/DOWN` semitone up/down
* PadMode: Press `SHIFT` + `LEFT/RIGHT` to select used PadLayout
* PadMode: Press `SHIFT` + `UP/DOWN` to select root note octave up/down

[`NOTE REPEAT`]

* DrumStepMode: enable 'NoteRepeatMode'.
* PadMode: enable 'NoteRepeatMode'.

[`MST`]

* Control Live sets Master Volume with `MAIN KNOB`

[`GRP`]

* Control selected tracks Volume with `MAIN KNOB`

[`IN1`]

* Not Used

[`CUE`]

* Control Live sets Preview Volume with `MAIN KNOB`

[`Track select buttons A-H`]

* SessionMode: select Track within controller focus area.
If track is empty - new MIDI track will be created.
Pressing `SHIFT` + empty track will create new Audio track.

[`MACRO`]

* Not Used

[`LEVEL`]

* Select to control Track Volumes with `TouchStrips`
* Press `SHIFT` + `LEVEL` to control Track Pan setting with `TouchStrips`

[`AUX`]

* Select to control Track Send Level with `TouchStrips`
* Press `AUX` again to scroll through your available Return Tracks.

[`CONTROL`]

* Select to control the Device Parameters for selected track.
* Press `CONTROL` again to select focus for grouped device.
* Press `SHIFT` + `CONTROL` to select focus for parent group device.
* Press `CONTROL` + `Navigation LEFT/RIGHT` to move between devices.

[`AUTO`]

* Enable/Disable Automation Arm setting in Live

[`BROWSE`]

* Press `BROWSE` + `Track A-H` to stop playing clip on selected track.
* Press `SHIFT` + `BROWSE` to stop all tracks.

[`PERFORM`]

* Not Used

[`NOTES`]

* Capture MIDI feature. Press to capture previously played notes to new clip.

[`LOCK`]

* StepMode / DrumStepMode: Press `SELECT` + `LOCK` to control selected notes duration with `MAIN KNOB`

[`TUNE`]

* StepMode / DrumStepMode: Press `SELECT` + `LOCK` to control selected notes pitch with `MAIN KNOB`

[`SWING`]

* SessionMode: Press `SHIFT` + `SWING` to enter/exit LoadMode.
* StepTime / DrumStepMode: Press `SELECT` + `SWING` to control selected notes start position with `MAIN KNOB`

[`SELECT`]

* SessionMode: Press `SELECT` + [`Tack A-H`] to Fold/Unfold group of Tracks
* SessionMode: Press `SELECT` + [`clip slot`] to select clip without triggering it

[`PLAY`]

* Play/Pause
* Press `SHIFT` + `PLAY` to restart playback

[`REC`]

* Record
* Press `SHIFT` + `REC` to have count-in before playback

[` <| `]

* When controlling Device Parameters moves to previous page of parameters mapped to the `TouchStrips`
* Press `SHIFT` + `<|` to Enable/Disable metronome.

[` |> `]

* When controlling Device Parameters moves to next page of parameters mapped to the `TouchStrips`
* Press `SHIFT` + `|>` to Enable/Disable Loop.

[`TEMPO`]

* Control Live sets Tempo with the `MAIN KNOB`
* Press `SHIFT` + `TEMPO` to Tap the tempo.

[`GRID`]

* Control Clip Quantize value with `MAIN KNOB`
* Press `SHIFT` + `GRID` to select tracks to be Armed with `Track buttons A-H`.

[`SOLO`]

* Select tracks to be Soloed with `Track Buttons A-H`.
* Press `SHIFT` + `SOLO` to change the selected patterns length with `MAIN KNOB`

[`MUTE`]

* Select tracks to be Muted with `Track Buttons A-H`.

[`8x8 CLIPSLOT Button Matrix`]

SessionMode:
	
* Each `CLIPSLOT` represents a slot in selected focus area. If slot contains clip then pressing it will activate the clip. If slot is empty and track is armed then new slot is created for recording.

StepMode:
	
* Each row represents one note. If step has note then `CLIPSLOT` is on. Press `CLIPSLOT` to Enable/Disable note in that step&pitch.
* Control step length with `MAIN KNOB`.
* Change grid step length with `SHIFT` + `LEFT/RIGHT`

DrumStepMode:

* Top 4 rows act as step sequencer for selected drum pad. Press `CLIPSLOT` to Enable/Disable note in that specific step for selected Drum Pad.
* Bottom left 4x4 buttons works as velocity selector.
* Bottom right 4x4 buttons works as Drum Pad selectors.
* Press `SOLO` to enable Soloing for each individual Drum Pad.
* Press `MUTE` to enable Muting for each individual Drum Pad.
* Change grid step length with `STEP` + `LEFT/RIGHT`
* Move Drum Pad selection `UP/DOWN`

PadMode:

* Each button work as keyboard key.
* Press `LEFT/RIGHT` to select used Note Scale.
* Press `UP/DOWN` to change root note by one semitone.
* Press `SHIFT` + `LEFT/RIGHT` to select used PadLayout.
* Press `SHIFT` + `UP/DOWN` to change root note by one octave.


# Workflow for Note Editing

1. Select a Track & Clip
2. Press `STEP` to enter StepMode or DrumStepMode.
3. Press `SELECT` + `CLIPSLOT` to Select/Unselect notes. Selected notes changes step color to yellow.
4. Press `SELECT` + [`LEVEL / LOCK / TUNE / SWING`] to change note parameter you want to edit:
	* `SELECT` + `LEVEL` = Change Note Velocity
	* `SELECT` + `LOCK` = Change Note Duration
	* `SELECT` + `TUNE` = Change Note Pitch
	* `SELECT` + `SWING` = Change Note Start time
5. Rotate `MAIN KNOB` to change note parameters
	* Press `SHIFT` while rotating to make bigger change
6. Press `SHIFT` + `SELECT` to reset the note selection


# Workflow for Loading Instruments/Effects

Before you start you most likely want to configure the plugins you are using by editing the file called 'UserPluginsConf.py' to include your favourite plugins. Currently the script support following types of instruments/effects to be loaded:
1. Native Ableton Live Instruments, prefix 'INS'
2. Native Ableton Live MIDI Effects, prefix 'MFX'
3. Native Ableton Live Audio Effects, prefix 'SFX'
4. 3rd party VST plugins, prefix 'VST'
5. 3rd party AU plugins, prefix 'AuU'
6. 3rd party Max4Live devices (both Effects + Instruments), prefix 'M4L'

Actual workflow after configuration (+restart Live) is easy.
1. Select a Track
2. Press `SHIFT` + `SWING` to enter LoadMode
3. Press `SWING` to cycle through four pages
4. Select a instrument/effect to be loaded by pressing a `CLIPSLOT` button.
5. Exit LoadMode by pressing `SHIFT` + `SWING` again.

Tip: You can press `SHIFT` while loading to exit LoadMode right after plugin is loaded.
