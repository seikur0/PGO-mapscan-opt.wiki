# New User Guide (Windows)

### Step 1
First I'd recommend having at least 30 PTC accounts, depending on the area you want to cover. You can sign up lots of accounts easily using the same email address by doing +1, +2, etc before the @. For example, if you own the somebody@gmail.com address, then you'll receive mails for someone+1@gmail.com someone+2@gmail.com as well and it may be working with other email hosts too. <s>You should also accept the terms and conditions for each account by logging in to each one in the Pokemon Go app and catching your first Pokemon, which is a bit time consuming, but worth the effort.</s> Don't do that. You don't want them connecting your mobile, which you use with your main account, to your scanning activities. For the tos you can use the -tos parameter.) As a rough guide, I did 30 accounts in about an hour including signing up and accepting T&C for each.

### Step 2
Make sure you have admin privileges on the PC you're using.

### Step 3
Download [Python 2.7.12](https://www.python.org/downloads/release/python-2712/), if you don't know what you're doing, you're probably fine with the "Windows x86 MSI installer" one.

### Step 4
Install it, for example to C:\ drive, i.e. C:\Python27.

### Step 5
Download the PGO-mapscan-opt files from the [github page](https://github.com/seikur0/PGO-mapscan-opt) and extract the folder to desktop or somewhere easy to access.

### Step 6
Go into the PGO-mapscan-opt-master folder, hold Shift and right click on it, then select 'Open command window here' - This allows for cmd actions within your current folder without having to navigate in the cmd window.

### Step 6
Ideally the installer should have added the folders ";D:\Python27\;D:\Python27\Scripts" to your system path variable. Check if that's true by entering first "python -V" in the command window and hitting enter, then do the same for "pip -V", if it gives you an "unknown command" error, do step 7, otherwise skip it.

### Step 7
Go into system settings > system > advanced system settings > environment variables. Then find the Path variable in the system variables. Choose edit and append ";C:\Python27\" to the end, if the "python -V" command wasn't recognized and/or append ";C:\Python27\Scripts" if the "pip -V" command wasn't recognized. Obviously if your Python folder is located somewhere else, change the path in the quotations. Be careful, so you don't accidentally delete parts of the string. With that done, hit the okay button, then repeat step 6 to recheck.

### Step 8
In the cmd window, type "pip install -r requirements.txt". It will take some time to download the required python packages and should complete successfully. If not, see the github page for more options on this step. Note: I tried this on an old laptop from scratch and had to upgrade pip, which you can do in the same cmd window by typing "pip install --upgrade pip" I also had to get Visual C++ for Python 2.7: https://www.microsoft.com/en-au/download/details.aspx?id=44266 After doing these two, it worked fine. I'm not sure if upgrading pip helped, but C++ is a necessity.

### Step 10
Okay now we can start setting up the scanner. Go to the res folder and you'll see usersettings.json.example Remove the ".example" and edit the document in notepad (right-click -> open with -> Notepad)

### Step 11
The settings are pretty straightforward, there's a line for a comment which explains each setting. I'll go through each one here as well:
(1) Language: Straight forward
(2) Spawn file size: Just leave as 10
(3) Scan range: This is your scan radius from the center point, e.g. home or work. Basically it's 175m(525ft) x range. The default is 30, which is pretty huge tbh. You'll need about 60 PTC accounts to do this accurately (explained below). If you have 30 accounts, it's sensible to assume a radius of 15 or less will be fine. Note: If you don't want to make too many accounts but still want a large radius around your center point, it's easy to do but will just require more runs (again see below), so just use google maps to calculate how far out from your home point you want to go. 30 is good because it's ~10-15mins drive away.
(4) Scan Interval: Leave at 600
(5) Google API Key: If you haven't got one, you'll need one. Get one from here: https://developers.google.com/maps/documentation/javascript/get-api-key#key If you need any extra help getting a key, PM me. Once you have one, paste it within the quotations.
(5.1) Icons: Up to you, pick one of the options.
(6) Pokemon to exclude: Easy enough, you can change this later if you want. Note that the tool includes its own filter, but this one is a global one so you don't have to use the filter.
(7) Icon scale: Leave at 1.0 unless you want them bigger or smaller. Some icon styles are smaller or bigger by default.
(8) Interface scale: Leave at 0.7
(9) Notifications: The first bit lets you select pokemon to be notified of. The next couple of bits are about Pushbullet and Telegram. I've set up Pushbullet so I'll give a quick summary here:
a) Download pushbullet on mobile and setup. Download the app for windows as well. Can just use Google account to login.
b) Once logged in, you need to generate a pushbullet API key, which you can do by going to https://www.pushbullet.com/#settings/apps
c) Paste the API key into the quotation marks in the usersettings file.
d) Now you'll get a notification on your phone when a pokemon you've selected appears (and a google maps link to the location).
(10) Scan Number: Leave at 0
(11) Simultaneous login: Leave at true
(12) Webserver port: The webserver is what you'll be using to actually see the pokemon map. If you're at home, you can use localhost followed by the port, e.g. localhost:8000. The default is 8000, but I suggest changing to a different one (I use 1234). You'll have to forward the port in your router. It's not too difficult to do, there's a bunch of guides around. If you're having problems seeing the map, most likely issue is you haven't forwarded correctly, or a separate program (e.g. windows firewall) is blocking it. Webservers are good for seeing pokemon when you're outside your home network. You have many many options. I use no-ip.com. All you do is sign up, pick a domain, download DUC (http://www.noip.com/download?page=win), open DUC, sign in with your account, pick your domain (tick the box) and press okay. Now you're ready to go with a webserver.

(13) PTC accounts: Main thing here is enter the username and passwords for all your accounts. You can copy/paste down under the last one to add more accounts. Just make sure all but the last one end in "}," The other thing you need to add is latitude and longitude for your center point, which you can get from Google Maps by clicking on the location you wish to be your center point.

### Step 12
Now we can run the scanner. Before we do that, let's make a few script files so you can run the scanner and the webserver script from files. a) Create a new text document and in there type: start python main0.py b) The above simply runs the main0 python script, which is the scanner. c) Save as -> filename.bat (I called mine SpawnScan.bat for example). Make sure the dropdown box is set to "All files" not ".txt". (Having file extensions active in the folder settings is always pretty helpful too.) Save the file in the root folder (PGO-mapscan-opt-master) d) Create another new text document and type: start python pokesite.py - Follow steps b) and c) with that. I called mine SpawnSite.bat e) Create another new text document and type: start python spawnfix.py - Follow steps b) and c) with that as well. I called mine SpawnFix.bat.

### Step 13
Now double-click on SpawnScan and SpawnSite bats to start them running.

### Step 14
Open up your browser and type your IP address and port number, at home it's http://localhost:1234, from outside your network you can replace localhost with your real ip (google that). If you don't want to lookup that ip everytime you should look into a dynamic dns service like No-IP, that'll enable you to access it from for example http://johnsmith.zapto.org:1234. All you do is sign up, pick a domain, download [DUC](http://www.noip.com/download?page=win), open DUC, sign in with your account, pick your domain (tick the box) and press okay. Now you're ready to go with a webserver. Instead of DUC you can also set it up directly in your router for most router models, it's easier than having to install DUC and have it running.

### Step 15
You'll soon start seeing pokemon appear on the map. That means the first phase has begun.

### Step 16
Now I mentioned that a radius of 30 would need about 60 accounts. To explain, the scanner needs a maximum of one hour to create a .json file, called learning or spawn file. After this learning phase that'll be used by the scanner to scan only the spawn points with a massively increased efficiency. It should do each run within 10 minutes to ensure each pokemon is found (since pokemon can despawn after 15 mins). 11 or 12 mins might do, 15 is <s>cutting it fine</s> madness. Always watch the first run and check the time, which it tells you at the end. If 15mins have passed and you haven't finished the first run, you either need to add more accounts to usersettings or reduce the scan radius. Another option is to lower your scan radius such that you can finish a run in 10mins, create the .json file, and then change you lat/long to cover areas that you didn't get to. It's all about hexagons, so draw them out and figure out where the best center points are for the areas you want.

### Step 17
If you're getting around 10mins a run, then after an hour, you'll get a .json file with your lat/long as the filename (located in the res folder). This is your first spawn file. You can then change coordinates in the usersettings file and do a different location for another hour, and keep going until you have all the spawn files you want.

### Step 18
Copy all your .json files into the root folder and then double click on your SpawnFix.bat file and it'll merge all of them into a new file: mapdata_rename_this

### Step 19
Rename the new file as the lat and long that you currently have in the usersettings file (it'll be the same name as the most recent json file you generated from a scan) and then copy it back into the res folder, replacing the existing file if necessary.

### Step 20
Run the SpawnScan again and you'll see that all your previous locations are included in the scan. With the learning file it'll do spawn point scanning, also called intelligent scanning or simply iscan. In iscan mode you'll need much less accounts to keep it running than before, 20% as an estimate.