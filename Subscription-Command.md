The `sub` command will subscribe the specified user to the indicated taglists. Any tracker can only subscribe a user to the taglists that it has permissions for, any other lists will be ignored. Subscriptions can only be done for one user at a time. If a larger volume of users should be subscribed / unsubscribed, please take a look at 
*  [[suball|Suball Command]]  
*  [[unsuball|Unsuball Command]]   

When changing the subscription data for a user, it is not necessary to unsubscribe them first. Issuing a sub command will **overwrite** the subscription data for the **specified** taglists. It will keep the original subscriptions for any taglists that weren't mentioned intact. 

## Arguments  



## Syntax example  

We use:
`new_user`: the account-name of the new user.  
`abc`, `def`: taglists  
`weather`: filter  

