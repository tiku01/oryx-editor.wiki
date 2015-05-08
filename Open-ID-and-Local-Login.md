## Adding plugin to the database
Run the following command   
    ```postgres@debian$ psql poem < workspace/oryx-editor/poem-jvm/data/database/local_login.sql```  
Make sure the user is ```postgres``` while executing the command

## Switching from local login to openid   
By default local login is enabled   
In the file ```poem-jvm\build.xml```   
Replace the variable name  ```${locallogin}``` with ```${openid}``` in the line   
    ```<file name='${locallogin}'/>```   

## ADDING A NEW USER  
There are four variable required to be defined, oldusername, newusername, password and idcreate.   
```postgres@debian:/oryx-editor/poem-jvm/data/database$psql -v olduser="'<<openid or old username | leave it empty for creating new user>>'"  -v newuser="'<<new username>>'" -v password="'<<password | leave it empty while switching back from local login to open id>>'" -v idcreate=<< 0 to change from opeid to local login, 1 to create a new user>> poem < create_user.sql```   

## EXAMPLES

### CREATE A NEW USER
```postgres@debian:/oryx-editor/poem-jvm/data/database$psql -v olduser="''" -v password="'oryx'" -v newuser="'oryx'" -v idcreate=1 poem < create_user.sql```  

### CHANGE THE EXISTING OPENID TO LOCAL LOGIN
```postgres@debian:/oryx-editor/poem-jvm/data/database$psql -v olduser="'https://profiles.google.com/110417009981450280777'", password="'john'" -v newuser="'john'" -v idcreate=0 poem < create_user.sql```

### CHANGE FROM LOCAL LOGIN TO OPENID (LEAVE THE PASSWORD VARIABLE EMPTY)
```postgres@debian:/oryx-editor/poem-jvm/data/database$psql -v olduser="'john'" -v newuser="'https://profiles.google.com/110417009981450280777'" -v password="''" -v idcreate=0 poem <create_user.sql```   

**Please note the openid being replaced would not be stored. So if you are planning to switch back from local login to openid login, please do keep your openid saved somewhere.**
