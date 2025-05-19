
# 1. Sign-Up (authRoutes.js)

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

