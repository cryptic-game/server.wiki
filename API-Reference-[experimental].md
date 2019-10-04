# User Endpoints

## Status Action
### Get the Number of Online Players

Request:
```json
{
  "action":"status"
}
```

Response:
```json
{
  "online":"<number of online players>"
}
```

## Login Action
### Log In Using the Access Data

Request:
```json
{
  "action":"login",
  "name":"<username>",
  "password":"<password>"
}
```

Response:
```json
{
  "token":"<session token>"
}
```

Errors:
* missing parameters
```json
{
  "error":"missing parameters"
}
```

* wrong password or nonexistent user
```json
{
  "error":"permissions denied"
}
```

## Session Action
### Log In Using a Valid Session Token

Request:
```json
{
  "action":"session",
  "token":"<session token>"
}
```

Response:
```json
{
  "token":"<session token>"
}
```

Errors:
* missing parameters
```json
{
  "error":"missing parameters"
}
```

* token is not valid
```json
{
  "error":"invalid token"
}
```

## Register Action
### Create a New Account

Request:
```json
{
  "action":"register",
  "name":"<username>",
  "mail":"<mail address>",
  "password":"<password>"
}
```

Response:
```json
{
  "token":"<session token>"
}
```

Errors:
* missing parameters
```json
{
  "error":"missing parameters"
}
```

* password does not meet the requirements
```json
{
  "error":"invalid password"
}
```

* mail address does not meet the requirements
```json
{
  "error":"invalid email"
}
```

* username already exists
```json
{
  "error":"username already exists"
}
```

## Password Action
### Change the password of the user

Request:
```json
{
  "action":"password",
  "name":"<username>",
  "password":"<old password>",
  "new":"<new password>",
}
```

Response:
```json
{
  "success":"true"
}
```

Errors:
* missing parameters
```json
{
  "error":"missing parameters"
}
```

* password is not correct, new password does not meet the requirements or the user does not exists
```json
{
  "error":"permissions denied"
}
```

## Info Action
### Get Information About the Logged-In User

Prerequisite: the user must be logged in

Request:
```json
{
  "action":"info"
}
```

Response:
```json
{
  "name":"<username>",
  "mail":"<mail address>",
  "created":"<timestamp when the user was created>",
  "last":"<timestamp when the user was last logged in>",
  "online":"<number of online players>"
}
```

## Delete Action
### Delete the Logged-In User

Prerequisite: the user must be logged in

Request:
```json
{
  "action":"delete"
}
```