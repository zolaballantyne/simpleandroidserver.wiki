# Overview
Profiles on Netloop VPN is a feature that allows the use of multiple sets of configuration without having to set them individually after every adjustment.

## Creating Profiles
Clicking on `New Profile` available from the profile drop-down list causes a new profile to be created. This action creates a new profile with a name based on the number of already existing profiles and sets all it's values to default.

For example: If you had 4 profiles already and then create a new profile, the new profile will be named `Profile 5` and then set as your current profile.

## Sharing Profiles
Profiles can be shared between two devices just like any other file. 

When you share a profile, it creates a file with the profile's name in `/sdcard/Netloop` on the sender's device. If there is an existing file with the same name as the current profile being sent, the old file will be overwritten. 

The profile file will contain all configurations present in the current active profile.

### How to send a profile:
* Open the Navigation Drawer
* Select `Send Config`
* Choose your preferred mode of transfer from the dialog that pops up
* Complete transfer like you would any other file.

## Loading Profiles:
Loading a profile `*.json` file creates a new profile with a name that matches it's current index in the profiles list and sets your current profile as the newly created/loaded profile.

For example: If you had 4 profiles already and then load a new profile, the new profile will be named `Profile 5` and then set as your current profile.

### How to load a profile:
* Open Navigation Drawer
* Select `Load Config`
* Choose your preferred File Manager from the Dialog that pops up
* Locate the file (probably in the bluetooth folder if you used bluetooth) and choose it

