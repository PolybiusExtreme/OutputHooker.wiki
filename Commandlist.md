### COM Port:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | COM Port - Open | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=9600_parity=N_data=8_stop=1` |
 | COM Port - Close | Closes an active COM port | `cmc` | `cmc 1` |
 | COM Port - Write | Sends raw data strings to a COM port | `cmw` | `cmw 1 S6M3x0M4x1` |
 | COM Port - Set Settings | Updates the baud rate, parity, data, and stop bits | `css` | `css 1 baud=9600_parity=N_data=8_stop=1` |

***

### Blamcon Lightgun:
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

***

### Fusion Lightgun:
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

***

### GUN4IR Lightgun:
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

***

### OpenFIRE Lightgun:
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

***

### Retro Shooter MX24 Lightgun:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | RS MX24 - Open COM Port | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=115200_parity=N_data=8_stop=1` |
 | RS MX24 - Close COM Port | Closes an active COM port | `cmc` | `cmc 1` |
 | RS MX24 - Start Serial Mode | Activates serial communication for MX24 devices | `cmw` | `cmw 1 0E` |
 | RS MX24 - Exit Serial Mode | Disables serial communication mode | `cmw` | `cmw 1 0C` |
 | RS MX24 - Self Control Mode | Disables self-control mode | `cmw` | `cmw 1 0I` |
 | RS MX24 - In-Game Feedback | Sets in-game feedback (Recoil) | `cmw` | `cmw 1 0E` |

***

### Retro Shooter RS3 Reaper Lightgun:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | RS Reaper - Open COM Port | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=115200_parity=N_data=8_stop=1` |
 | RS Reaper - Close COM Port | Closes an active COM port | `cmc` | `cmc 1` |
 | RS Reaper - Start Serial Mode | Activates serial communication for Reaper devices | `cmw` | `cmw 1 ZS` |
 | RS Reaper - Exit Serial Mode | Disables serial communication mode | `cmw` | `cmw 1 ZX` |
 | RS Reaper - Input Mode | Sets input mode (Mouse/Keyboard or Joystick) | `cmw` | `cmw 1 ZM` |
 | RS Reaper - Offscreen Reload | Configures reload behavior when aiming off-screen | `cmw` | `cmw 1 ZA` |
 | RS Reaper - Aspect Ratio | Switches between Fullscreen and 4:3 modes | `cmw` | `cmw 1 ZW` |
 | RS Reaper - LED Auto Control | Enables LED automatic control | `cmw` | `cmw 1 ZR` |
 | RS Reaper - In-Game Feedback | Sets in-game feedback (Recoil/LEDs or Rumble) | `cmw` | `cmw 1 Z%s%` |

***

### Sinden Lightgun:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Sinden - Connect | Connects to the Sinden TCP Server | `tsc` | `tsc 1 127.0.0.1 13000` |
 | Sinden - Disconnect | Disconnect Sinden TCP connection | `tsd` | `tsd 1` |
 | Sinden - In-Game Feedback | Configures recoil feedback | `tss` | `tss 1 1A` |
 | Sinden - Set Recoil Mode | Sets recoil mode (Single, Repeat or Mixed) | `tss` | `tss 1 1D` |
 | Sinden - Set Automatic Preset | Sets automatic preset (Default, Fast or Strong) | `tss` | `tss 1 1G` |
 | Sinden - Set Settings | Sets lightgun settings | `tss` | `tss 1 1J1` |

***

### X-Gunner Lightgun:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | X-Gunner - Open COM Port | Opens a specific serial COM port with defined settings | `cmo` | `cmo 1 baud=9600_parity=N_data=8_stop=1` |
 | X-Gunner - Close COM Port | Closes an active COM port | `cmc` | `cmc 1` |
 | X-Gunner - Start Serial Mode | Activates serial communication for X-Gunner devices | `cmw` | `cmw 1 S6` |
 | X-Gunner - Exit Serial Mode | Disables serial communication mode | `cmw` | `cmw 1 E` |
 | X-Gunner - Input Mode | Sets input mode (Mouse/Keyboard or Joystick) | `cmw` | `cmw 1 G` |
 | X-Gunner - Aspect Ratio | Switches between Fullscreen and 4:3 modes | `cmw` | `cmw 1 V` |
 | X-Gunner - In-Game Feedback | Sets in-game feedback (Recoil or Rumble) | `cmw` | `cmw 1 F0` |

