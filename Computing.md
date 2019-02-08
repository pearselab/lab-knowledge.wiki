Tips and tricks for computing, common server tasks

## Linking directories

Use the `ln` commands to link different folders (or files) together. In order to make symbolic links (as opposed to hard links), use the `-s` parameter. The command is formatted as below:

  `ln -s source_directory target_directory`
 
with `source_directory` being the file path for the existing directory, and `target_directory` being the file path for directory to be created that will be linked to the existing directory. The `target_directory` cannot be an already existing folder.
 
On pris, the two disk drives are located at `/media/bear` and `/media/kaiser`. So, if you wanted to create a folder on a user's drive that (symbolically) links to the shared directory on the `kaiser` directory, the following command would be sent:

  `ln -s /media/kaiser/share /home/demo_user/kaiser-share`

You can use the `ls` command to make sure the new linked directory has been created.

## Notes on setting up the network card(s)
* USU IT don't like having the same computer running more than one network connection. 
* `lsusb` shows all the USB things plugged in, `ifconfig` shows the up (loaded) network connections, and `iwconfig` is your friend for the WiFi cards
* To enable a connection, run `sudo ifconfig NAME up`. `down` takes it down.
* To join BLUEZONE, once you've got the card up, try `sudo iconfig essif NAME BLUEZONE`
* If doing it manually, remember to restart the naming protocol (`sudo dhclient NAME`)
* `/etc/network/interfaces` is where all the configuration lives. Note that each card needs to be on a separate line, and _bad things_ seem to happen if you try to have two configurations running at once