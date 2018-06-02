# Getting stared with openSUSE Tumbleweed

***[Read this page before deciding to install openSUSE Tumbleweed](https://en.opensuse.org/Portal:Tumbleweed)***

## Install

[Download installation media](https://en.opensuse.org/openSUSE:Tumbleweed_installation)

The YaST GUI install should be pretty straight forward.  Please be aware that openSUSE uses [btrfs](https://en.opensuse.org/SDB:BTRFS) by default along with a separate home partition.  You may wish to change this to a single ext4 partition by clicking the `Guided Partitioning` option in the installer.

You will be presented with 3 options (that we care about anyways) to choose from for installation.  You can pick either the default KDE Plasma install, the default GNOME install, or you can do a custom install.

If you choose to do a custom install, you will want to click the `Details` button at the bottom to get a better look at what packages are being installed.  Be aware that when choosing patterns, other recommended patterns may be chosen automatically (you can usually uncheck the extras that were added) such as office software, graphics software, etc.  If you are an experienced user and would like a more minimal install, it would probably be best to avoid all of the Desktop Environment patterns and select the packages you wish to install manually.

After choosing the packages you wish to install, an install summary will be shown which allows you to change options before the install starts.  Review this page to make sure everything looks in order before proceeding.

## After Install

### Keeping Tumbleweed Updated

When running openSUSE Tumbleweed, ***always*** use the dist-upgrade method to install updates.  The command for this is `sudo zypper dup`.  ***DO NOT*** update Tumbleweed through the YaST GUI or by using `sudo zypper up`.  Tumbleweed uses the dist-upgrade method to move to the next rolling release, so doing the normal update methods will not move you to the next release and can cause problems with orphaned packages.

### Media Codecs

You may find that some media files fail to play after installing openSUSE.  This is most likely because openSUSE is not able to include codecs such as h.264 due to licensing issues.  Fortunately, installing these codecs is pretty easy to do.

To add the Packman repo that contains media codecs, open up YaST from your menu (or launch it using `xdg-su -c /sbin/yast2`).  Click on `Software Repositories` in YaST.  In `Software Repositories`, click `Add`, click `Community Repositories`, click `Next`, check `Packman`, and then click `OK`.

After adding the Packman repo, open up `Software Management` from YaST.  In `Software Management` click the `View` button and then click `Repositories`.  From the `Repositories` tab, click on Packman, then click on the link at the top that says `Switch system packages to the versions in this repository (Packman Repository)`.  

A prompt will show asking you to replace installed packages with packages from Packman.  This is fine to do.  The Packman repository is one of the few repositories which replacing packages in this manner should never cause issues.  Click `Accept` to finish installing the new packages from the Packman repo.

### Installing Packages From The openSUSE Build Service

The [openSUSE Build Service](https://build.opensuse.org) is a great resource for finding packages that are not available in the default repos.  I recommend using a wrapper script I have created, [zyp](https://software.opensuse.org/package/zyp), to install packages from the OBS.  If you prefer a GUI tool for doing this, I've also created [osc-easy-install](https://github.com/simoniz0r/osc-easy-install) which uses `zenity` to provide a GUI for installing packages from the OBS.

### Discord Packages

Unfortunately, due to more licensing issues, openSUSE cannot package Discord with the `libffmpeg.so` included in Discord's package upstream.  openSUSE replaces `libffmpeg.so` with a version that does not work for playing notification sounds and some other sounds in Discord.

To work around this, I have created a package for Discord and Discord Canary that installs the tar to `/opt` and installs all of Discord's dependencies.  If you are using `zyp` from above, just run `zyp in -O discord-installer` or `zyp in -O discord-canary-installer`.  If you are using `osc-easy-install`, just search for `discord-installer` or `discord-canary-installer`.  Otherwise, you can just use the `1 Click Install` links below:

https://software.opensuse.org/package/discord-installer

https://software.opensuse.org/package/discord-canary-installer

