# Captcha Solving - Current State

Right now, you can put a file named token_captcha.txt into the res folder. Then use the method found by @c00ni to get the captcha response:

1. Create a file named token_captcha.txt in your res folder.

2. Copy the javascript from [here](http://pastebin.com/rBn4iKVG). Create a new bookmark and enter the whole javascript string into the url field, save it.

3. Wait until you get a message with "Hit return to read captcha token from res/token_captcha.txt file." back from the main0.py command window, it's important to only continue after that. After that message, you wait another 10-20 seconds.

4. Go to https://pgorelease.nianticlabs.com/ (preferably with Firefox, because you can copy alerts with it. Safari on OSX will also let you copy alerts) Now you can click that bookmark(let) from step 2 and you'll get the captcha.

5. After solving the captcha, it'll give an alert with a pretty long string back, mark all of it by clicking it multiple times and then use Ctrl+C to copy all of it.

6. Paste it into the file from step 1 and save that.

7. Now hit return in the command window of the tool and it'll verify the captcha for that account. Repeat from step 3 for every account, that needs verification.

I know it's not pretty or anything, it's more of a proof of concept for now.