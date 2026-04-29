In **OutputHooker**, the syntax is highly dependent on placement.  
A common point of confusion is how and when to add specific commands.

The most important rule to remember is that the "Add" -> "Command" function in the menu only work if your cursor is positioned after a separator.

### The Cursor Rule
OutputHooker’s built-in "Add Command" tool is context-sensitive.  
To use it correctly, your cursor must be located after one of these three characters:

- **The Equals Sign (=):** For the very first command in a string.

- **The State Break (|):** When you are defining a new command for a different value.

- **The Command Break (,):** When you are adding an additional command to trigger at the same time.

***
### The "Add Command" Window
1. To add a command in the Editor window, move the cursor just select "Add" -> "Command" in the menu.

2. The "Add Command" window will pop up.

3. Choose the desired function from the drop-down menu.

4. Several options will appear for the function.

5. Change the options/values to your liking.

6. The text in the textbox (at the bottom) is the actual command.

7. Click on the "Add" button and the command will be inserted at the current cursor position.

***
### Available Commands:  

**COM Port:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | COM Port - Open | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=9600_parity=N_data=8_stop=1` |
 | COM Port - Close | Closes an active COM port | `cmc` | `cmc 1` |
 | COM Port - Write | Sends raw data strings to a COM port | `cmw` | `cmw 1 S6M3x0M4x1` |
 | COM Port - Set Settings | Updates the baud rate, parity, data, and stop bits | `css` | `css 1 baud=9600_parity=N_data=8_stop=1` |

**Blamcon Lightgun:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Blamcon - Open COM Port | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=9600_parity=N_data=8_stop=1` |
 | Blamcon - Close COM Port | Closes an active COM port | `cmc` | `cmc 1` |
 | Blamcon - Start Serial Mode | Activates serial communication for Blamcon devices | `cmw` | `cmw 1 SM.6.1` |
 | Blamcon - Exit Serial Mode | Disables serial communication mode | `cmw` | `cmw 1 ES` |
 | Blamcon - Input Mode | Sets input mode (Mouse/Keyboard or Joystick) | `cmw` | `cmw 1 CM.0.0` |
 | Blamcon - Offscreen Reload | Configures reload behavior when aiming off-screen | `cmw` | `cmw 1 CM.1.2` |
 | Blamcon - Pedal Mode | Defines the pedal function (Assignable key or mouse button) | `cmw` | `cmw 1 CM.2.0` |
 | Blamcon - Aspect Ratio | Switches between fullscreen and 4:3 modes | `cmw` | `cmw 1 CM.3.0` |
 | Blamcon - Recoil Mode | Defines the recoil function (Normal or Full Auto | `cmw` | `cmw 1 CM.8.1` |
 | Blamcon - Calibration Profile | Sets a configured calibration profile | `cmw` | `cmw 1 CM.12.0` |
 | Blamcon - In-Game Feedback | Sets in-game feedback (Recoil, Rumble or LED) | `cmw` | `cmw 1 FB.0.1` |

**Fusion Lightgun:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Fusion - Open COM Port | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=9600_parity=N_data=8_stop=1` |
 | Fusion - Close COM Port | Closes an active COM port | `cmc` | `cmc 1` |
 | Fusion - Start Serial Mode | Activates serial communication for Fusion devices | `cmw` | `cmw 1 S` |
 | Fusion - Exit Serial Mode | Disables serial communication mode | `cmw` | `cmw 1 E` |
 | Fusion - Fire Mode | Sets fire mode (Single, Burst or Auto) | `cmw` | `cmw 1 MFx0` |
 | Fusion - Joystick Mode | Sets joystick mode (Left Stick or Right Stick) | `cmw` | `cmw 1 XAL` |
 | Fusion - Player Mapping | Maps the player number to the lightgun (Player 1-4) | `cmw` | `cmw 1 XR1` |
 | Fusion - In-Game Feedback | Sets in-game feedback (Recoil, Rumble or LED) | `cmw` | `cmw 1 F0x1` |

**GUN4IR Lightgun:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | GUN4IR - Open COM Port | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=9600_parity=N_data=8_stop=1` |
 | GUN4IR - Close COM Port | Closes an active COM port | `cmc` | `cmc 1` |
 | GUN4IR - Start Serial Mode | Activates serial communication for GUN4IR devices | `cmw` | `cmw 1 S6` |
 | GUN4IR - Exit Serial Mode | Disables serial communication mode | `cmw` | `cmw 1 E` |
 | GUN4IR - Input Mode | Sets input mode (Mouse/Keyboard, Joystick, or Hybrid) | `cmw` | `cmw 1 M0x0` |
 | GUN4IR - Offscreen Reload | Configures reload behavior when aiming off-screen | `cmw` | `cmw 1 M1x0` |
 | GUN4IR - Pedal Mode | Defines the pedal function (Separate button or Reload) | `cmw` | `cmw 1 M2x0` |
 | GUN4IR - Aspect Ratio | Switches between Fullscreen and 4:3 modes | `cmw` | `cmw 1 M3x0` |
 | GUN4IR - Temperature Sensor | Enables or disables the internal temperature sensor | `cmw` | `cmw 1 M4x0` |
 | GUN4IR - Auto Reload | Toggles the automatic reload feature | `cmw` | `cmw 1 M5x0` |
 | GUN4IR - Rumble Only | Disables recoil to use rumble feedback only | `cmw` | `cmw 1 M6x0` |
 | GUN4IR - Full Auto | Configures automatic firing modes | `cmw` | `cmw 1 M8x0` |
 | GUN4IR - In-Game Feedback | Sets in-game feedback (Recoil, Rumble or LED) | `cmw` | `cmw 1 F0x1` |

**OpenFIRE Lightgun:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | OpenFIRE - Open COM Port | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=9600_parity=N_data=8_stop=1` |
 | OpenFIRE - Close COM Port | Closes an active COM port | `cmc` | `cmc 1` |
 | OpenFIRE - Start Serial Mode | Activates serial communication for OpenFIRE devices | `cmw` | `cmw 1 S6` |
 | OpenFIRE - Exit Serial Mode | Disables serial communication mode | `cmw` | `cmw 1 E` |
 | OpenFIRE - Input Mode | Sets input mode (Mouse/Keyboard, Joystick, or Hybrid) | `cmw` | `cmw 1 M0x0` |
 | OpenFIRE - Offscreen Reload | Configures reload behavior when aiming off-screen | `cmw` | `cmw 1 M1x0` |
 | OpenFIRE - Pedal Mode | Defines the pedal function (Separate button or mouse button) | `cmw` | `cmw 1 M2x0` |
 | OpenFIRE - Aspect Ratio | Switches between Fullscreen and 4:3 modes | `cmw` | `cmw 1 M3x0` |
 | OpenFIRE - Rumble Only | Disables recoil to use rumble feedback only | `cmw` | `cmw 1 M6x0` |
 | OpenFIRE - Full Auto | Configures automatic firing modes | `cmw` | `cmw 1 M8x0` |
 | OpenFIRE - Display Mode | Defines the display function (Life Only, Ammo Only,...) | `cmw` | `cmw 1 MDx1` |
 | OpenFIRE - Pulse Override | Configures pulse length | `cmw` | `cmw 1 R0x1x100` |
 | OpenFIRE - In-Game Feedback | Sets in-game feedback (Recoil, Rumble or LED) | `cmw` | `cmw 1 F0x1` |

**LEDWiz:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | LEDWiz - Set Pin State | Turns a specific Pin on or off | `lws` | `lws 1 1 %s%` |
 | LEDWiz - Set Power Level | Adjusts the power level of a pin | `lwp` | `lwp 1 1 48` |
 | LEDWiz - Set RGB LED Color | Sets the color of an RGB LED | `lwc` | `lwc 1 1 48 48 48` |
 | LEDWiz - Set Pulse Rate | Sets the pulse rate of a device | `lwr` | `lwr 1 7` |
 | LEDWiz - Kill All LEDs | Immediately turns off all LEDs on a device | `lwk` | `lwk 1` |

**Ultimarc:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Ultimarc - Set LED State | Turns a specific LED pin on or off | `uls` | `uls 1 1 %s%` |
 | Ultimarc - Set LED Intensity | Adjusts the brightness (0-255) of an LED pin | `uli` | `uli 1 1 255` |
 | Ultimarc - Set LED Fade Time | Adjusts the fade time (0-255) of all LEDs on a device | `ulf` | `ulf 1 255` |
 | Ultimarc - Set RGB LED Color | Sets the color of an RGB LED | `ulc` | `ulc 1 1 255 255 255` |
 | Ultimarc - Kill All LEDs | Immediately turns off all LEDs on a device | `ulk` | `ulk 1` |

**Network (TCP/UDP):**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | TCP - Connect | Establishes a connection to a TCP host on a specific socket | `tsc` | `tsc 1 127.0.0.1 12345` |
 | TCP - Disconnect | Closes an active TCP connection on a specific socket | `tsd` | `tsd 1` |
 | TCP - Send Command | Sends a command to a TCP socket | `tss` | `tss 1 Hello_World` |
 | UDP - Send Command | Sends a UDP packet to a specific address and port | `udp` | `udp 1 127.0.0.1 12345 Hello_World` |

**External Application:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Launch Application | Runs an external program with optional parameters | `apl` | `apl "C:\app\app.exe" "parameter" 0` |
 | Close Application | Terminates a running process by its executable name | `apc` | `apc "app.exe"` |

**Audio:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Play WAV Audio File | Plays a wav file from the /sounds/ directory | `ply` | `ply test.wav` |

**Miscellaneous:**
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Null Command | An empty command that performs no action | `nll` | `nll` |

***
### The Command State (Dynamic Value): %s%
In **OutputHooker**, a function triggers every time the output value changes (e.g., from 0 to 1, or 1 back to 0).  
This is why the %s% flag is essential.

- **The problem with static values:**  
If you define a command like uls 1 16 1, the LED will turn on the moment the game sends a "1".  
However, when the game sends a "0" to turn the light off, the LED stays stuck "on".

- **The Solution:**  
Use the %s% flag as a placeholder for the Current Output.

  - When the game sends 0, **OutputHooker** interprets the command as uls 1 16 0 (Off).  
  - When the game sends 1, **OutputHooker** interprets the command as uls 1 16 1 (On).

**Note:**  
You can simply insert this via the menu by selecting "Add" -> "Command State", or by typing %s% manually.

***
### The COM Port Placeholder (Dynamic COM Port Assignment): %cp#%
If you are using Serial COM Port commands, you can use custom placeholders to make your configuration more flexible and easier to maintain.  

- **The Logic:**  
Instead of hardcoding a port number (like "cmw 3 F0x1"), you can use a descriptive placeholder defined in the OutputHooker.ini file.  

- **The Benefit:**  
If your hardware setup changes (e.g., your Lightgun moves from COM3 to COM5), you only need to change the port assignment once in the OutputHooker.ini file instead of updating every single game INI file.  

- **Implementation:**  

  - Placeholders are stored in the OutputHooker.ini file under the COM_Ports group.  
  - During command execution, **OutputHooker** automatically scans your command string and replaces any recognized placeholder keys with their assigned COM port numbers.  
  - **Example:** If you define a placeholder %cp1% = 3, a command written as `cmw %cp1% F0x1` will be processed as `cmw 3 F0x1`.

***
### The Command Break: ,
If you need a single game event to trigger multiple hardware actions simultaneously, use the Command Break (,).

**Example:** led1=uls 1 16 %s%, uls 1 18 %s%

This tells **OutputHooker** to update the LEDs on both Pin 16 and Pin 18 at the exact same time whenever led1 changes.  
You can chain as many functions as you need using commas.

***
### The State Break: |
While %s% works for simple On/Off (0 or 1) toggles, it won't work if you need specific values, like setting the LED intensity to a value of 48.  
For this, you use a State Break (|). This allows you to define a unique command for every possible value.

**The Logic:** [Command 0 Value] | [Command 1 Value] | [Command 2 Value] ...

- **Example:** led1=uli 1 16 128 | uli 1 16 255
  - The command to the left of the bar fires when the output is 0 (Intensity 128).
  - The command to the right of the bar fires when the output is 1 (Intensity 255).