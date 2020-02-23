# TDB Frontend

## Authentication

Authentication with the API is done the following way:

1. Do a HTTP request, here represented with a CURL, to your preferred instance of the API, replace username and password with appropriate values.

```
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
  "username": "USERNAME",
  "password": "PASSWORD"
}' 'http://localhost:8080/auth'
```

2. You will receive a JWT token as text if successful, otherwise a JSON stating why you failed.

3. Add this JWT token to your "Authorization" header, for example:

```
curl -X GET --header 'Accept: application/json' --header 'Authorization: INSERT_TOKEN_HERE' 'http://localhost:8080/v1/users'

```

4. If you try to access something you don't have access to, the error message will tell you so. If your token has ran out, you will have to reauthenticate - and the error message will tell you. Otherwise you will get the data you requested or action you asked it to do.

## Permissions

The users are divided into different groups, hereby referred to as roles. The roles that exist at the moment is:

- admin
- raid_leader
- raid_assist
- officer
- raider
- member
- guest

There is also a static role, that gives access to the user's own data - this is `user:USER_ID` which is applied to every user.

For example for profile pages, you would require `admin` privileges or `user:USER_ID` - to enable to user to change his/hers own data.

Permissions are added to the JWT tokens, and can be used to unlock certain parts of UI - if anyone tries to "hack" it, they will be denied if they try to do the action in the API, because this will cause the validation of the JWT to fail.