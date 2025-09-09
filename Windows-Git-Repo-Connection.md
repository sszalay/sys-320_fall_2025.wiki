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
Then make sure your `pwd` is the week1 folder in the cloned repo. Then run these commands:

`git add .`

`git commit -m "first fiel"`

`git push`

11.
After running `git push` you will be prompted with a sign in page. You need to go back to github. Goto `Settings > Dev Settings > Personal access tokens`. Then generate a new classic one with these settings:

<img width="825" height="868" alt="image" src="https://github.com/user-attachments/assets/d860783c-5d88-4e4d-8334-3fd86d799eff" />

12.
After paste the token in the sign in page, and the push should work.

<img width="825" height="868" alt="image" src="https://github.com/user-attachments/assets/8ed0ad73-b7a6-40dc-81b8-bd30d6d47a1a" />
