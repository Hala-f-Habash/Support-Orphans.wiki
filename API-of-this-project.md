
# 1. Sign-Up 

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
# 2. Log-In 
To implement authentication for users in Node.js using **JWT**, and **bcrypt** for passwords, we use JWT  to identify who the user is and to grant permissions , The response of the log-in contains the JWT of the user, to use it in the request header later.

## 2.1 Log-In-admin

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
## 2.2 Log-In-sponsor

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
## 2.3 Log-In-donor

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
## 2.4Log-In-orphanageManager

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
## 2.5 Log-In-volunteer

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
## 2.6 Log-In-driver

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
# 3. Orphan Profiles & Sponsorships 
**Sponsors can only sponsor.** 

This feature allows orphanage managers to create and manage orphan profiles that include personal information (name, age), education status, health conditions, and profile images. Sponsors can view orphans and choose to sponsor a child using either a **one-time** or **monthly** model.
Each orphan profile also displays:

* Real-time updates (education, health, general).
* Uploaded media via **multer** .
* Sponsorship history.

## 3.1 View All Orphans

**API**: http://localhost:3000/api/orphans
**Method**: `GET`  
**Response**:
```json
[
    {
        "orphan_id": 1,
        "name": "Emma Williams",
        "age": 7,
        "education": "Kindergarten",
        "health": "Good health, no issues",
        "orphanage_id": 1,
        "profile_img": "emma.jpg"
    },
    {
        "orphan_id": 2,
        "name": "Liam Johnson",
        "age": 12,
        "education": "Primary School",
        "health": "Needs medical checkup",
        "orphanage_id": 2,
        "profile_img": "liam.jpg"
    },
    {
        "orphan_id": 3,
        "name": "Sophia Brown",
        "age": 9,
        "education": "Elementary School",
        "health": "Asthma, needs care",
        "orphanage_id": 3,
        "profile_img": "sophia.jpg"
    },
    {
        "orphan_id": 4,
        "name": "mariam",
        "age": 12,
        "education": "Grad4",
        "health": "Healthy",
        "orphanage_id": 2,
        "profile_img": null
    },
    {
        "orphan_id": 5,
        "name": "noor",
        "age": 8,
        "education": "Not Studieng",
        "health": "Healthy",
        "orphanage_id": 1,
        "profile_img": null
    },
    {
        "orphan_id": 6,
        "name": "Ali",
        "age": 10,
        "education": "Grade4",
        "health": "Healthy",
        "orphanage_id": 3,
        "profile_img": null
    },
    {
        "orphan_id": 7,
        "name": "Alia",
        "age": 10,
        "education": "Grade4",
        "health": "Healthy",
        "orphanage_id": 2,
        "profile_img": "1746966496453-p6.jpg"
    },
    {
        "orphan_id": 8,
        "name": "samia",
        "age": 12,
        "education": "Grade4",
        "health": "Healthy",
        "orphanage_id": 3,
        "profile_img": "1747488744693-p5.jpg"
    }
]
```
## 3.2 View Specific Orphan By ID 

**API**: http://localhost:3000/api/orphans/1
**Method**: `GET`  

**Response**:
```json
{
    "orphan": {
        "orphan_id": 1,
        "name": "Emma Williams",
        "age": 7,
        "education": "Kindergarten",
        "health": "Good health, no issues",
        "orphanage_id": 1,
        "profile_img": "http://localhost:3000/uploads/emma.jpg"
    },
    "updates": [
        {
            "update_id": 1,
            "orphan_id": 1,
            "type": "education",
            "description": "Child started school again",
            "media_url": "C:\\Users\\97059\\Desktop\\All Semesters\\2'nd semester 2024-2025\\Advanced software\\Project_hopeconnect\\uploads\\p1.jpg",
            "created_at": "2025-05-11T11:32:37.000Z"
        }
    ],
    "sponsors": [
        {
            "sponsorship_id": 1,
            "user_id": 1,
            "orphan_id": 1,
            "type": "monthly",
            "amount": "50.00",
            "start_date": "2024-12-31T22:00:00.000Z",
            "end_date": null
        },
        {
            "sponsorship_id": 8,
            "user_id": 5,
            "orphan_id": 1,
            "type": "one-time",
            "amount": "400.00",
            "start_date": "2025-05-10T21:00:00.000Z",
            "end_date": null
        }
    ]
}
```
## 3.3 Add Orphan Profile 
**Admin Only**

**API**: http://localhost:3000/api/orphans
**Method**: `POST`  

**Header**:
Authorization : `Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjgsIm5hbWUiOiIgd2FsZWVkIiwicm9sZSI6ImFkbWluIiwiaWF0IjoxNzQ3NjY1MjY2LCJleHAiOjE3NDc2Njg4NjZ9.Ax7T9jrPFhGYYZDhlHuMoz6Kb4pbw-ovMF9_jKQVjCE` 

**Body**:
```json
{

    "name":"rami",
    "age":9,
    "education":"Grade3",
    "health":"Helthy",
    " orphanage_id":4,
    "profile_img":"http://localhost:3000/uploads/p1.jpg"
}
```
**Response**:
```json
{
    "message": "Orphan created",
    "orphanId": 10
}
```
## 3.4 Add Sponsor Ship By Sponsor
**SponsorsOnly**

**API**: http://localhost:3000/api/orphans/1/sponsor
**Method**: `POST`  

**Header**: 
Authorization : `Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjUsIm5hbWUiOiIgSGFsYSIsInJvbGUiOiJzcG9uc29yIiwiaWF0IjoxNzQ2OTYxMjcwLCJleHAiOjE3NDY5NjQ4NzB9.Tx5lPKIAz5WwZOazHZcWTm7wp1XkGyz0H9v7rsBdazo` 

**Body**:
```json
{
  "type": "one-time",
  "amount": 400
}
```
**Response**:
```json
{
    "message": "Sponsorship successful",
    "sponsorshipId": 8
}
```
## 3.5 Not Sponsor cant sponsor
**API**: http://localhost:3000/api/orphans/1/sponsor
**Method**: `POST`  

**Header**: 
Authorization : `Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjUsIm5hbWUiOiIgSGFsYSIsInJvbGUiOiJzcG9uc29yIiwiaWF0IjoxNzQ2OTYxMjcwLCJleHAiOjE3NDY5NjQ4NzB9.Tx5lPKIAz5WwZOazHZcWTm7wp1XkGyz0H9v7rsBdazt` 

**Body**:
```json
{
  "type": "one-time",
  "amount": 400
}
```
**Response**:
```json
{
    "error": "Only sponsors can perform this action"
}
```
## 3.6 Update Orphans Profile
**Admin Only**

**API**: http://localhost:3000/api/orphans/1/updates
**Method**: `POST`  

**Header**: 
Authorization : `Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjgsIm5hbWUiOiIgd2FsZWVkIiwicm9sZSI6ImFkbWluIiwiaWF0IjoxNzQ2OTYyOTk0LCJleHAiOjE3NDY5NjY1OTR9.s0DmjQ3xmea-wqDPQ8_dfgHFea_0H4SIm-5mQ2caCp0`

**Body**:
```json
{
  "type": "education",
  "description": "Child started school again",
  "media_url": "http://localhost:3000/uploads/update1.jpg"
}

```
**Response**:
```json
{
    "message": "Update added",
    "updateId": 1
}
```
# 4. Volunteer & Service Matching







