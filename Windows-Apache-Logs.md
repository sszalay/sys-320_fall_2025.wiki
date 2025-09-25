## Steps and Deliverables:

1. 
On the Windows box open a browser and download XAMPP. The opwn the installer when its finished downloaded.

<img width="1144" height="891" alt="Screenshot 2025-09-24 at 1 32 21 PM" src="https://github.com/user-attachments/assets/ca14b7f3-9841-4fa4-9d2b-7968c1523ca4" />

<img width="681" height="222" alt="Screenshot 2025-09-24 at 1 34 09 PM" src="https://github.com/user-attachments/assets/3e4f3b05-edcf-412b-9bd2-a7f1ea340641" />

2.
The installation wizard will pop-up. You can just spam `next` through it. Then wait for the install. While waiting for XAMPP to install, go download and install notepad++ to avoid Windows shenanigans. 

<img width="663" height="510" alt="Screenshot 2025-09-24 at 1 41 11 PM" src="https://github.com/user-attachments/assets/c41ef035-b145-42f6-b1e8-1f88c226909d" />

3.
When XAMPP is done this window will pop-up. Check both boxes and click allow access.

<img width="626" height="458" alt="image" src="https://github.com/user-attachments/assets/a35292af-1b53-46c5-94bd-3ec12c9cbbe6" />

4.
Then once in XAMPP control panel click start on `Apache & MySQL`. Another pop-up will appear same thing as before allow both.

<img width="1037" height="751" alt="Screenshot 2025-09-24 at 1 45 02 PM" src="https://github.com/user-attachments/assets/1bacb5e0-533f-4a33-a2c7-bc7362549821" />

5.
Next open a browser and goto `http://localhost` here you should see a splash screen that tells you that XAMPP is working as intended.

<img width="1285" height="793" alt="Screenshot 2025-09-24 at 5 27 30 PM" src="https://github.com/user-attachments/assets/266efa88-d75f-4a97-bedd-ec1f79ae0d57" />

6. Go back to the XAMPP Control Center. Click on the `Explorer` button. This will open the xampp folder in file explorer. Find and open the `htdocs` folder. Here are all of the default files.

<img width="769" height="604" alt="Screenshot 2025-09-24 at 5 33 31 PM" src="https://github.com/user-attachments/assets/6f6662cc-a9d4-43ad-b9f9-a0983113f4cd" />

7.
Then delete all of the files in this folder, and create a new text document. Then name it `index.html`. On the top part of the file explorer window click the `View` tab. Then check the box that says `file extensions`. After delete the `.txt` exstension on your `index.html.txt` file. Next open it with Notepad++.

<img width="800" height="211" alt="Screenshot 2025-09-24 at 5 38 08 PM" src="https://github.com/user-attachments/assets/b3d6bfd8-1c53-43f2-b360-5576c74c223e" />

<img width="742" height="58" alt="Screenshot 2025-09-24 at 5 38 16 PM" src="https://github.com/user-attachments/assets/05ce5acf-b92b-4fd3-9d08-bc87472312e3" />

<img width="639" height="426" alt="Screenshot 2025-09-24 at 5 36 57 PM" src="https://github.com/user-attachments/assets/0e992c8d-43e8-4373-9383-7fc8d5c28899" />

8.
Inside of the empty `index.html` file you can this to setup a basic landing page:

```
<html>

<head>
    <title>Main Page</title>
</head>

<body>
This is the main page <br>
<li><a href="page1.html">Page - 1</a></li>
<li><a href="page2.html">Page - 2</a></li>
<li><a href="page3.html">Page - 3</a></li>
</body>

</html>
```
Here is also the template for the linked pages `(page1.html...)`

```
<html>

<head>
    <title>Page - 1</title>
</head>

<body>
This is Page - 1 <br>
<a href="index.html">Back to Main Page</a>
</body>

</html>
```
You can just duplicate and rename/refactor for pages 2 and 3.

<img width="776" height="183" alt="Screenshot 2025-09-24 at 5 50 51 PM" src="https://github.com/user-attachments/assets/a06970c7-5aa0-4dc9-b581-72395afa1136" />

After adding/editing all of these files go back to the XAMPP Control Panel. Stop both `Apache & MySQL`. Then Start them again, after you can search `http://localhost` or if you open a `cmd` or `PowerShell` window run `ipconfig` to get your IP. You can search that in the browser and get the same page. In the browser and you should see your updated website.

### Deliverable 1:

<img width="678" height="278" alt="Screenshot 2025-09-24 at 5 57 08 PM" src="https://github.com/user-attachments/assets/4c9566f0-9fc4-40ad-bbc3-98921c9ee7fa" />

Also check so each page link works both ways.

9.
Now we need to make a few not found logs by searching for pages on the website that don't exist for example:

<img width="723" height="308" alt="Screenshot 2025-09-24 at 6 37 06 PM" src="https://github.com/user-attachments/assets/7b6e8411-bae9-4ebb-8040-f5d5bdc7d390" />

10.
Next go on to your Xubuntu VM to do the same thing in the last step. Make a few not found logs.

<img width="562" height="289" alt="Screenshot 2025-09-24 at 6 42 57 PM" src="https://github.com/user-attachments/assets/fee2d6ae-e796-42c3-8fb6-fc13fc829643" />

11.
Back on the Windows VM search for powershell ISE and run as admin. Then run `cd C:\xampp\apache\logs` in the console.

