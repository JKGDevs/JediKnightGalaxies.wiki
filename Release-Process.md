# Release Process

## A brief explanation of release types
There are 3 different types of releases.  Two of them are public releases.
* **alpha/develop releases** - these are internal developer builds which are not suitable for the public because they contain untested features and are more prone to crashing the game/containing serious errors.  These are usually built from the develop branch.
* **beta/test releases** - these can be found on the beta/test section of the [downloads page here](https://www.jkgalaxies.net/download.html#tableTestDownload).  These are usually the version most players and server owners will want to use, it offers the latest version of the game with the newest features and is an official public release.  A beta release will be moved to a stable release after sufficient public community testing.  These will come from the master branch of the Github repo.
* **stable/primary releases** - these are found on the main part of the [download page here](https://www.jkgalaxies.net/download.html) as well as on community mirrors such as ModDB or JKHub.  We also typically release more publicity for these releases.  A release should only be considered stable after it has been sufficiently beta tested (see beta/primary releases above).  These will come from the master branch of the Github repo and were usually once a beta/test release.  From time to time, the stable/primary release will be the same as the current beta/test while the next beta is still in alpha/develop and being worked on by the devs.



### A note about future plans.
In the future it should also be noted that when Phase 1 is finished a separate download will be made for the last version of phase 1 and no longer be updated/maintained (will probably call this a 'final' release).  Phases 2-4 will also follow a similar pattern, with the current phase being the current alpha, beta and stable releases.  Additionally, in the future we should use github actions to script the binary portion of the builds as much as possible.  What would be really neat is if it could build the game, start a client server and test loading up a map and spawning a player without crashing - and test on both linux (debian), and Windows (10).  At the very least, just building it and packing the binaries would be a good 1st step.  It would probably also be smart to make some kind of asset packing tool as well to help reduce mistakes, that's a bit more of an effort though and might not really be worth the payoff.  We really need some kind of universal repo for assets though, GLFS would be great if it were free (it's not).


## Overview of creating a new beta/test release
1. A pinned list of issues for the version is created.


TODO: finish