First of all check that in your /home/*name*/.bashrc or /home/*name*/.zshrc you have this line added somewhere :   
alias dl='zsh /home/minecraft/downloader.sh'

* Go in the modpack's folder you want to update :  
```cd /home/minecraft/E6```

* Create a folder called "update" (remove the old one if needed)  
```mkdir update```

* Download the modpack's server files:  
```dl```   
This script will ask you for the server files URL : https://i.imgur.com/54eTs5W.png  
And then the name : https://i.imgur.com/pcclKNF.png  

* Unzip it  
```unzip filename.zip```

# Two situations from here : What you unzipped is either the server files (config, mods, kubejs folders) or a script to download everything.


## 1) You can't see folders like config, mods, scripts but instead you see something like startserver.sh and server-setup-config.yaml
* When you unzipped the server files, you most likely ended up having a folder called SIMPLE-SERVER-FILES-* with some new files in it. I like moving everything from that folder up a level so that the script downloads everything in update folder and not update/SIMPLE-SERVER-FILES-* :  
```
cd SIMPLE-SERVER-FILES-*  
mv * ../
```

* Now, to run that script we need to make it executable :  
```chmod +x startserver.sh```

* Then run it :  
```./startserver.sh```

* When it asks for eula confirmation, you can stop the script by pressing CTRL+c

* You now have folders like config, mods, kubejs etc. and can continue with the rest of this tutorial : 

## 2) You can see you have folders like config, mods, kubejs :
* Make all the changes you need to, copy the server mods from production mods folder into update/mods 
example:  
```
cd ../mods (or cd /home/minecraft/E6/mods)  
cp spark-forge.jar crashutilities-* worldedit-forge-* incontrol-* ../update/mods
```

* Copy the configs from production config folder to update/config  
example:  
```
cd ../config (or cd /home/minecraft/E6/config)
cp -r incontrol performant-common.toml ../update/config
```
* Edit the update/config/files.toml you need to modify :  
example:  
```
cd /home/minecraft/E6/update/config
nano fluxnetworks-common.toml  
(change `enableChunkLoading = true` to `enableChunkLoading = false` ; CTRL+X (to save and exit))
```

* Disable the mods that need disabling like ftb-backups :  
```
cd /home/minecraft/E6/update/mods
mv ftb-backups-2.1.1.6.jar ftb-backups-2.1.1.6.jar.disabled 
(adapt the version number if needed ofc)
```

* Now you should be about ready to apply the update. To do so you need to stop the server  
```spiffy stop --countdown=5m E6```
 
* **optional** : Rename the jar so that the server doesn't restart (for information the servers auto-restart every 15 minutes at *:00 *:15 *:30 *:45  
```
cd /home/minecraft/E6
mv E6.jar E6.jar.dis
```

* Delete any folder that is still there from a previous update that has .old at the end :  
```rm -r *.old```

* Rename the folders that will no longer be used :  
```mv config config.old && mv mods mods.old && mv defaultconfigs defaultconfigs.old && mv kubejs kubejs.old && mv patchouli_books patchouli_books.old```

* Move the folders from the update to the current Server folder : 
```
cd update
mv config defaultconfigs kubejs mods patchouli_books ../
```

* Almost done, there's one extra step, delete most of the config files in world/serverconfig :  
```
cd ../world/serverconfig

//First we move the files we want to keep :
mv ftbchunks-server.toml ftbessentials-server.toml ftbranks batchat-server.toml ../

//Then we delete everything else :
rm *

//Finally we move back the files we kept :
cd ../ && mv ftbranks ftbchunks-server.toml ftbessentials-server.toml batchat serverconfig
```

* **optional :** If you renamed the server's jar, rename it back :  
```mv E6.jar.dis E6.jar```

* Start the server :  
```spiffy start E6```

You're done :) I like to keep the older folders for a while just in case I forgot to do something, like copy an important folder in config for example but up to you.




