# Release Process

## A brief explanation of release types
There are 3 different types of releases.  Two of them are public releases.
* **alpha/develop releases** - these are internal developer builds which are not suitable for the public because they contain untested features and are more prone to crashing the game/containing serious errors.  These are usually built from the develop branch.
* **beta/test releases** - these can be found on the beta/test section of the [downloads page here](https://www.jkgalaxies.net/download.html#tableTestDownload).  These are usually the version most players and server owners will want to use, it offers the latest version of the game with the newest features and is an official public release.  A beta release will be moved to a stable release after sufficient public community testing.  These will come from the master branch of the Github repo.
* **stable/primary releases** - these are found on the main part of the [download page here](https://www.jkgalaxies.net/download.html) as well as on community mirrors such as ModDB or JKHub.  We also typically release more publicity for these releases.  A release should only be considered stable after it has been sufficiently beta tested (see beta/primary releases above).  These will come from the master branch of the Github repo and were usually once a beta/test release.  From time to time, the stable/primary release will be the same as the current beta/test while the next beta is still in alpha/develop and being worked on by the devs.



### A note about future plans.
In the future it should also be noted that when Phase 1 is finished a separate download will be made for the last version of phase 1 and no longer be updated/maintained (will probably call this a 'final' release).  Phases 2-4 will also follow a similar pattern, with the current phase being the current alpha, beta and stable releases.  Additionally, in the future we should use github actions to script the binary portion of the builds as much as possible.  What would be really neat is if it could build the game, start a client server and test loading up a map and spawning a player without crashing - and test on both linux (debian), and Windows (10).  At the very least, just building it and packing the binaries would be a good 1st step.  It would probably also be smart to make some kind of asset packing tool as well to help reduce mistakes, that's a bit more of an effort though and might not really be worth the payoff.  We really need some kind of universal repo for assets though, GLFS would be great if it were free (it's not).


## Overview of creating a new beta/test release
1. A pinned list of issues for the version is created - these items should all be completed before the next version will be ready.  As an example, consider [this issue](https://github.com/JKGDevs/JediKnightGalaxies/issues/318).  The pinned list will have a checklist summary of all changes to be completed/reviewed for the new release.  Complicated issues will have their own issue, but be linked to in the checklist.
2. Devs will work on completing the checklist, some issues may need to be postponed to later issues, and some new issues may be created or added to the todo list.
3. Once the checklist is completed, an alpha/develop build will be created, along with assets needed/created for the new version.  The developers will briefly test the game with this version and make adjustments/add new issues to the checklist as necessary.  Some of these issues might need to be delayed to a future patch (in which case step 1 should be repeated with a new version number).  Once the alpha/develop version seems stable and has been tested on both Windows and Linux (and maybe in the future on mac), we can move onto the final steps.
4. A new draft release [is created](https://github.com/JKGDevs/JediKnightGalaxies/releases/new) and patch notes written summarizing all the changes for players.  Use the checklist to help make the patch notes, as well as commit notes from git logs.  If significant new features are being added during the patch, consider making screenshots or video footage of these features to include.  Consider reviewing [v1.3.23's patch notes](https://github.com/JKGDevs/JediKnightGalaxies/releases/tag/Version1.3.23) as an example of how to format these notes.  A new tag for the version should be created and the title should be in the format of `Jedi Knight Galaxies <versionstring>`, the release should target master.  Save the draft and have other devs review to make sure nothing was missed/sanity check/check punctuation.
5. Merge develop branch with all the new changes into master.  
6. Compile and make final (not debug) builds for Windows (VS2019), Linux (ubuntu/debian) using this new master branch.  
7. A zip file containing the binaries will be created with the naming scheme `jkgalaxies_v1.3.23_win.zip` or `jkgalaxies_v1.3.23_linux.zip`.  The binary zip should contain the following data (note that the examples below are given for a windows build, linux is similar but slightly different):  
![image](https://github.com/JKGDevs/JediKnightGalaxies/assets/4450419/17c98adc-0aae-440f-9647-a1ce57744738)  
At the root, the jkgalaxies directory, and the readme JKGalaxies-Client-Readme.txt file.  The readme should be updated to reflect the current date/version etc and contains the following:
```txt
JEDI KNIGHT GALAXIES
Client v<version string>

Author: JKGalaxies Team
Date: <Longmonth xxth, YEAR>


= Prerequisites = 
You must first have the original Jedi Academy game installed to play this mod.


= Installation =
First extract or unzip the JKG-V1.3.22a_linux.zip archive, then drag and drop the jkgalaxies directory (the one this readme is inside) into Jedi Academy's GameData folder.  If you have a previous installation of JKG, just replace the jkgalaxies directory with the one in the zip. Your directory structure should look like this:

 Windows
=========================================================================
 Jedi Academy (or "Star Wars: Jedi Knight: Jedi Academy" if on a CD game)
 |-- GameData
 |  |---- jkgalaxies
 |  |  | --- JKG (sub directory)
 |  |  |
 |  |  |--- jkgalaxies.x86.exe 
 |  |  |--- JKGalaxies-Changelog.txt
 |  |  |--- jkgalaxiesded.x86.exe
 |  |  |--- OpenAL32.dll
 |  |  |--- rd-galaxies_x86.dll
 |  |  |--- RunJKGalaxies.bat
 |  |  |--- RunServer.bat
 |  |  |--- SDL2.dll
 etc...


Linux
=========================================================================
Jedi Academy (or Star Wars: Jedi Knight: Jedi Academy if on a CD game)
 |-- GameData
 |  |---- jkgalaxies
 |  |  | --- JKG (sub directory)
 |  |  |
 |  |  |--- JKGalaxies-Changelog.txt 
 |  |  |--- jkgalaxies.x86_64
 |  |  |--- jkgalaxiesded.x86_64
 |  |  |--- rd-galaxies_x86_64.so
 |  |  |--- runJKGalaxies.sh
 |  |  |--- runServer.sh
 etc...

On Windows:
In order to play the game, use the 'Run JKGalaxies.bat' file (inside jkgalaxies folder) by double clicking it.  If your game starts without a blue cursor you most likely installed it wrong (the game is not seeing the GameData directory for JKA), you can also edit the batch file if you'd prefer to install it elsewhere from the directions above (but you're on your own if you do!).

On Linux:
In order to play the game, use the 'runjkg.sh' script in the terminal.  (You may need to type 'bash ./runjkg.sh').
You will need to make sure you have the necessary dependencies (SDL, libpng, ...) to run the game.


Note that this package does not include any map-packs and only includes the CTF Bespin remake map. You will need to install those manually. You can find map packs on the download page as well: https://www.jkgalaxies.net/download.html

In order to uninstall, just delete the jkgalaxies directory.  If you also want to delete config data, screenshots, logs, etc. you will also need to delete the resources location (see below).



= Resources = 
Crash logs are located in My Documents\My Games\JKGalaxies. 
Screenshots are located in My Documents\My Games\JKGalaxies\JKG.
On Linux, crash logs can be found in ~/JKGalaxies.

The JKG Forums can be found here: http://jkhub.org/forum/117-jedi-knight-galaxies/
The JKG Discord can be found here: https://www.jkgalaxies.net/discord
The JKG Website can be found here: https://www.jkgalaxies.net
JKG is licensed under GPLv2 as free software, restrictions and details about the license can be found on the online code repository available on Github: https://github.com/JKGDevs/JediKnightGalaxies/ 
Wondering who makes JKG? Find a full list of credits and contributors here: https://www.jkgalaxies.net/contributors.html

The JKG install guide may helpful in learning how to install the game: https://www.youtube.com/watch?v=D-q9AJiFWPc
You can also join the discord ( https://www.jkgalaxies.net/discord ) and ask for help in the #helpdesk channel.


= License = 
Most of JKG's code is licensed under GPLv2 as free software, restrictions and details about the license can be found on the online repository available on Github. You may transfer the Software, but only if the recipient agrees to accept and be bound by the terms and conditions.  The full terms of the GPLv2 license can be found here: https://github.com/JKGDevs/JediKnightGalaxies/blob/master/LICENSE.txt  See the Github Readme for additional details.

Thanks for downloading, hope to see you in game!


--------------------
--------------------
JEDI KNIGHT GALAXIES AND ITS CONTENTS ARE NOT MADE, DISTRIBUTED, OR SUPPORTED BY ACTIVISION PUBLISHING, INC., RAVEN SOFTWARE, OR LUCASARTS ENTERTAINMENT COMPANY, LLC. ELEMENTS™ & © LUCASFILM LTD.™ & DISNEY, INC.™ AND/OR ITS LICENSORS. STAR WARS®, JEDI®, & JEDI KNIGHT® ARE REGISTERED TRADEMARKS OF LUCASFILM LTD™ AND WALT DISNEY, INC.™ STAR WARS®, JEDI®, & JEDI KNIGHT® ARE REGISTERED TRADEMARKS OF LUCASFILM LTD™ & DISNEY, INC.™ ALL LOGOS, IMAGES AND ANY OTHER TYPES OF MATERIALS ARE THE PROPERTY OF THEIR RESPECTFUL OWNERS.

This file was last modified on: <yyyy/mm/dd>
```  

The sub directory 'jkgalaxies' should contain the following:  
![image](https://github.com/JKGDevs/JediKnightGalaxies/assets/4450419/33ee4f5f-72a2-4140-846f-ccebdfcc3694)  
The following files here are binaries generated from the compiler when making the build: jkgalaxies.x86.exe, jkgalaxiesded.x86.exe, OpenAL32.dll, rd-galaxies_x86.dll, SDL2.dll
JKGalaxies-Changelog.txt should contain a copy of the patch notes created in step 4.  RunJKGalaxies.bat and RunServer.bat are simple batch scripts that should contain the following:

RunJKGalaxies.bat:  
```
::this is for a local LAN server
jkgalaxiesded.x86.exe +set fs_game "JKG" +set fs_cdpath "." +set fs_basepath ".." +map jkg_spaceport
```
  

RunServer.bat:
```
::this is for a dedicated server (don't forget to setup port forwarding)  
::jkgalaxiesded.x86.exe +set fs_game "JKG" +set fs_cdpath "." +set fs_basepath ".." +set dedicated 2 +set net_port 29070 +exec server.cfg
``` 



The sub directory 'JKG' should contain the following:  
![image](https://github.com/JKGDevs/JediKnightGalaxies/assets/4450419/ae6fc4bf-f079-4382-aeaa-34c3e89796c9) 
It also contains the remaining binaries:  cgamex86.dll, gamex86.dl, uix86.dll .  zz_JKG_Assets5.pk3 is created by zipping up the contents of the JKGalaxies directory in the repo ([see here](https://github.com/JKGDevs/JediKnightGalaxies/tree/master/JKGalaxies)).

The sub directory 'server' should contain the following:  
![image](https://github.com/JKGDevs/JediKnightGalaxies/assets/4450419/6a240649-3d68-4b31-b252-4e5a68f2f9df)   
The contents here, accountlist.json and ranks.json, come from the JKGServer directory on the repo ([see here](https://github.com/JKGDevs/JediKnightGalaxies/tree/master/JKGServer).  

8. All content from the new build from step 6 should be included in the binary zip along with other assets needed like the readme text files and zz_JKG_Assets5.pk3

9. Create the asset zip TODO expand this step.

10. Test the binary builds along with new assets with a clean install of Jedi Academy.

10.  Upload the tested binary for both windows, and linux to the draft release page and submit it for publication.

11. Upload the tested assets to asset mirror (Box/JKHub)

12.  Update the website download script with new hashes/urls to the new beta release and new beta assets.

13.  Test website to ensure downloads are pointing to right locations/working.

14.  Inform mirrors that are interested in hosting beta releases of the new release.

15.  Make announcements and post on JKHub and Discord.

16.  Schedule scrimmage match to test the new release with 481st.

17.  Collect feedback from scrimmage (and other sources)

18.  If any emergency patches are needed that can be patched on server side (for example for a bad exploit or crash), implement these asap and release a new beta version with a descending letter version.  eg: v1.3.23a, v1.3.23b.  If client patches are necessary as well start the next version with step 1 and update the version number to the next version letter.  eg: v1.3.23 -> v1.3.24

19.  If patch is deemed acceptable after testing, move to stable release.  Repeat step 1 for next patch.




TODO: finish