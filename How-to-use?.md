## What is this?

First of all you need `root` or `superuser` privileges to use this program. It has currently 2 main features:

- HAL3/Camera2API toggling...
- Automated recovery operations via OpenRecoveryScript...

### How to use HAL3/Camera2API toggler?

The best choice is using the built-in widget for just this purpose... Add widget to homescreen, and it will look
kind a similar to the below image:

<img src="https://github.com/atahabaki/shamrock-toolbox/blob/main/images/widget.jpg?raw=true" width="175px"/>

### How to use Recovery Blah Blah Stuff?

As I mentioned above you need `root`, seriously. This program writes commands to a file, which then later read by the 
recovery of your phone. Usually that file located at `/cache/recovery/command`. The recovery operations with this method
is restricted to these actions:

- install
- wipe
- format
- backup
- restore
- mount
- remountrw
- set
- mkdir
- reboot
- sideload
- fixperms
- decrypt

You can find more detailed information [here](https://twrp.me/faq/openrecoveryscript.html). Cool let's take a step forward,
are you ready?

- i. Press the "➕" icon at the bottom center of the screen
- ii. Use the spinner to locate your command
- iii. Give some paramaters to it...
- iv. Apply Or Move to trash?
  - iv.i. To Apply press the tick located at bottom right corner
  - iv.ii. To Cancel all awaiting actions press the button next to tick icon

<img src="https://github.com/atahabaki/shamrock-toolbox/blob/main/images/dark-plain.jpg?raw=true" width="175px"/>  <img src="https://github.com/atahabaki/shamrock-toolbox/blob/main/images/dark-dialog.jpg?raw=true" width="175px"/>  <img src="https://github.com/atahabaki/shamrock-toolbox/blob/main/images/dark-keyboard.jpg?raw=true" width="175px"/>  <img src="https://github.com/atahabaki/shamrock-toolbox/blob/main/images/dark-plain.jpg?raw=true" width="175px"/>  <img src="https://github.com/atahabaki/shamrock-toolbox/blob/main/images/dark-plain.jpg?raw=true" width="175px"/>