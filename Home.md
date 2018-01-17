Welcome to the laravel-one wiki!

## REST API

### User Signup

POST METHOD URL
```
http://dev.thestackerapp.com/api/signup
```

POST Body
```javascript
{
    username: "new_user_name",
    password: "OneCapitalAtLeast8WithNumber",
    email: "some@gmail.com"
}
```

### user Confirm Signup
POST METHOD URL
```
http://dev.thestackerapp.com/api/confirm-signup
```
POST BODY
```javascript
{
    username: "someusername",
    code: "122311"
}
```

### Authenticate

POST METHOD URL
```
http://dev.thestackerapp.com/api/authenticate
```
POST BODY
```javascript
{
    username: "",
    password: ""
}
```

