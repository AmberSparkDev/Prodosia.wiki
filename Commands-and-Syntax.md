Prodosía can recognize commands issued to it through imgur comments and discord messages. In both cases there needs to be a corresponding [[Tracker]] or the command is ignored. 

## Prefix

Each command starts with a prefix. This prefix can be set up by the user itself.  
The default prefix for imgur will be `@Tagaroo `  
The default prefix for discord will be the username of the bot. 

The prefix must be separate from a sentence:  
YES: `prepended_comment @Tagaroo arguments`  
YES: `@Tagaroo arguments`
NO:  `prepended_comment@Tagaroo arguments`  

## Command

After the prefix the actual command that must be executed should be issued. 
By default the following commands are available:
* [[getlist|Getlist Command]]
* [[getuser|Getuser Command]]
* [[sub|Subscription Command]]
* [[tag|Tag Command]]
* [[unsub|Unsubscription Command]]

The command needs to be separate from its arguments. In some cases it needs to be separate from the command prefix as well.  
For example:  
* For `@Tagaroo ` (notice the space at the end) the command needs to be separate  
  YES: `prepended_comment @Tagaroo command arguments`  
  NO:  `prepended_comment @Tagaroocommand arguments`  
* For `!` (notice the lack of a space at the end) the command does not need to be separate  
  YES: `prepended_comment ! command arguments`
  YES: `prepended_comment !command arguments`





