<img src="https://cdn-images-1.medium.com/max/1201/1*OGCE-B4onkKZyAzf1Ge0Ew.png" width="1000">


# **STACKER REST API**
## Table of Contents
1. [User Management]()
    - [Signup](#user-signup)
    - [Confirm Signup](#)
    - [Resend Confirmation](#)
    - [Authenticate](#)
    - [get User Claims](#)
    - [Forget Password](#)
    - [Reset Password](#)
2. [Stack database store procedures]()
    - [Create Stack](#)
    - [Read Stack](#)
    - [Update Stack](#)
    - [Delete Stack](#)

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

