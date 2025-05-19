
# 7. Driver (driverRoutes.js)

**In this project, we need to get non-financial donations from donors, then deliver them to orphanages or the desired destination. In this table, we can see only drivers added by the admin, not the registered drivers, who need to be reviewed by the admin to add them.**

## 7.1 Get All Drivers 

**API**: http://localhost:3000/api/drivers
**Method**: `GET`  

**Response**:
```json
{
    "success": true,
    "drivers": [
        {
            "driver_id": 1,
            "name": "Momen",
            "phone": "121",
            "is_available": 0
        },
        {
            "driver_id": 2,
            "name": "Ali",
            "phone": "3",
            "is_available": 0
        },
        {
            "driver_id": 3,
            "name": "Ahmed Driver",
            "phone": "123456789",
            "is_available": 1
        }
    ]
}
```

## 7.2 Get Available Drivers

**API**: http://localhost:3000/api/drivers/available
**Method**: `GET`  

**Response**:
```json

{
    "success": true,
    "drivers": [
        {
            "driver_id": 2,
            "name": "Ali",
            "phone": "3",
            "is_available": 1
        },
        {
            "driver_id": 3,
            "name": "Ahmed Driver",
            "phone": "123456789",
            "is_available": 1
        }
    ]
}

```
## 7.3 Get Driver By ID

**API**: http://localhost:3000/api/drivers/2
**Method**: `GET`  

**Response**:
```json
{
    "success": true,
    "message": "Driver found",
    "driver": {
        "driver_id": 2,
        "name": "Ali",
        "phone": "3",
        "is_available": 0
    }
}

```

## 7.4 Delete Driver By ID

**API**: http://localhost:3000/api/drivers/3
**Method**: `DELETE`  

**Response**:
```json

{
    "success": true,
    "message": "Driver deleted"
}

```
## 7.5 Update Driver's Availability

**API**: http://localhost:3000/api/drivers/2/availability
**Method**: `PUT`  

**Request Body**:
```json

{
  "is_available": false
}

```
**Response**:
```json
{
    "success": true,
    "message": "Driver availability updated"
}

```
## 7.6 POST Method

**API**: http://localhost:3000/api/drivers

**Method**: `POST`  

### 7.6.1 Add Driver with Valid Information

**API**: http://localhost:3000/api/drivers
**Method**: `POST`  

**Request Body**:
```json

{
  "name": "Ahmed Driver",
  "phone": "123456789"
}

```
**Response**:
```json

{
    "success": true,
    "message": "Driver created",
    "driverId": 3
}
```

### 7.6.2 Add Driver with Invalid Information

**API**: http://localhost:3000/api/drivers
**Method**: `POST`  

**Request Body**:
```json

{
  "name": "",
  "phone": "789"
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
            "value": "789",
            "msg": "Phone must be valid",
            "path": "phone",
            "location": "body"
        }
    ]
}
```
### 7.6.3 Add Driver not Authorized

**API**: http://localhost:3000/api/drivers
**Method**: `POST`  

**Request Body**:
```json

{
  "name": "Ahmed Driver",
  "phone": "123456789"
}


```
**Response**:
```json

{
    "success": false,
    "error": "You are not authorized to add a driver"
}

```

# 8. Reviews And Trust 

** In this route, anyone can make reviews on the orphanages except for the orphanages' Managers. Deleting a review can only be done by an admin without any conditions. An orphanage manager (user role) can only delete reviews on his/her orphanage if the review's comment contains bad words. These rules were regulated to ensure trust and transparency 
**


## 8.1 Get All Reviews

**API**: http://localhost:3000/api/reviews
**Method**: `GET`  

**Response**:
```json
[
    {
        "review_id": 1,
        "user_id": 1,
        "orphanage_id": 2,
        "rating": 5,
        "comment": "This orphanage provides excellent care for the children."
    },
    {
        "review_id": 2,
        "user_id": 3,
        "orphanage_id": 1,
        "rating": 4,
        "comment": "Good facilities and caring staff, but more activities are needed."
    },
    {
        "review_id": 3,
        "user_id": 2,
        "orphanage_id": 3,
        "rating": 3,
        "comment": "The orphanage is decent, but the children need more educational support."
    }
]

```

