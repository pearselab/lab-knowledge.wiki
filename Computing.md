Tips and tricks for performing some common tasks on pris

## Linking directories

Use the `ln` commands to link different folders (or files) together. In order to make symbolic links (as opposed to hard links), use the `-s` parameter. The command is formatted as below:

  `ln -s source_directory target_directory`
 
with `source_directory` being the file path for the existing directory, and `target_directory` being the file path for directory to be created that will be linked to the existing directory. The `target_directory` cannot be an already existing folder.
 
On pris, the two storage directories are located at `/media/bear` and `/media/kaiser`, each with their own `share` folder. So, if you wanted to create a folder on a user's drive that (symbolically) links to the shared directory on the `kaiser` directory, the following command would be sent:

  `ln -s /media/kaiser/share /home/demo_user/kaiser-share`

You can use the `ls` command to make sure the new linked directory has been created.