***

### Alien Positional Gun:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Alien Gun - Enable LEDs | Turns the LEDs on | `ghd` | `ghd 1 &H04B4 &H6870 8 &h04:&h00:&h00:&h00:&h00:&h00:&h00:&h00` |
 | Alien Gun - Recoil State | Configures the recoil state | `ghd` | `ghd 1 &H04B4 &H6870 2 &h02:&h01` |
 | Alien Gun - Digit Counter | Sets the digit counter (Ammo, Life,...) | `ghd` | `ghd 1 &H04B4 &H6870 3 &h03:&h01:&h02` |

***

### LEDWiz:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | LEDWiz - Set Pin State | Turns a specific Pin on or off | `lws` | `lws 1 1 %s%` |
 | LEDWiz - Set Power Level | Adjusts the power level of a pin | `lwp` | `lwp 1 1 48` |
 | LEDWiz - Set RGB LED Color | Sets the color of an RGB LED | `lwc` | `lwc 1 1 48 48 48` |
 | LEDWiz - Set Pulse Rate | Sets the pulse rate of a device | `lwr` | `lwr 1 7` |
 | LEDWiz - Kill All LEDs | Immediately turns off all LEDs on a device | `lwk` | `lwk 1` |

***

### Ultimarc:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Ultimarc - Set LED State | Turns a specific LED pin on or off | `uls` | `uls 1 1 %s%` |
 | Ultimarc - Set LED Intensity | Adjusts the brightness (0-255) of an LED pin | `uli` | `uli 1 1 255` |
 | Ultimarc - Set LED Fade Time | Adjusts the fade time (0-255) of all LEDs on a device | `ulf` | `ulf 1 255` |
 | Ultimarc - Set RGB LED Color | Sets the color of an RGB LED | `ulc` | `ulc 1 1 255 255 255` |
 | Ultimarc - Kill All LEDs | Immediately turns off all LEDs on a device | `ulk` | `ulk 1` |

***

### Gamecontroller:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Force Feedback | Enables/Disables gamecontroller rumble | `ffb` | `ffb 1 %s%` |
 | Force Feedback Advanced | Enables/Disables gamecontroller rumble with advanced settings | `ffa` | `ffa 1 %s% 65535 65535 10000` |

***

### Generic HID:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Generic HID - Send Data | Sends data to an generic USB HID device | `ghd` | `ghd 1 &H04B4 &H6870 2 &h02:&h01` |

***

### Network (TCP/UDP/HTTP):
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | TCP - Connect | Establishes a connection to a TCP host on a specific socket | `tsc` | `tsc 1 127.0.0.1 12345` |
 | TCP - Disconnect | Closes an active TCP connection on a specific socket | `tsd` | `tsd 1` |
 | TCP - Send Command | Sends a command to a TCP socket | `tss` | `tss 1 Hello_World` |
 | UDP - Send Command | Sends a UDP packet to a specific address and port | `udp` | `udp 1 127.0.0.1 12345 Hello_World` |
 | HTTP POST - Send Request | Sends a HTTP POST request to a specific address | `hpr` | `hpr http://192.168.0.150/json application/json {"on":true,"bri":255}` |

***

### External Application:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Launch Application | Runs an external program with optional parameters | `apl` | `apl "C:\app\app.exe" "parameter" 0` |
 | Close Application | Terminates a running process by its executable name | `apc` | `apc "app.exe"` |

***

### Audio:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Play WAV Audio File | Plays a wav file from the /sounds/ directory | `ply` | `ply test.wav` |

***

### Miscellaneous:
 | Command Name | Description | Command | Example |
 | :--- | :--- | :---: | :--- |
 | Null Command | An empty command that performs no action | `nll` | `nll` |