## 8.2 Get Reviews By Orphanage's ID

**API**: http://localhost:3000/api/reviews/orphanage/1
**Method**: `GET`  

**Response**:
```json
[
    {
        "review_id": 1,
        "user_id": 5,
        "orphanage_id": 1,
        "rating": 5,
        "comment": "The orphanage is decent, but the children need more educational support."
    },
    {
        "review_id": 2,
        "user_id": 3,
        "orphanage_id": 1,
        "rating": 4,
        "comment": "Good facilities and caring staff, but more activities are needed."
    }


```

## 8.3 Get Review By ID 

**API**: http://localhost:3000/api/reviews/1
**Method**: `GET`  

**Response**:
```json
{
    "review_id": 1,
    "user_id": 1,
    "orphanage_id": 2,
    "rating": 5,
    "comment": "This orphanage provides excellent care for the children."
}

```

## 8.4 POST Method

**API**: http://localhost:3000/api/reviews

**Method**: `POST` 

### 8.4.1 Create Review Successfully 

**API**: http://localhost:3000/api/reviews
**Method**: `POST`  

**Authorized Roles**: Everyone can create reviews except for the orphanage's manager 

**Request Body**:
```json

{
  "orphanage_id": 2,
  "rating": 5,
  "comment": "The children were happy and well taken care of."
}

```
**Response**:
```json

{
    "id": 4,
    "data": {
        "user_id": 4,
        "orphanage_id": 2,
        "rating": 5,
        "comment": "The children were happy and well taken care of."
    },
    "message": "Review created successfully"
}

```

### 8.4.2 Create Review but no such orphanage

**API**: http://localhost:3000/api/reviews
**Method**: `POST`  

**Request Body**:
```json

{
  "orphanage_id": 6,
  "rating": 5,
  "comment": "The children were happy and well taken care of."
}

```
**Response**:
```json

{
    "error": "no such orphanage with this id"
}

```

### 8.4.3 POST Method

**API**: http://localhost:3000/api/reviews
**Method**: `POST`  

**Request Body**:
```json

{
  "orphanage_id": 6,
  "rating": 5,
  "comment": "The children were happy and well taken care of."
}

```
**Response**:
```json

{
    "success": false,
    "error": "you are an orphanage's manager you can not make reviews"
}


```



## 8.5 Delete Method

**API**: http://localhost:3000/api/reviews/1

**Method**: `DELETE`  

### 8.5.1 Delete a Review successfully 

**API**: http://localhost:3000/api/reviews/1
**Method**: `DELETE`  


**Note**: in this example the manager tries to delete a review with inappropriate content. The same message appears when an admin tries to delete a review.

**Response**:
```json
{
    "success": true,
    "message": "Review deleted successfully"
}

```

### 8.5.2 Manager Delete a Review Denied 


**API**: http://localhost:3000/api/reviews/1
**Method**: `DELETE`  



**Response**:
```json
{
    "success": false,
    "error": "Cannot delete review: no inappropriate content"
}

```

### 8.5.3 Delete a Review not authorized


**API**: http://localhost:3000/api/reviews/1
**Method**: `DELETE`  



**Response**:
```json
{
    "success": false,
    "error": "You are not authorized to delete reviews"
} 

```
## 8.6 PUT Method

**API**: http://localhost:3000/api/orphanage/id/verify
**Method**: `PUT`  

### 8.6.1  Update verify flag not by Admin

**API**: http://localhost:3000/api/orphanage/3/verify
**Method**: `PUT`  


**Request Body**:
```json
{
  "verified": false
}


```
**Response**:
```json

{
    "success": false,
    "error": "Only admins can verify orphanages"
}
```

### 8.6.2  Update verify flag by Admin

