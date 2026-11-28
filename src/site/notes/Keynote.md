---
{"dg-publish":true,"dg-path":"Chataigne/Keynote","permalink":"/chataigne/keynote/","title":"Keynote Community Module","tags":["chataigne"],"noteIcon":null,"created":"2026-11-27T16:36:59.942-05:00","updated":"2026-11-27T20:41:24.958-05:00","dg-note-properties":{"status":"draft","tags":["chataigne"],"title":"Keynote Community Module"}}
---

The [Chataigne](https://benjamin.kuperberg.fr/chataigne/en) Keynote Community Modules are created to control Keynote slides and  process tags embedded in slides. 

Python is used as a bridge between Chataigne and Keynote. If you don't have python installed, installing the [Apple Xcode Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools) or [Xcode](https://developer.apple.com/documentation/xcode) will install the needed files.  If Python is installed using a different method, then you'll need to update the script to point to your systems python path. 

```javascript
var fullCmd = "/usr/bin/python3`
```

## Keynote Modules

### Keynote Controls
The [Keynote module](https://github.com/UUoocl/Keynote-Chataigne-Module) is based on the [OS Module]() . 
Commands are sent from chataigne to Keynote, and websocket messages are returned 

### Keynote Response
The [Keynote Response module](https://github.com/UUoocl/Keynote-Response-Chataigne-Module) is based on the [WebSocket Server Module]() . The results of the Keynote Control module are returned via websocket messages.

## Examples

### Control Keynote with a Gamepad

![chataigneKeynoteGamepad.png](/img/user/media/chataigneKeynoteGamepad.png)

#### How to use?
Open Keynote and play a presentation. Open Chataigne. 
#### Modules
- Keynote Controls
- Gamepad
#### States
- Action Next Slide
	- When Gamepad Button 15 (right arrow) pressed, then trigger Keynote command 'Next Slide'
- Action Previous Slide
	- When Gamepad Button 14 (left arrow) pressed, then trigger Keynote command 'Previous Slide'


### Keynote tags to control OBS

#### How to use?
Open Keynote, add tags to a presentation and play the presentation. 
Open OBS and enable the OBS Websocket server
Open Chataigne. 

#### Modules
- Keynote Controls
- Keynote Response
- Gamepad
- OBS Advanced
#### States
- Action Next Slide
	- When Gamepad Button 15 (right arrow) pressed, then trigger Keynote command 'Next Slide'
- Action Previous Slide
	- When Gamepad Button 14 (left arrow) pressed, then trigger Keynote command 'Previous Slide'
- Map Keynote response 'Scene' to OBS Command 'SetCurrentProgramScene'

![chataigne_OBS_map.png](/img/user/media/chataigne_OBS_map.png)

#### Keynote tags

Keynote tags are shapes with a specific text pattern. 
Create a shape with text `key ||||| value` . The `key` and  `value` can be customized 

### Keynote tags to control Camo Studio

#### How to use?
Open Keynote, add tags to a presentation and play the presentation. 
Create a Shortcut to Change Camo Scenes
Open Camo Studio for MacOS
- create scenes with names matching the slide tags
Open Chataigne. 

#### Module
- Keynote Controls
- Keynote Response
- Gamepad
- Shortcuts
#### States
- Action Next Slide
	- When Gamepad Button 15 (right arrow) pressed, then trigger Keynote command 'Next Slide'
- Action Previous Slide
	- When Gamepad Button 14 (left arrow) pressed, then trigger Keynote command 'Previous Slide'
- Map Keynote response `Scene` to Shortcuts Command 'Run'
	- Set the "Shortcut Name" to the Camo scene change shortcut
	- Set the `Input Text` to the input value

![Chataigne_Camo_map.png](/img/user/media/Chataigne_Camo_map.png)
#### Keynote tags

Keynote tags are shapes with a specific text pattern. 
Create a shape with text `key ||||| value` . The `key` and  `value` can be customized 

#### Change Camo Studio Shortcut

Only 2 actions are needed for the shortcut.

1. Add the Camo `Find Scene`action, add a filter where Name is the `Shortcut Input text`
2. Add the Camo `Switch Scene` action

![Pasted image 20261127203810.png](/img/user/Pasted%20image%2020261127203810.png)