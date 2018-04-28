< [[Back to "Instructions"|Instructions]]  
***

Archives allow for an automated way to keep track of any Imgur posts that have been tagged. Whenever a `tag` command is issued, if the specified [[taglist]] has an archive associated with it, it will also automatically post a link in a Discord channel. 

# Edit Archive

After selecting the [[taglist]] from the list, it is possible to see the collection of existing archive mappings and add new ones. 

### Discord Channel  
There are 2 ways to retrieve the Discord ID of a channel
- Enabling "Developer Mode" and copying the ID  
See: https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-
- Escaping a channel mention  
See: [[Retrieve Discord ID with escaping]]  

### Ratings (Optional)  
If the selected taglist uses ratings, it is required to select which ratings should be shown in this channel.

### Filters
Any filters that should apply to this archive should be given, separated by spaces. A filter means that a post that contains a filter keyword will **not** appear in the archive. 

### Description
A simple description that should remind you which channel / ratings / filters this archive is for. 

***

![Edit Archive example](https://i.imgur.com/i7ROaml.png)

# Notes

Keep in mind that the archive will only work if the Discord Bot account has write-access to the selected channel. If the archive has been successfully stored but the archiving functionality does not seem to work, please check the permissions of the bot in Discord first.