**API**: http://localhost:3000/api/orphanage/3/verify
**Method**: `PUT`  


**Request Body**:
```json
{
  "verified": true
}


```

**Response**:
```json

{
    "success": true,
    "message": "Verification status updated",
    "data": {
        "orphanageId": "2",
        "verified": true
    }
}
```

## 9. Logistics & Resource Distribution

** In this feature, we implemented a delivery and tracking system to match between donations and drivers. These routes with be called implicitly when creating a donation. (see next)**

### 9.1 GET Deliveries by status type

**API**: http://localhost:3000/api/delivery/in_transit
**Method**: `GET`  

**Response**:
```json
{
    "success": true,
    "deliveries": [
        {
            "delivery_id": 2,
            "donation_id": 2,
            "status": "in_transit",
            "assigned_to": "driver 2",
            "location": "456 Oak St, City, Country",
            "lat": null,
            "lng": null,
            "delivery_time": null,
            "driver_id": null
        },
        {
            "delivery_id": 4,
            "donation_id": 3,
            "status": "in_transit",
            "assigned_to": "Momen",
            "location": "15 Main St, Nablus",
            "lat": null,
            "lng": null,
            "delivery_time": null,
            "driver_id": 1
        }
    ]
}
```

**API**: http://localhost:3000/api/delivery/done
**Method**: `GET`  

**Response**:
```json

{
    "success": true,
    "deliveries": [
        {
            "delivery_id": 3,
            "donation_id": 3,
            "status": "done",
            "assigned_to": "driver 3",
            "location": "789 Pine St, City, Country",
            "lat": null,
            "lng": null,
            "delivery_time": null,
            "driver_id": null
        }
    ]
}

```

### 9.2 GET Deliveries location by ID


**API**: http://localhost:3000/api/delivery/5/track
**Method**: `GET`  


**Response**:
```json

{
    "success": true,
    "location": {
        "lat": "40.73061000",
        "lng": "-73.93524200"
    }
}

```

### 9.3 Update delivery Status


**API**: http://localhost:3000/api/delivery/4/status
**Method**: `PUT`  

**Request Body**:

```json
{
  "status": "in_transit"
}

```
**Response**:

```json

{
    "success": true,
    "message": "Status updated"
}

```


### 9.4 Update delivery Location 

**API**: http://localhost:3000/api/delivery/5/location
**Method**: `PUT`  

**Request Body**:

```json
{
  "lat": 40.730610,
  "lng": -73.935242
}


```
**Response**:

```json

{
    "success": true,
    "message": "Location updated"
}

```


## 9.5 POST Methos

### 9.5.1 add delivery and found an available driver

**API**:http://localhost:3000/api/delivery
**Method**: `POST`  

**Request Body**:

```json

{
  "donation_id": 3,
  "location": "15 Main St, Nablus"
}

```
**Response**:

```json

{
    "success": true,
    "message": "Delivery assigned to driver Ali, process will start within a week",
    "deliveryId": 9,
    "assignedDriver": "Ali"
}

```

### 9.5.2 add delivery and found an available driver

**API**:http://localhost:3000/api/delivery
**Method**: `POST`  

**Request Body**:

```json

{
  "donation_id": 4,
  "location": "15 Main St, Nablus"
}

```
**Response**:

```json

{
    "success": true,
    "message": "Delivery created but no driver was available at the moment.",
    "deliveryId": 10,
    "assignedDriver": null
}

```
## 10. Donation Management 
**This part shows different operations on the donations. Different APIs have different accessibility by various Roles**

## 10.1 Get All Donations

**API**: http://localhost:3000/api/donations
**Method**: `GET`  


### 10.1.1 Not Admin (Not Authorized)


**Response**:
```json

{
    "success": false,
    "error": "Only admins can view all donations"
}

```

### 10.1.2 Admin  (Authorized)


