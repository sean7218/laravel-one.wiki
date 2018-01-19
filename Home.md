<img src="https://cdn-images-1.medium.com/max/1201/1*OGCE-B4onkKZyAzf1Ge0Ew.png" width="1000">


# **STACKER REST API**
## Table of Contents
1. [User Management](#)
    - [Signup](#user-signup)
    - [Confirm Signup](#)
    - [Resend Confirmation](#)
    - [Authenticate](#)
    - [get User Claims](#)
    - [Forget Password](#)
    - [Reset Password](#)
2. [Stack Database Store Procedures](#)
    - [Create Stack](#)
    - [Read Stack](#)
    - [Update Stack](#)
    - [Delete Stack](#)
3. [Docker Image](#)
    - [Bitnami Base Image](#)
    - [Docker-Compose File](#)
4. [AWS RDS Database](#)
    - [Connect to RDS](#)
 
***

### User Signup

POST METHOD URL
```
http://dev.thestackerapp.com/api/signup
```

POST Body
```javascript
{
    username: "unique_username",
    password: "123435",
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

### Get User Role
<p> You can assign roles to user and do service call with access control based on the claims.
Form example, if you want to restrict User-A uploading picture but allow User-B uploading picture,
you can check the role of the user, and make corresponding actions.
</p>
<h4></h4>
```
http://dev.thestackerapp.com/api/getUserRole
```

### stackerapp-createStack
```
http://dev.thestackerapp.com/api/createStack

name
owner
goal
balance
```
---
### stackerapp-deleteStack
```
http://dev.thestackerapp.com/api/deleteStack

username
id
```

----------------------------------------------
### stackerapp-updateStack
- Method: Post
```
http://dev.thestackerapp.com/api/updateStack


id
name
```

----------------------------------------------
### stackerapp-getStackById
```
http://dev.thestackerapp.com/api/getStackById/{id}

```

----------------------------------------------
### stackerapp-getStackByUser
```
http://dev.thestackerapp.com/api/getStackByUser/{owner}

```

----------------------------------------------
### stackerapp-getStackByName
```
http://dev.thestackerapp.com/api/getStackByName/{owner}/{name}

```
## Endpoints

#### Photo Resources

- **[<code>GET</code> photos](https://github.com/500px/api-documentation/blob/master/endpoints/photo/GET_photos.md)**
- **[<code>GET</code> photos/search](https://github.com/500px/api-documentation/blob/master/endpoints/photo/GET_photos_search.md)**
- **[<code>GET</code> photos/:id](https://github.com/500px/api-documentation/blob/master/endpoints/photo/GET_photos_id.md)**
- **[<code>GET</code> photos/:id/comments](https://github.com/500px/api-documentation/blob/master/endpoints/photo/GET_photos_id_comments.md)**
- **[<code>GET</code> photos/:id/votes](https://github.com/500px/api-documentation/blob/master/endpoints/photo/GET_photos_id_votes.md)**
- **[<code>PUT</code> photos/:id](https://github.com/500px/api-documentation/blob/master/endpoints/photo/PUT_photos_id.md)**
- **[<code>POST</code> photos](https://github.com/500px/api-documentation/blob/master/endpoints/photo/POST_photos.md)**
- **[<code>POST</code> photos/:id/vote](https://github.com/500px/api-documentation/blob/master/endpoints/photo/POST_photos_id_vote.md)**
- **[<code>DELETE</code> photos/:id/vote](https://github.com/500px/api-documentation/blob/master/endpoints/photo/DELETE_photos_id_vote.md)**
- **[<code>POST</code> photos/:id/tags](https://github.com/500px/api-documentation/blob/master/endpoints/photo/POST_photos_id_tags.md)**
- **[<code>POST</code> photos/:id/comments](https://github.com/500px/api-documentation/blob/master/endpoints/photo/POST_photos_id_comments.md)**
- **[<code>POST</code> photos/:id/report](https://github.com/500px/api-documentation/blob/master/endpoints/photo/POST_photos_id_report.md)**
- **[<code>DELETE</code> photos/:id](https://github.com/500px/api-documentation/blob/master/endpoints/photo/DELETE_photos_id.md)**
- **[<code>DELETE</code> photos/:id/tags](https://github.com/500px/api-documentation/blob/master/endpoints/photo/DELETE_photos_id_tags.md)**