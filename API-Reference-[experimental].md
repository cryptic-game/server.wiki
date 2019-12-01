# User Endpoints

## Contact MicroService
### Contact a MicroService Endpoint
Request:
```json
{
  "tag":"<tag of the request [string, UUID]>",
  "ms":"<microservice [string]>",
  "endpoint":"<microservice endpoint [string]>",
  "data":"<data sent to the microservice [JSON]>"
}
```

Response:
```json
{
  "tag":"<tag of the request [string, UUID]>",
  "data":"<data sent by the microservice [JSON]>"
}
```

Errors:
* microservice did not answer
```json
{
  "error":"timeout"
}
```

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
  "online":"<number of online players [number]>"
}
```

## Setting Action
### Add or Modify Setting

Request:
```json
{
  "action":"setting",
  "key":"<key [string]>",
  "value":"<value [string]>"
}
```

Response:
```json
{
  "key":"<key [string]>",
  "value":"<value [string]>"
}
```

Errors:
* the key or the value is to long
```json
{
  "error":"unsupported parameter size"
}
```

### Get Setting

Request:
```json
{
  "action":"setting",
  "key":"<key [string]>"
}
```

Response:
```json
{
  "key":"<key [string]>",
  "value":"<value [string]>"
}
```

Errors:
* the setting does not exist
```json
{
  "error":"unknown setting"
}
```

### Delete Setting

Request:
```json
{
  "action":"setting",
  "key":"<key [string]>",
  "delete":""
}
```

Response:
```json
{
  "success":true
}
```

Errors:
* the setting does not exist
```json
{
  "error":"unknown setting"
}
```

## Login Action
### Log In Using the Access Data

Request:
```json
{
  "action":"login",
  "name":"<username [string]>",
  "password":"<password [string]>"
}
```

Response:
```json
{
  "token":"<session token [string, UUID]>"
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

## Logout Action
### Log Out

Prerequisite: the user must be logged in

Request:
```json
{
  "action":"logout"
}
```

Response:
```json
{
  "status":"logout"
}
```

## Session Action
### Log In Using a Valid Session Token

Request:
```json
{
  "action":"session",
  "token":"<session token [string, UUID]>"
}
```

Response:
```json
{
  "token":"<session token [string, UUID]>"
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
  "name":"<username [string]>",
  "mail":"<mail address [string]>",
  "password":"<password [string]>"
}
```

Response:
```json
{
  "token":"<session token [string, UUID]>"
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
  "name":"<username [string]>",
  "password":"<old password [string]>",
  "new":"<new password [string]>",
}
```

Response:
```json
{
  "success":true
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
  "name":"<username [string]>",
  "uuid":"<uuid of the user [string, UUID]>",
  "mail":"<mail address [string]>",
  "created":"<timestamp when the user was created [number]>",
  "last":"<timestamp when the user was last logged in [number]>",
  "online":"<number of online players [number]>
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

Response:
```json
{
  "status":"logout"
}
```

# MicroService Endpoints

## Register Action
### Register a New MicroServer

Request:
```json
{
  "action":"register",
  "name":"<name of the microservice [string]>"
}
```

Errors:
* missing parameters
```json
{
  "error":"missing parameters"
}
```

## Address Action
### Send Data to a User

Request:
```json
{
  "action":"address",
  "user":"<uuid of the user [string, UUID]>",
  "data":"<data sent to the user [JSON]>"
}
```

Errors:
* missing parameters
```json
{
  "error":"missing parameters"
}
```

## User Action
### Get Information About a user

Request:
```json
{
  "action":"user",
  "tag":"<uuid of the request [string, UUID]>",
  "data":{"user":"<uuid of the user [string, UUID]>"}
}
```

Response:
* user is not valid
```json
{
  "tag":"<uuid of the request [string, UUID]>",
  "data":{"valid":false}
}
```
* user is valid
```json
{
  "tag":"<uuid of the request [string, UUID]>",
  "data":
    {
      "valid":true,
      "uuid":"<uuid of the user [string, UUID]>",
      "name":"<username of the user [string]>",
      "mail":"<mail address of the user [string]>",
      "created":"<timestamp when the user was created [number]>",
      "last":"<timestamp when the user was last logged in [number]>"
    }
}
```

Errors:
* missing parameters
```json
{
  "error":"missing parameters"
}
```