1.
Make a Github repo

2.
Log onto the Linux box

3.
Next run these commands to setup a new user, change the hostname, and change the root password:

`sudo useradd -m -s /bin/bash YourFirstName && sudo passwd YourFirstName`

`sudo usermod -aG sudo YourFirstName`

`sudo passwd root`

`sudo hostnamectl set-hostname YourLastNameVM`


4.
Next run these commands to setup a new ssh-key:

`sudo su`

`ssh-keygen -t ed25519 -C "scott.szalay@mymail.champlain.edu"`


5.
Then when prompted to add a passphrase. Add one and remember it. (It won't work if you don't have a passphrase)

6.
Then run this command to check that it's running:

`eval "$(ssh-agent -s)`

7.
Next run this command so you can copy your ssh key:

`cat /root/.ssh/id_ed25519.pub`

8.
Now open the web browser and log into your github. Click your profile in the top right and go to settings. Then goto 'SSH and GPG Keys'

<img width="303" height="302" alt="image-ad55353f-1e41-4dac-b70a-72dd6a36d182" src="https://github.com/user-attachments/assets/56ff46ba-a5ff-4db6-94b4-b141153ca121" />

9.
Click on new SSH key. Choose your title. Choose the ”Authentication key” option. Then paste in your SSH key from step 7.

10.
Then run this command to check SSH connection:

`ssh -T git@github.com`

11.
Next install git if isn't already installed on your machine.

12.
Clone your repo with this command:

`git clone <Your Repository's SSH Link>`

13.
Then cd into the repo and create a test file with these commands:

`cd sys-320_fall_2025`

`echo "Hello" > firstfile.txt`


14.
Running this command will prompt you with the next to commands to run:

`git commit -m "Upload test file"`


15.
After that you can run these final commands to push your test file to your github repo:

`git add .`

`git commit -m "Test File"`

`git push`

