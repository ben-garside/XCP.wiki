## Overview
The flow (movement between stages) of all items within XCP are managed by the [[Flow Manager]], these are effected based on the [[ruleSet]] in which the items pipeline is residing in. 
## Details
For every [[stage]] in the workflow the following settings can be edited:

 - Name (...of the [[status]] within the current [[activity]])
 - Description (...of the [[status]] within the current [[activity]])

And then for each [[ruleSet]] you can configure:

 - Destination stage (the stage that the item will be allowed to move to)
  - This can be a specific stage `10:20` or use a wild card `10:*`
  - NB: if both a wildcard stage and a specific stage are defined the specific rule will be preferred
 - Persistent assignment (if the assignment should stick during this move or be released)
 - Action (the ID of the user action that will need to be triggered before the item will move)
  - (Not implemented in `v1.2`)

## Example #1
![](http://i.imgur.com/qB3tFDo.png?1)

The above screenshot shows two rules have been set up for two ruleSets for the stage `10:05`. 
 - The ones for `ruleSet1` mean that:
  - All item in pipelines 1-7 that are currently `@10:05` can be moved to stage `10:10` or any statuses within Activity `00`. In both cases the assignment will sick.
 - And for `ruleSet2`:
  - All item in pipeline 8 that are currently `@10:05` can also be moved to stage `10:10` or any statuses within Activity `00`. If moved to Activity `00` the assignment will sick, however if it is moved to stage `10:10` the it will release the item (un-assign)

## Example #2
![](http://i.imgur.com/xmgNha7.png)

The above screenshot shows two rules have been set up for a ruleSet for the stage `10:10`.
 1. Any item (in the ruleset) can be moved to any status within the activity `10`
  - Assignment will carry through
 2. Any item (in the ruleset) can be moved to the stage `10:20`
  - Item will be released

If a user moves an item from `10:10` to `10:20`, it would match both of these rules so would it maintain assignment or release? As previously mentioned: 
> if both a wildcard stage and a specific stage are defined the specific rule will be preferred

So the second rule would be used and the assignment would be released 

