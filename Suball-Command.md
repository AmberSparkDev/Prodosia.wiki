The `suball` command will subscribe a collection of users to a specified taglist. 

## Requirements for this command
There are a number of requirements for this command:
 - It is required that this command is posted as an Imgur comment. This will not work through discord. 
 - It is required that the post this command is used on was previously used to tag a post. It does not matter where precisely the `tag` command was issued, so long as it is among the comments of the post. 
 - It is required that the person that originally tagged the post also issues the `suball` command. 

The command will only look for comments underneath the same parent comment it was issued under (or only the root comments of a post if it was posted in the root). To illustrate:  
 - Parent comment (ignored)
   - comment 0
   - comment 1
   - @Tagaroo suball
   - comment 2 
     - sub-comment 2 (ignored)

The `suball` command will subscribe all Imgur users that replied **to the parent comment**. These users are automatically subscribed to the [[Taglist]] that was tagged beforehand by the same [[Tracker]]. By default all ratings and no filters are applied for these subscriptions.  

It is possible through arguments to limit the subscription of users to a specific syntax. This requires anyone that comments to the parent comment to adhere to a specified syntax.  

## Arguments
- Pattern (Optional)  
  It is possible to request that the Imgur users that respond adhere to a specific syntax. This pattern must be between `""` quotation marks.   
  Several examples:
   - a
   - b