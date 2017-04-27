# The n00b's guide to bspwm (with XFCE)...

If you are interested in tiling WM's but you're also an id10t (like me) the following guide below will walk you through setting up the best (imho) tiling WM ( **bspwm** ) to run alongside XFCE. This setup is nice for n00b id10ts because it grants you all of the great features of a tiling WM without having to sacrifice the conveniences of a DE (in this case, XFCE).

I've written this guide from the perspective of a user running Arch Linux (because that's the distro that I run and it's the best Linux distro around ;] ). However, these instructions should be applicable to any system running XFCE, regardless of the distribution.

I **heavily** referenced this [guide](http://feeblenerd.blogspot.com/2015/11/pretty-i3-with-xfce.html), substituting bspwm with i3, of course. This guide is a great resource, I had to make a few variations (outlined below) but this is a nice template to work off of when trying out different WM's under XFCE.

**Table of Contents**
- [[OPTIONAL] Create new user: xfcebspwm](https://github.com/bgdawes/bspwm-xfce-dotfiles/wiki#optional-create-new-user-xfcebspwm)
- [Install bspwm, sxhkd, compton, and [OPTIONAL] rofi | Make directories | Copy Dots](https://github.com/bgdawes/bspwm-xfce-dotfiles/wiki#install-bspwm-sxhkd-compton-and-optional-rofi--make-directories--copy-dots)
- [Deactivate xfwm4](https://github.com/bgdawes/bspwm-xfce-dotfiles/wiki#deactivate-xfwm4)
- [Remove XFCE hotkeys](https://github.com/bgdawes/bspwm-xfce-dotfiles/wiki#remove-xfce-hotkeys)
- [Autostart required applications in XFCE](https://github.com/bgdawes/bspwm-xfce-dotfiles/wiki#autostart-required-applications-in-xfce)
- [Dotfile notes](https://github.com/bgdawes/bspwm-xfce-dotfiles/wiki#dotfile-notes)
- [Additional notes](https://github.com/bgdawes/bspwm-xfce-dotfiles/wiki#additional-notes)


## [OPTIONAL] Create new user: xfcebspwm


You may or may not want to do this step. If you've got a good setup already, I highly recommend doing this because any tweaks/changes/modifications you make won't f' up your existing setup; then, once you're happy with your configurations, apply the same settings to any user you like. Creating another user is a nice way to make your own sandbox.


- Create a new user

`useradd -m -G wheel -s /bin/bash xfcebspwm`

- Add a password 

`passwd xfcebspwm`



### Set XFCE to forget user settings

If you do decide to create a new user (and you're running Arch), this step may also be necessary. There is a 'quirk' with Arch / XFCE respective to user settings described [here](https://forum.xfce.org/viewtopic.php?id=11509); following the steps below solved the problem for me.

- Edit file: /etc/systemd/logind.conf
- Uncomment line #KillUserProcesses=no and change to ‘yes’


## Install bspwm, sxhkd, compton, and [OPTIONAL] rofi | Make directories | Copy Dots
bspwm relies on sxhkd to manipulate windows via assigned key bindings. sxhkd is a 'simple X hotkey daemon' or, in n00b terms, a program that assigns key bindings (i.e. hotkeys) to control windows in bspwm. sxhkd is coded incredibly well and could not be easier to configure once you understand how it works. compton is a 'standalone composite manager' or, in n00b terms, a program that makes your windows look cool. You need to install compton if you want fancy shadows, fading effects, transparency, etc. Lastly, rofi is a 'window switcher, run dialog, ssh-launcher and dmenu replacement'. Installing bspwm on top of XFCE really eliminates the need for a program to launch applications, however, I really like rofi to switch windows and use rofi primarily for this purpose.
- If you're running Arch Linux, run the command below, otherwise install these packages however you have to source them according to your distribution:

`pacman -S bspwm sxhkd compton rofi`

- Create the following directories

`mkdir ~/.config/bspwm/`

`mkdir ~/.config/sxhkd/`

`mkdir ~/.config/compton/`

`mkdir ~/.config/rofi/`

- Copy dotfiles to the directories you just created

## Deactivate xfwm4
- Open 'Session and Startup' in XFCE settings manager and go to the 'Session' tab
- Select xfwm4, click 'Immediately' and change it to the 'Never' option
- Click the button: 'Save Session'

## Remove XFCE hotkeys
- Open 'Keyboard', and click the 'Application Shortcuts' tab
- Remove **ALL** keyboard shortcuts - if you don't do this, sxhkd won't work

## Autostart required applications in XFCE
I'm pretty sure there is a more efficient / elegant way to initiate these applications by editing xprofile or some such but since I'm a n00b and lazy, leveraging XFCE to autostart these applications is the easiest / most convenient option.
- Open 'Session and Startup' in XFCE settings manager
- Navigate to 'Application Autostart'
### Add bspwm
- Name: bspwm
- Description: tiling-window-manager
- Command: bspwm
### Add sxhkd
- Name: sxhkd
- Description: x-hotkey-daemon
- Command: sxhkd
### Add compton
- Name: compton
- Description: composite-manager
- Command: compton --config /home/xfcebspwm/.config/compton/compton.conf -b

The --config flag directs compton to start using the config file located in the user's home directory. You need to spell out the full user directory path. XFCE will not accept '~' as a user's home directory. The -b flag sets compton to run in the background.

## Dotfile notes
### bspwm
- bspwmrc
Add notes

### sxhkd
- sxhkdrc
Add notes

### compton
- compton.conf
Add notes



### 

## Additional notes
Add notes to rename work sessions to follow roman numeral bspwm workspace naming convention 