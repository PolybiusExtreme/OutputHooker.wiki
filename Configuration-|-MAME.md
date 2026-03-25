To allow MAME to communicate with **OutputHooker**, you must tell it to output data to Windows messages or to the network.  
You can do this in two ways:

### Option A: The Command Line Switch (One-time)
Every time you launch MAME, you must include the "-output windows" or "-output network" switch.

Examples:  
mame.exe romname -output windows  
mame.exe romname -output network

**Note:**  
This is useful for testing, but you will need to add this switch to your shortcut or launcher every time you want to use **OutputHooker**.

### Option B: The 'mame.ini' Solution (Permanent)
If you want MAME to always have Windows message or network output enabled without typing a command every time,  
I recommend modifying your configuration file:

1. Open your mame.ini file (located in your MAME root folder).

2. Look for the output setting.

3. Change it to windows or network.

**Note:**  
If you don't see a mame.ini file, you can create one by running mame.exe -createconfig in a command prompt within your MAME folder.

***
### Important: Windows Firewall & Network Access
The first time you launch MAME after enabling network outputs, a Windows Firewall message will pop up.  
To ensure everything works correctly, please keep the following in mind:

* Grant Access: Both MAME and **OutputHooker** need network permissions to communicate.  
Since they typically only communicate locally (on your own PC), you can safely limit their firewall rules to the local network.

* Check for existing rules: If you previously blocked either program, they won't be able to "talk" to each other.  
You will need to go into your Windows Firewall settings and unblock them.

* Troubleshooting: If the connection fails, a quick web search for "How to allow an app through Windows Firewall" will guide you through the steps to fix it.

**Note:** If you're using a third-party antivirus software (like Bitdefender or Norton), you might need to check their specific firewall settings as well, as they often override the standard Windows Defender alerts.