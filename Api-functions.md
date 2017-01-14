# All Api services
- login 
- bgroups
- userlist 	
- register 
- active 
- notactive 
 

## login
- Purpose : To log into the system.
- Parameters required : "username" and "password".
- Access as : "api/login?username=&password=".
- returns : authenticated token value.


## bgroups
- Purpose : To give blood category list.
- Parameteres required : NONE.
- Access as : "api/bgroup"
- Returns : id and blood group 
`[{"id":1,"name":"A +"},{"id":2,"name":"A -"}]`


## userlist 	
- Purpose : to give list of people as per blood group
## register 
## active 
## notactive 