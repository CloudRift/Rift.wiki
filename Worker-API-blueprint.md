### Get Version
GET http://{worker_address}/

**Response:**
```javascript
{
    "version": "0.1",
    "build": "201"
}
```


### Get Available Worker Actions
GET http://{worker_address}/actions

**Response:**
```javascript
{
    "available_actions": [
        "nova-soft-reboot",
        "nova-hard-reboot",
        "nova-terminate"
     ]
}
```