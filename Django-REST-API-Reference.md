## GET /api/v1/users 

### Resource
```
GET /api/v1/users
```

| Field | Type | Description |
| :-------- | :--------: | --------------- |
| user_name | charField  | user identifier |
| email     | emailField | user email associated to account. used for login |
| f_name    | charField  | user's first name |
| l_name    | charField  | users' last name |
| password  | charField  | user created password |
| Is active | boolField  | True when user is currently logged in |


## GET /api/v1/tickets 

### Resource
```
GET /api/v1/tickets
```

| Field | Type | Description |
| :----------- | :--------: | --------------- |
| ticket_event | charField  | ticket's event name |
| ticket_price | floatField | the price set by the seller for the ticket |
| ticket_type  | charField (GA, VIP, AS) | type of the ticket; general admission, vip, or assigned seating |


## GET /api/v1/events

### Resource
```
GET /api/v1/events
```

| Field | Type | Description |
| :------------ | :--------: | --------------- |
| event_name    | charField  | name of event |
| event_venue   | charField | name of event venue |
| event_city    | charField | city event takes place |
| event_date    | DateTimeField | date of event |

# Response

## User
```
 {
    "uid": 1,
    "last_login": null,
    "is_superuser": false,
    "email": "admin@example.com",
    "user_name": "admin",
    "f_name": "",
    "l_name": "",
    "is_active": true,
    "password": "password",
    "created_at": "2018-10-30T23:53:24.025332Z",
    "groups": [],
    "user_permissions": []
}
```

## Ticket
```
{
    "tid": 1,
    "ticket_event": "slander",
    "ticket_price": 45.54,
    "created_at": "2018-11-04T03:56:59.274072Z",
    "ticket_type": "GA"
}
```

## Event
```
{
    "eid": 1,
    "event_name": "Slander",
    "event_venue": "City National Civic",
    "event_city": "San Jose",
    "event_date": "2018-11-10T19:00:00Z",
    "tickets_avail": 64,
    "created_at": "2018-10-30T00:19:19.549683Z"
}
```