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

