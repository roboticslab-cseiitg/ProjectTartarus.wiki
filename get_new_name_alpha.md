#### Syntax:
```
get_new_name_alpha(Agent_name)  % The predicate provides a new alphabetic name that can be used to christen an agent. %
```
**Agent _name**: <atom - >


#### Description:

This predicate returns the 6-character random alphabetic name to be used for an agent. 

#### Example:
```
?-get_new_name_alpha(New_Name).
```
The output is:
```
?- New_Name = wqcfsd.
```


