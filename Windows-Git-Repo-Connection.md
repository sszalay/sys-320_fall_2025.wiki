1.
Use these 2 commands to create a new local user through powershell (make sure to run powershell as admin):

`$Password = Read-Host -AsSecureString -Prompt "Enter password"`

`New-LocalUser -Name "YourFirstName" -Password $Password -FullName "YourFirstName" -Description "Local user account"`

2.
Next use this command to add this newly created user to the administartors group:

`Add-LocalGroupMember -Group "Administrators" -Member "YourFirstName"`

3.
Then use these commands to change the hostname and reboot for the change to take affect:

`Rename-Computer -NewName "ComputerName" -Force`

`Restart-Computer -Force`

4.
After this install Git and run it type `pwd` to see your working directory.

5.
Then goto your github repo and copy the https from the code drop down.

6.
The run this command to clone the repo:

`git clone "github link"`

7.
After `cd` into your cloned repo and run these commands to create a folder and file:

`mkdir week1`

`cd week1`

`touch firstfile.ps1`

8.
After open the file and type in `PowerShell First File` as a test message.

9.
Next when you run `git commit -m "test"` it will prompt you with 2 commands to run which are:

`git config --global user.email "github email"`

`git config --global user.email "github username"`

10.
