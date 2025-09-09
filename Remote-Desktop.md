1.
On the Xubuntu machine. Open the web browser and go to `https://remotedesktop.google.com/headless`. You will need to sign into your gmail account. After you can click the begin button, and install the .deb file.

2.
After make sure to run a `sudo apt-get update` before continuing.

3.
Then run these 2 commands:

`cd Downloads`

`sudo dpkg -i chrome-remote-desktop_current_amd64.deb`

4.
Then go back to the browser and click next. Copy the command for debian linux and run it. It will prompt you to create a pin.

5.
Now on your host machine goto CRD and you should see the VM you just added. In order to access it you need to log out on the VM first.

6.
Next we do the same with the Windows machine.

7.
Install the windows .msi

8.
Then make sure you copy the Powershell command. For it to work you need to copy to a notepad before pasting into the Powershell terminal. Also make sure to run Powershell as administrator.
