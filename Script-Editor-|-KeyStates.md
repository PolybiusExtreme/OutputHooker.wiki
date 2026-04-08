The KeyStates system in **OutputHooker** allows the application to monitor physical keyboard  
and mouse inputs globally and trigger specific commands when a key is pressed.  
This is particularly useful for mapping physical hardware buttons to software actions  
or external hardware outputs (like LEDs or Lightguns) independently of game-specific signals.

### Overview
KeyStates work by polling the state of specific keys at a defined interval.  
When a key press is detected, **OutputHooker** executes the commands associated with that key in the game's INI configuration file.

**Key Features**
- Custom Refresh Rates:  
  The polling frequency can be adjusted per-game via the RefreshTime setting.
- Toggle Prevention:  
  The system tracks the "last state" of a key to ensure a command is only triggered once per press, preventing unintended rapid-fire execution.

***
### Configuration in INI Files
KeyStates are defined within a specific section in your game's INI file.

**Section Header**  

All key mappings must be placed under the [KeyStates] header:  
```
[KeyStates] 
RefreshTime=33
SPACE=ply jump.wav
LCONTROL=uls 1 1 1
```
**RefreshTime**  

The RefreshTime value (in milliseconds) determines how often **OutputHooker** checks the keyboard status.
- Default: 33ms (approx. 30 times per second).
- Minimum: 10ms. If set lower than 10, the system defaults to 100ms as a safety measure.

***
### Supported Keys
**OutputHooker** supports a wide range of keys, including standard alphanumeric characters, navigation keys, and mouse buttons.

 | Category | Examples |
 | :--- | :--- |
 | Mouse | `LBUTTON, RBUTTON, MBUTTON, ...` |
 | Navigation | `UP, DOWN, LEFT, RIGHT, HOME, END, ...` |
 | Modifiers | `LSHIFT, RSHIFT, LCONTROL, RCONTROL, ...` |
 | Special | `SPACE, RETURN, ESCAPE, TAB, BACK, ...` |
 | Numpad | `NUMPAD0-9, NUMPADENTER, ADD, DIVIDE, ...` |
 | Alphanumeric | `A-Z, 0-9` |
 | Function Keys | `F1-F12` |

***
### Commands
When a KeyState is triggered, it can execute any command supported by **OutputHooker**, including:
- **COM Port** (cmw, cmo, cmc): Send data to serial devices.
- **Ultimarc** (uls, uli, ulk): Control LED states and intensity.
- **Application** (apl, apc): Launch or close external programs.
- **Audio** (ply): Play WAV audio files.

**Note:**  
When a command is triggered via a KeyState, the variable %s% is automatically passed a value of "1".