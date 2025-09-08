1.
Use these 2 commands to create a new local user through powershell (make sure to run powershell as admin)

`$Password = Read-Host -AsSecureString -Prompt "Enter password"`

`New-LocalUser -Name "YourFirstName" -Password $Password -FullName "YourFirstName" -Description "Local user account"`

2.