<img width="1053" height="815" alt="Screenshot 2025-09-24 at 6 44 39 PM" src="https://github.com/user-attachments/assets/d5215150-a64f-49fe-ab31-46381aea6566" />

### Deliverables 2-8:

#### Deliverable 2:

After running this script it lists all of the content of the `access.log` file:

<img width="1282" height="731" alt="Screenshot 2025-09-24 at 7 15 20 PM" src="https://github.com/user-attachments/assets/c78c07b2-1431-4b79-b886-458de71a030c" />

```
Get-Content -Path C:\xampp\apache\logs\access.log
```

#### Deliverable 3:

Then you can limit it to running the first or last 5 logs with this:

<img width="1286" height="344" alt="Screenshot 2025-09-24 at 6 53 41 PM" src="https://github.com/user-attachments/assets/51abd5a3-7379-48d8-836d-9fb306472b56" />

<img width="1301" height="349" alt="Screenshot 2025-09-24 at 6 53 54 PM" src="https://github.com/user-attachments/assets/225229d0-1e2e-4e5f-ad5a-405a4d403db8" />

```
Get-Content -Path C:\xampp\apache\logs\access.log | Select-Object -First 5

# or

Get-Content -Path C:\xampp\apache\logs\access.log | Select-Object -Last 5
```
#### Deliverable 4:

For this next one you need to make sure that the strings `" 400 "` and `" 404 "` have spaces around them to display only the error messages you want:

<img width="1279" height="670" alt="Screenshot 2025-09-24 at 7 13 46 PM" src="https://github.com/user-attachments/assets/53306a96-1fb3-4ecf-86eb-ac46d7872590" />

```
Get-Content -Path C:\xampp\apache\logs\access.log |  Select-String -Pattern " 404 "," 400 "
```

#### Deliverable 5:

Next to display logs that are NOT 200, we can you the reverse logic of `-NotMatch`

<img width="1281" height="731" alt="Screenshot 2025-09-24 at 7 24 00 PM" src="https://github.com/user-attachments/assets/95e5472e-fb73-404a-9cf2-a1680f08416a" />

```
Get-Content -Path C:\xampp\apache\logs\access.log |  Select-String " 200 " -NotMatch
```

#### Deliverable 6:

For the next one to display `.log` files in whole directory I use the same tricks from the previous deliverables:

<img width="1068" height="452" alt="Screenshot 2025-09-24 at 8 16 57 PM" src="https://github.com/user-attachments/assets/55e9b437-0038-4331-8571-8a1cd4816b8a" />

```
$A = Get-Content -Path C:\xampp\apache\logs\*.log | Select-String -Pattern "error"

$A[-5..-1]
```

#### Deliverable 7:

<img width="849" height="567" alt="Screenshot 2025-09-24 at 8 55 54 PM" src="https://github.com/user-attachments/assets/913292a9-e55b-4cec-9dff-d24577999d51" />

```
$notfounds = Get-Content C:\xampp\apache\logs\access.log | Select-String ' 404 '

$regex = [regex] "(\d{1,3}\.){3}\d{1,3}"

$ips_unorganized = $regex.Matches($notfounds)

$ips = @()
for($i=0; $i  -lt $ips_unorganized.Count; $i++){
 $ips += [PSCustomObject]@{ "IP" = $ips_unorganized[$i].Value}
}
$ips | Where-Object { $_.IP -ilike "10.*"}
```

#### Deliverable 8:

Next I edit the last script with this addon at the end:

<img width="893" height="415" alt="Screenshot 2025-09-24 at 9 00 37 PM" src="https://github.com/user-attachments/assets/22302a99-5b73-41eb-a229-d14345475564" />

<img width="559" height="88" alt="Screenshot 2025-09-24 at 9 01 37 PM" src="https://github.com/user-attachments/assets/e7cb8221-ab5e-406b-9304-3c8281384d99" />

```
$notfounds = Get-Content C:\xampp\apache\logs\access.log | Select-String ' 404 '

$regex = [regex] "(\d{1,3}\.){3}\d{1,3}"

$ips_unorganized = $regex.Matches($notfounds)

$ips = @()
for($i=0; $i  -lt $ips_unorganized.Count; $i++){
 $ips += [PSCustomObject]@{ "IP" = $ips_unorganized[$i].Value}
}

$ipsoftens = $ips | Where-Object { $_.IP -ilike "10.*"}
$counts = $ipsoftens | Group-Object -Property IP
$counts | Select-Object Count, Name
```
```
$ipsoftens = $ips | Where-Object { $_.IP -ilike "10.*"}
$counts = $ipsoftens | Group-Object -Property IP
$counts | Select-Object Count, Name
```
#### Deliverable 9:

```
function Get-ApacheIPs {
    param(
        [string]$Page,
        [string]$HttpCode,
        [string]$Browser
    )
    # this reads the log file
    $logPath = "C:\xampp\apache\logs\access.log"
    $logs = Get-Content $logPath

    # regex for IP addresses
    $ipRegex = [regex]"\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}"

    # this filters the logs by the given page, HTTP code,and browser
    $filteredLogs = $logs | Where-Object {
        $_ -match $Page -and $_ -match $HttpCode -and $_ -match $Browser
    }

    # extract IP addresses
    $ips = foreach ($line in $filteredLogs) {
        $match = $ipRegex.Match($line)
        if ($match.Success) {
            [PSCustomObject]@{ IP = $match.Value }
        }
    }

    # count occurrences of each IP like in the last script
    $counts = $ips | Group-Object -Property IP
    return $counts | Select-Object Count, Name
}
```
