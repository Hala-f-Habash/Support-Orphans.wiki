
# 1. Sign-Up (authRoutes.js)

**In the users table in the project database, there are several roles, each of which has specific permissions. By signing up, the user can specify his role to add it to the users table.**

## 1.1 Invalid Sign-up

**API**: http://localhost:3000/api/auth/register 
**Method**: `POST`  

**Request Body**:
```json
{
  "name": "",
  "email": "noora.doe@.com",
  "password": "Noora",
  "role": ""
}
```
**Response**:
```json
{
    "errors": [
        {
            "type": "field",
            "value": "",
            "msg": "Name is required",
            "path": "name",
            "location": "body"
        },
        {
            "type": "field",
            "value": "noora.doe@.com",
            "msg": "Valid email is required",
            "path": "email",
            "location": "body"
        },
        {
            "type": "field",
            "value": "Noora",
            "msg": "Min 6 characters password",
            "path": "password",
            "location": "body"
        },
        {
            "type": "field",
            "value": "",
            "msg": "Invalid role",
            "path": "role",
            "location": "body"
        }
    ]
}
```
## 1.2 Sign-up-admin

**API**: http://localhost:3000/api/auth/register 
**Method**: `POST`  
**Request Body**:
```json
{
  "name": " waleed",
  "email": "waleed.doe@example.com",
  "password": "WaleedWaleed",
  "role": "admin"
}
```
**Response**:
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 8,
        "name": " waleed",
        "email": "waleed.doe@example.com",
        "role": "admin"
    }
}
```
## 1.3 Sign-up-donor
  
**Request Body**:
```json
{
  "name": "Raghad",
  "email": "Raghad.doe@gmail.com",
  "password": "RaghadRaghad",
  "role": "donor"
}


```
**Response**:
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 15,
        "name": "Raghad",
        "email": "Raghad.doe@gmail.com",
        "role": "donor"
    }
}

```
## 1.4 Sign-up-volunteer
**Request Body**:
```json
{
  "name": "noora",
  "email": "noora.doe@example.com",
  "password": "NooraNoora",
  "role": "volunteer"
}

```
**Response**:
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 14,
        "name": "noora",
        "email": "noora.doe@example.com",
        "role": "volunteer"
    }
}

```
## 1.5 Sign-up-sponsor
**Request Body**:
```json
{
  "name": "rana",
  "email": "rana.doe@gmail.com",
  "password": "RanaRana",
  "role": "sponsor"
}


```
**Response**:
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 17,
        "name": "rana",
        "email": "rana.doe@gmail.com",
        "role": "sponsor"
    }
}

```
## 1.6 Sign-up-orphanageManager
**Request Body**:
```json
{
  "name": "omar",
  "email": "omar.doe@gmail.com",
  "password": "OmarOmar",
  "role": "orphanageManager"
}


```
**Response**:
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 16,
        "name": "omar",
        "email": "omar.doe@gmail.com",
        "role": "orphanageManager"
    }
}
```
## 1.7 Sign-up-driver
**Request Body**:
```json
{
  "name": "hasan",
  "email": "hasan.doe@gmail.com",
  "password": "HasanHasan",
  "role": "driver"
}



```
**Response**:
```json
{
    "message": "User registered successfully",
    "user": {
        "id": 18,
        "name": "hasan",
        "email": "hasan.doe@gmail.com",
        "role": "driver"
    }
}
```
# 2. Log-In (authRoutes.js)
To implement authentication for users in Node.js using **JWT**, and **bcrypt** for passwords, we use JWT  to identify who the user is and to grant permissions , The response of the log-in contains the JWT of the user, to use it in the request header later.

## 2.1 Sign-up-admin

**API**: http://localhost:3000/api/auth/login
**Method**: `POST`

**Request Body**:
```json
{
  "email": "waleed.doe@example.com",
  "password": "WaleedWaleed"
}

