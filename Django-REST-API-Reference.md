## GET /api/v1/users 

### Resource
```
GET /api/v1/users
```

| Field | Type | Description |
| :-------- | :--------: | --------------- |
| user_name | charField  | user identifier |
| email     | emailField | user email associated to account |
| f_name    | charField  | user's first name |
| l_name    | charField  | users' last name |
| password  | charField  | user created password |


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
| tickets_avail | PositiveSmallIntegerField | number of posted tickets left |

# Response

## User
```
{
    "uid": 1,
    "last_login": null,
    "is_superuser": false,
    "email": "test@example.com",
    "user_name": "test_user",
    "f_name": "",
    "l_name": "",
    "is_active": true,
    "created_at": "2018-10-30T00:02:01.929241Z",
    "groups": [],
    "user_permissions": []
}
```

## Ticket
```
{
    "tid": 1,
    "ticket_event": "Slander",
    "ticket_price": 57.5,
    "created_at": "2018-10-30T00:11:48.332613Z",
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