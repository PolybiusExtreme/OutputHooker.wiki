1. Launch the Flycast emulator and click on "Settings" (the gear icon).

2. Navigate to the "Network" tab.

3. Look for the option labeled "Broadcast Digital Outputs" and make sure that it is checked/enabled.

***
### Important: Windows Firewall & Network Access
The first time you launch Flycast after enabling network outputs, a Windows Firewall message will pop up.  
To ensure everything works correctly, please keep the following in mind:

* Grant Access: Both Flycast and **OutputHooker** need network permissions to communicate.  
Since they typically only communicate locally (on your own PC), you can safely limit their firewall rules to the local network.

* Check for existing rules: If you previously blocked either program, they won't be able to "talk" to each other.  
You will need to go into your Windows Firewall settings and unblock them.

* Troubleshooting: If the connection fails, a quick web search for "How to allow an app through Windows Firewall" will guide you through the steps to fix it.

**Note:** If you're using a third-party antivirus software (like Bitdefender or Norton), you might need to check their specific firewall settings as well, as they often override the standard Windows Defender alerts.

