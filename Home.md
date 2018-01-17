Welcome to the laravel-one wiki!

## REST API

### User Signup

Method: POST
```
http://dev.thestackerapp.com/api/signup
```
Body:
```
username
password
email
```

### user Confirm Signup
Method: POST
```
http://dev.thestackerapp.com/api/confirm-signup
```
POST Body
```
username
code
```

### Autenticate
This is equivalent of sign in and will return a json
Method: POST
```
http://dev.thestackerapp.com/api/authenticate
```
POST BODY
```json
{
    username: "",
    password: ""
}
```

