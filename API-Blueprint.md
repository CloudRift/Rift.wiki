### Get Version
GET http://{{host}}/
```javascript
{
    "version": "v1",
    "build": "0.1.0.201"
}
```

### Create a Job:
**Parameters**

- name
- actions: Contains a list of target objects 
  - targets: List of target uuids
  - parameters (optional): Only required by specific actions

POST http://{{host}}/v1/{{tenant_id}}/jobs
```javascript 
{
  "name": "Soft and then hard reboot db servers",
  "actions":[
    {
      "targets": ["83a57a53-4a50-42e5-acb4-dc301736062a"],
      "type": "nova-soft-reboot"
    },
    {
      "targets": [],
      "type": "service",
      "parameters": {
         "action": "shutdown",
         "service-name": "barbican-api"
      }
    }
    ]
}
```

### Manually set a job to execute:
HEAD http://{{host}}/v1/{{tenant_id}}/jobs/{{job_id}}/execute

**Response**

200 OK



### Get a Job:
GET http://{{host}}/v1/{{tenant_id}}/jobs/{{job_id}}
```javascript
{
  "id": "4dcd8e8f-cdd4-4dc1-8f3c-8242db216388",
  "name": "Soft and then hard reboot db servers",
  "status": "active" # {active | queued | in-progress | error | offline}
  "actions":[
    {
      "id": "2b9f9e3f-0b72-4edc-9c1d-dd643a8a4b2b",
      "targets": ["83a57a53-4a50-42e5-acb4-dc301736062a"],
      "type": "nova-soft-reboot"
    },
    {
      "id": "b9a17baf-c8a4-4050-9030-e10db3d1d0e0",
      "targets": [],
      "type": "nova-hard-reboot"
    }
    ]
  
}
```

### Get all Jobs
GET http://{{host}}/v1/{{tenant_id}}/jobs
```javascript
{
  "jobs":[
    {
      "id": "4dcd8e8f-cdd4-4dc1-8f3c-8242db216388",
      "name": "Sample Job",
      "status": "active"
    },
    {
      "id": "739bd4c4-b0a9-49d6-9997-c814b1f5a9c7",
      "name": "Hard Restart Sample Job",
      "status": "active"
    }
  ]
}
```

### Create Target:
**Parameters**

- type: Valid values ("cloud-server" | "cloud-load-balancer" | etc)
- address: A generic string that is validated by the address_type setting
- address_type: Valid values (ipv4 | ipv6 | hostname | nova_id | nova_name)
- name (optional): A user friendly way of identifying your targets
- authentication: Allows for you to specify various ways of accessing your server

**Request**

POST http://{{host}}/v1/{{tenant_id}}/targets
```javascript
{
    "address": "apache-02.ord.dev",
    "address_type": "nova-name",
    "authentication": {
        "cloud_account": {
            "username": "your_username",
            "token": "your_api_token"
        }
    }
}
```


### Get Target

GET http://{{host}}/v1/{{tenant_id}}/targets/{{target_id}}

**Response**
```javascript
{
    "id": "83a57a53-4a50-42e5-acb4-dc301736062a",
    "address": {
        "ipv4": "",
        "ipv6": ""
    },
    "authentication": {
        "cloud_account": {
            "username": "your_username",
            "token": "your_api_token"
        }
    }
}
```

### Get Targets

GET http://{{host}}/v1/{{tenant_id}}/targets

**Response**
```javascript
{
    "jobs": [
      {
          "id": "83a57a53-4a50-42e5-acb4-dc301736062a",
          "address": {
              "ipv4": "",
              "ipv6": ""
          },
      }
   ]
}
```