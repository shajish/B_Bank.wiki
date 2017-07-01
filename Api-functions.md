# All Api services
- login
- logout
- bgroups
- district
- register
- userlist
- active
- notactive

### Note:  
*  whenever the operation is success  [status_code=0]
*  if the operation is failure        [status_code =other than 0] 

## login
- **Method**: POST
- **Purpose**: To log into the system.
- **Parameters required** : "username" and "password".
- **Access as** : "api/login?username=&password=".
- **Returns** : authenticated token value.

## logout
- **Method**: GET
- **Purpose**: To log out from the system.
- **Requires**: authenticated token.
- **Parameters required** : NONE
- **Access as** : "api/logout
- **Returns** : message of success/failure


## bgroups
- **Method**: GET
- **Purpose** : To give blood category list.
- **Parameters required** : NONE.
- **Access as** : "api/bgroup"
- **Returns** : id and blood group

## district
- **Method**: GET
- **Purpose** : To list of districts.
- **Parameters required** : NONE.
- **Access as** : "api/district"
- **Returns** : id and district name

## register
- **Method**: POST
- **Purpose** : To register new user
- **Parameters required** :  username,password,name,email,location,contacts,category_id
- **Access as** : "api/register"
- **Returns** : success or failure message

## userlist 
- **Method**: POST	
- **Purpose** : to give list of people as per blood group
- **Parameters required** : category_id also district_id[optional paramenter for filtering]
- **Access as** : "api/userlist"
- **Returns** : list of users

## active 
- **Method**: GET
- **Purpose** : to make user available for donating.
- **Parameters required** : NONE
- **Access as** : "api/active"
- **Returns** : success/failure message

## notactive 
- **Method**: GET
- **Purpose** : to make user unavailable for donating
- **Parameters required** : NONE
- **Access as** : "api/notactive"
- **Returns** : success/failure message
