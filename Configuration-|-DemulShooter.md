1. Launch DemulShooter_GUI.exe.

2. In the "Page selection:" drop-down menu at the top, select "Outputs".

3. Check the "Enable Outputs" box (at the top).

4. You can choose between "Window Messages output" and "Network Outputs".  
   (**OutputHooker** supports both methods, but not at the same time!)

5. Click "Save Config" at the bottom and confirm the pop-up message.

That’s it! You’re all set for **OutputHooker** to connect.

***
### Important: Windows Firewall & Network Access
The first time you launch DemulShooter after enabling network outputs, a Windows Firewall message will pop up.  
To ensure everything works correctly, please keep the following in mind:

* Grant Access: Both DemulShooter and **OutputHooker** need network permissions to communicate.  
Since they typically only communicate locally (on your own PC), you can safely limit their firewall rules to the local network.

* Check for existing rules: If you previously blocked either program, they won't be able to "talk" to each other.  
You will need to go into your Windows Firewall settings and unblock them.

* Troubleshooting: If the connection fails, a quick web search for "How to allow an app through Windows Firewall" will guide you through the steps to fix it.

**Note:**  
If you're using a third-party antivirus software (like Bitdefender or Norton), you might need to check their specific firewall settings as well, as they often override the standard Windows Defender alerts.