```
**Response**:
```json
{
    "message": "Login successful",
    "user": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjgsIm5hbWUiOiIgd2FsZWVkIiwicm9sZSI6ImFkbWluIiwiaWF0IjoxNzQ3MTY1NTUyLCJleHAiOjE3NDcxNjkxNTJ9.xLB5vDB1TnOOBqyga9u-iM80RVII1JGzXYqihcjGcZQ",
        "user": {
            "id": 8,
            "name": " waleed",
            "email": "waleed.doe@example.com",
            "role": "admin"
        }
    }
}

```
## 2.2 Sign-up-sponsor

**API**: http://localhost:3000/api/auth/login
**Method**: `POST`

**Request Body**:
```json
{
  "email": "Hala.doe@example.com",
  "password": "HalaHala"
}

```
**Response**:
```json
{
    "message": "Login successful",
    "user": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjUsIm5hbWUiOiIgSGFsYSIsInJvbGUiOiJzcG9uc29yIiwiaWF0IjoxNzQ2OTY2OTE2LCJleHAiOjE3NDY5NzA1MTZ9.CrltDPW1khxxU5BjcFPEVjA88uXIJI3GQ1yysl6TfDw",
        "user": {
            "id": 5,
            "name": " Hala",
            "email": "Hala.doe@example.com",
            "role": "sponsor"
        }
    }
}

```
## 2.3 Sign-up-donor

**Request Body**:
```json
{
  "email": "rema.doe@example.com",
  "password": "RemaRema"
}


```
**Response**:
```json
{
    "message": "Login successful",
    "user": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjEyLCJuYW1lIjoiIHJlbWEiLCJyb2xlIjoiZG9ub3IiLCJpYXQiOjE3NDc0MDE2MjMsImV4cCI6MTc0NzQwNTIyM30.XVnJdYVDt3Jx2zt0eowCOwgeKr2s2EmsyXDTia0qG1k",
        "user": {
            "id": 12,
            "name": " rema",
            "email": "rema.doe@example.com",
            "role": "donor"
        }
    }
}

```
## 2.4 Sign-up-orphanageManager

**Request Body**:
```json
{
  "email": "reem.doe@example.com",
  "password": "ReemReem"
}


```
**Response**:
```json
{
    "message": "Login successful",
    "user": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjEwLCJuYW1lIjoiIHJlZW0iLCJyb2xlIjoib3JwaGFuYWdlTWFuYWdlciIsImlhdCI6MTc0NzQwODk5NywiZXhwIjoxNzQ3NDEyNTk3fQ.fH8nS7RzV5-X3KIUSCqlh4rpZNfkdvPpWtDqcDCj9yU",
        "user": {
            "id": 10,
            "name": " reem",
            "email": "reem.doe@example.com",
            "role": "orphanageManager"
        }
    }
}
```
## 2.5 Sign-up-volunteer

**Request Body**:
```json
{
  "email": "zain.doe@example.com",
  "password": "ZainZain"
}


```
**Response**:
```json
{
    "message": "Login successful",
    "user": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjksIm5hbWUiOiIgemFpbiIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3NDc0MTQwNDIsImV4cCI6MTc0NzQxNzY0Mn0.tstz_OL22tlAPK-3905O8RsE0Vw7vytNda8LXk62b5I",
        "user": {
            "id": 9,
            "name": " zain",
            "email": "zain.doe@example.com",
            "role": "volunteer"
        }
    }
}
```
## 2.6 Sign-up-driver

**Request Body**:
```json
{
  "email": "hasan.doe@gmail.com",
  "password": "HasanHasan"
}


```
**Response**:
```json
{
    "message": "Login successful",
    "user": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjE4LCJuYW1lIjoiaGFzYW4iLCJyb2xlIjoiZHJpdmVyIiwiaWF0IjoxNzQ3NjU1OTkwLCJleHAiOjE3NDc2NTk1OTB9.49shSqfKF4qcbYcg6cErsjz6N3xrvH9glZtzOp9_9jU",
        "user": {
            "id": 18,
            "name": "hasan",
            "email": "hasan.doe@gmail.com",
            "role": "driver"
        }
    }
}
```