**Response**:
```json

{
    "success": true,
    "data": [
        {
            "donation_id": 1,
            "user_id": 1,
            "orphanage_id": 1,
            "type": "money",
            "category": "general",
            "amount": "100.00",
            "details": "Donation for general needs at Hope Orphanage",
            "created_at": "2025-05-09T17:54:13.000Z"
        },
        {
            "donation_id": 2,
            "user_id": 2,
            "orphanage_id": 2,
            "type": "clothes",
            "category": "clothing",
            "amount": null,
            "details": "Clothes donated for children at Sunshine Home",
            "created_at": "2025-05-09T17:54:13.000Z"
        },
        {
            "donation_id": 3,
            "user_id": 4,
            "orphanage_id": 3,
            "type": "books",
            "category": "education",
            "amount": null,
            "details": "Books donated for educational purposes at Future Care Center",
            "created_at": "2025-05-09T17:54:13.000Z"
        }
    ]
}

```

## 10.2 Get Donation By ID

**API**: http://localhost:3000/api/donations/id
**Method**: `GET`  


### 10.2.1 Not Authorized 

**API**: http://localhost:3000/api/donations/5
**Method**: `GET`  

**Response**:
```json

{
    "success": false,
    "error": "Not authorized to view this donation"
} 
```


### 10.2.2  (Authorized)

** Admin and Orphanage Managers can see any donation, and donation's owner can see their own donations ** 

**API**: http://localhost:3000/api/donations/2
**Method**: `GET`  

**Response**:
```json
{
    "success": true,
    "data": {
        "donation_id": 6,
        "user_id": 4,
        "orphanage_id": 1,
        "type": "money",
        "category": "education",
        "amount": "50.00",
        "details": "For school supplies",
        "created_at": "2025-05-12T14:40:37.000Z"
    }
}

```

## 10.3 Get User's Donation 

**API**: http://localhost:3000/api/donations/user/my-donations
**Method**: `GET`  

**Response**:
```json


{
    "success": true,
    "data": [
        {
            "donation_id": 3,
            "user_id": 4,
            "orphanage_id": 3,
            "type": "books",
            "category": "education",
            "amount": null,
            "details": "Books donated for educational purposes at Future Care Center",
            "created_at": "2025-05-09T17:54:13.000Z"
        },
        {
            "donation_id": 6,
            "user_id": 4,
            "orphanage_id": 1,
            "type": "money",
            "category": "education",
            "amount": "50.00",
            "details": "For school supplies",
            "created_at": "2025-05-12T14:40:37.000Z"
        }
    ]
}
```


## 10.4 Get Donation By orphanage ID 

**API**: http://localhost:3000/api/donations/orphanage/1
**Method**: `GET`  

**Response**:
```json

{
    "success": true,
    "data": [
        {
            "donation_id": 1,
            "user_id": 1,
            "orphanage_id": 1,
            "type": "money",
            "category": "general",
            "amount": "100.00",
            "details": "Donation for general needs at Hope Orphanage",
            "created_at": "2025-05-09T17:54:13.000Z"
        },
        {
            "donation_id": 4,
            "user_id": 5,
            "orphanage_id": 1,
            "type": "clothes",
            "category": "clothing",
            "amount": null,
            "details": "Winter jackets for children",
            "created_at": "2025-05-12T14:17:43.000Z"
        },
        {
            "donation_id": 5,
            "user_id": 5,
            "orphanage_id": 1,
            "type": "clothes",
            "category": "clothing",
            "amount": null,
            "details": "Winter jackets for children",
            "created_at": "2025-05-12T14:23:51.000Z"
        },
        {
            "donation_id": 6,
            "user_id": 4,
            "orphanage_id": 1,
            "type": "money",
            "category": "education",
            "amount": "50.00",
            "details": "For school supplies",
            "created_at": "2025-05-12T14:40:37.000Z"
        }
    ]
}

```

## 10.5 Get Donation sorted by type

**API**: http://localhost:3000/api/donations/type_summary
**Method**: `GET`  

