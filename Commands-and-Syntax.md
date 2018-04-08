Prodosía can recognize commands issued to it through imgur comments and discord messages. In both cases there needs to be a corresponding [[Tracker]] or the command is ignored. 

## Prefix
(see also: [Setting up the prefix](https://github.com/RoseLaLuna/Prodosia/wiki/Getting-Started#setting-up-the-command-prefix))

Each command starts with a prefix. This prefix can be set up by the user itself. Everything before the prefix is completely ignored.  
The default prefix for imgur is `@Tagaroo `  
The default prefix for discord will be the username of the bot. 

The prefix must be separate from a sentence:  
* YES: `prepended_comment @Tagaroo arguments`  
  (`prepended_comment` is ignored)  
* YES: `@Tagaroo arguments`  
* NO:  `prepended_comment@Tagaroo arguments`  



## Command

After the prefix the actual command that must be executed should be issued. 
By default the following commands are available:
* [[getlist|Getlist Command]]
* [[getuser|Getuser Command]]
* [[sub|Subscription Command]]
* [[suball|(Un)suball Command]]  
* [[tag|Tag Command]]  
* [[unsub|Unsubscription Command]]  
* [[unsuball|(Un)suball Command]]   

The command needs to be separate from its arguments. In some cases it needs to be separate from the command prefix as well.  
For example:  
* For `@Tagaroo ` (with a space at the end) the command needs to be separate  
  YES: `prepended_comment @Tagaroo command arguments`  
  NO:  `prepended_comment @Tagaroocommand arguments`  
* For `!` (without a space at the end) the command does not need to be separate  
  YES: `prepended_comment ! command arguments`  
  YES: `prepended_comment !command arguments`  

## Arguments

Anything after the command will be arguments for said command. If you are unsure how to use a command, please look at its wiki page or use the command:  
`[prefix] help [command]`  
Where `[prefix]` is the user-set prefix and `[command]` is the command that you wish to know how to use.





