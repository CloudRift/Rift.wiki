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
  "id": "80ca27da-1ba7-425c-8bca-5494d0999fc6",
  "actions":[
    {
      "targets": ["83a57a53-4a50-42e5-acb4-dc301736062a"],
      "type": "nova-soft-reboot"
    },
    {
      "targets": [],
      "type": "remote-command",
      "parameters": {
         "command": "sudo service barbican-api restart"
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

- type: Valid values ("ssh", "cloud-server" | "cloud-load-balancer" | etc)
- name (optional): A user friendly way of identifying your targets
- address: The address to connect to the target. Valid sub-attributes (ip | hostname | nova).
- authentication: Allows for you to specify various ways of accessing your server
 - _Eventually, it would be good to integration Barbican for key management of auth credentials._

**Request**

POST http://{{host}}/v1/{{tenant_id}}/targets
```javascript
{
    "name": "Apache node 2",
    "type": "cloud-server",
    "address": {
        "nova": {
            "name": "apache-02.ord.dev",
            "region": "DFW"
         }
    },
    "authentication": {
        "rackspace": {
            "username": "your_username",
            "api_key": "your_api_key"
        }
    }
}
```

**Supported Address Types**

IP
```javascript
"address": {
    "ip": {
        "address": "10.0.0.1",
        "port": 21
    }
}
```
Hostname
```javascript
"address": {
    "hostname": {
        "address": "blarg.com",
        "port": 21
    }
}
```
Nova
```javascript
"address": {
    "nova": {
        "name": "apache-02.ord.dev",
        "region": "DFW"
    }
}
```

**Supported Authentication Methods**

Rackspace
```javascript
"rackspace" : {
    "username": "your_username",
    "api_key": "your_api_key"
}
```

SSH (key-based)
```javascript
"ssh": {
    "username": "your_ssh_username",
    "private_key": "-----BEGIN RSA PRIVATE KEY-----\nProc-Type: 4,ENCRYPTED...",
    "private_key_password": "your_key_password"
}
```

SSH (password)
```javascript
"ssh": {
    "username": "your_ssh_username",
    "password": "your_ssh_password"
}
```

### Get Target

GET http://{{host}}/v1/{{tenant_id}}/targets/{{target_id}}

**Response**
```javascript
{
    "id": "83a57a53-4a50-42e5-acb4-dc301736062a",
    "address": {
        "ip": {
            "address": "10.0.0.1",
            "port": 21
        }
    },
    "authentication": {
        "rackspace": {
            "username": "your_username",
            "api_key": "your_api_key"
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
              "ip": {
                  "address": "10.0.0.1",
                  "port": 21
             }
          },
      }
   ]
}
```