**Response**:
```json

{
    "success": true,
    "data": [
        {
            "type": "money",
            "count": 4
        },
        {
            "type": "clothes",
            "count": 3
        },
        {
            "type": "books",
            "count": 1
        },
        {
            "type": "medical",
            "count": 4
        }
    ],
    "chartData": {
        "labels": [
            "money",
            "clothes",
            "books",
            "medical"
        ],
        "values": [
            4,
            3,
            1,
            4
        ]
    }
}

```

## 10.6 POST Method 

**Roles who registered as donor, sponsor and admin can make a donation. Here when the donation type is Money the operation taken is to add a payment transaction and get a some fee then track the transaction**

**API**: http://localhost:3000/api/donations
**Method**: `POST`

### 10.6.1 Donate By Money


**Request Body**:
```json

{
  "orphanage_id":2 ,
  "type": "money",
  "category": "clothing",
  "amount": 10,
   "details": "Winter jackets for children",
  "location": "main st, Hebron"
}
```

**Response**:
```json

{
    "success": true,
    "donationId": 13,
    "platform_fee": 0.2,
    "amount_sent_to_cause": 9.8,
    "message": "Donation created successfully"
}

```

**new row will be added to table donation_tracking**


### 10.6.2 Donate By non-monetary donation

**notice the information of delivery: no available drivers to get the donations**



**Request Body**:

```json
{
  "orphanage_id":2 ,
  "type": "medical",
  "category": "healthcare",
  "amount": 10,
  "details": "For hospital supplies",
  "location": "main st, Ramallah"
}

```

**Response**:
```json

{
    "success": true,
    "donationId": 10,
    "message": "Donation created successfully",
    "delivery": {
        "deliveryId": 12,
        "message": "Delivery created but no driver was available at the moment.",
        "driver": null
    }
}
```

**new row will be added to table donation_tracking**



### 10.6.3 Donate By not authorized role
 

**Request Body**:
```json
{
  "orphanage_id":2 ,
  "type": "clothes",
  "category": "clothing",
  "amount": 15,
   "details": "Winter jackets for children",
  "location": "main st, Hebron"
}

```
**Response**:

```json
{
    "success": false,
    "error": "Only donors, sponsors, or admins can create donations"
}

```
### 10.6.4 invalid Inputs
 

**Request Body**:
```json
{
  "orphanage_id":2 ,
  "type": "",
  "category": "",
  "amount": 10,
  "details": "",
  "location": ""
}

```
**Response**:

```json
{
    "errors": [
        {
            "type": "field",
            "value": "",
            "msg": "Invalid donation type",
            "path": "type",
            "location": "body"
        },
        {
            "type": "field",
            "value": "",
            "msg": "Invalid donation category",
            "path": "category",
            "location": "body"
        }
    ]
}

```


## 10.6 Track Donations

** **

**API**: http://localhost:3000/api/donations/6/status
**Method**: `PATCH`

**Allowed Roles**: Admins and orphanages managers.

**Request Body**:
```json

{
  "status": "delivered"
}

```
**Response**: (authorized)
```json

{
    "success": true,
    "message": "Donation status updated"
}

```

**Response**: (not authorized)
```json

{
    "success": false,
    "error": "Only admins or orphanage managers can update donation status"
}

```


## 10.6 Track Donations (Update Status for donations)


**API**: http://localhost:3000/api/donations/6/status
**Method**: `PATCH`

**Allowed Roles**: Admins and orphanages managers.

**Request Body**:
```json

{
  "status": "delivered"
}

```
**Response**: (authorized)
```json

{
    "success": true,
    "message": "Donation status updated"
}

```

**Response**: (not authorized)
```json

{
    "success": false,
    "error": "Only admins or orphanage managers can update donation status"
}

```



## 10.7 Delete Donations

** **

**API**: http://localhost:3000/api/donations/5
**Method**: `DELETE`

**Allowed Roles**: Admins, orphanages managers and donation's owner.


**Response**: (authorized)
```json

{
    "message": "Donation deleted successfully"
}

```

**Response**: (not authorized)
```json

{
    "success": false,
    "error": "Not authorized to Delete this donation"
}

```
