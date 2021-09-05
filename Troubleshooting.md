Sometimes Thunderbird updates contain changes that affect add-on compatibilities of Quicktext and other addons for some or all users. Here is a list of things to check when facing any problems.

## 1. Update

First of all check if you are using the latest Version of [Thunderbird](https://www.thunderbird.net) and [Quicktext](https://addons.thunderbird.net/addon/quicktext/versions/). As Quicktext is actively maintained this usually fixes compatibility problems. Note that Thunderbird beta versions are probably not yet supported by Quicktext.

### 1.1 Update Quicktext

Go to your add-on manager, click on the gear icon and search for updates.

Check if the version number from the Quicktext add-on matches the [latest version available](https://addons.thunderbird.net/addon/quicktext/versions/).

### 1.2 Update Thunderbird

Click the Thunderbird menu icon, select "Help" and "About thunderbird" and search for updates.

Check if the version number from Thunderbird matches the [latest version available](https://www.thunderbird.net).

## 2. Disable other add-ons

Sometimes the added functions of other add-ons interfere with Quicktext. Go to your add-on manager and try to disable all other add-ons. Restart Thunderbird and try if there is still a problem.

Note that uninstalling and reinstalling Quicktext or other add-ons, will probably delete your data.

## 3. Error console

Check if Thunderbirds error console has Quicktext related entries:

Press CTRL+SHIFT+J to open Thunderbirds error console. Report any error that might be related to Quicktext.

## 4. Fresh profile

Try if there is still a problem, if you create a fresh and empty profile where only Quicktext is installed.

To create an empty profile start Thunderbird with the ```-p``` command line switch. For example like this:

```"C:\Program Files\Mozilla Thunderbird\thunderbird.exe" -p```

Then create a new profile, install the Quicktext add-on and check if the problem still exists.

## 5. Create an issue

If you tried to solve the problem by following step 1.1, step 1.2 and step 2 without success, then you should create an issue.

Please include the following informations:

* Version number of Thunderbird - for example: 91.0.3
* Version number of Quicktext - for example: 4.1
* OS you are using - for example: Windows 10 - 20H2
* Include the sentence "The problem still exists, if I disable other add-ons", if thats true (see step 2).
* Include the sentence "The problem still exists, if I use a fresh profile", if thats true (see step 4).
* Include any Quicktext related entries from the error console (see step 3).

## 6. Isolate errors in existing profiles

Advanced technique that can be used when a fresh profile has no error (step 4), but an existing (bad) profile has. Proceed with care:

You could probably find the bad file by duplicating your bad profile and delete one file / folder at a time and restart Thunderbird. Thunderbird will usually create blank files instead on startup. If it works the deleted file might be the cause. Create another duplicate, only delete that file and restart Thunderbird, to make sure.

Google that file. If it is a text file use some program like WinMerge to see what differences are there. Remove different lines until a restarted Thunderbird works.
