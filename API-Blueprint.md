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
- time (optional): ISO8601-like string used to specify a time to activate the job
- actions: Contains a list of target objects 
  - targets: List of target uuids
  - delay (optional): If you wish to set a delay in milliseconds between actions
  - parameters (optional): Only required by specific actions

POST http://{{host}}/v1/{{tenant_id}}/jobs
```javascript 
{
  "name": "Soft and then hard reboot db servers",
  "time": "2013-08-12T21:16Z",
  "actions":[
    {
      "targets": ["83a57a53-4a50-42e5-acb4-dc301736062a"],
      "type": "nova-soft-reboot"
    },
    {
      "targets": [],
      "type": "terminate-service",
      "parameters": {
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
  "name": "Soft and then hard reboot db servers",
  "status": "active" # {active | queued | in-progress | error | offline}
  "time": "2013-08-12T21:16Z",
  "actions":[
    {
      "id": "2b9f9e3f-0b72-4edc-9c1d-dd643a8a4b2b",
      "targets": ["83a57a53-4a50-42e5-acb4-dc301736062a"],
      "type": "nova-soft-reboot"
      "delay": 0
    },
    {
      "id": "b9a17baf-c8a4-4050-9030-e10db3d1d0e0",
      "targets": [],
      "type": "nova-hard-reboot"
      "delay": 0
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
      "time": "2013-08-12T21:16Z",
      "status": "active"
    },
    {
      "id": "739bd4c4-b0a9-49d6-9997-c814b1f5a9c7",
      "name": "Hard Restart Sample Job",
      "time": "2013-08-12T23:16Z",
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
- authentication (Optional. Normally used for ssh connections)
  - type: ("ssh")
  - username
  - key_id: Barbican secret id for a key

**Request**

POST http://{{host}}/v1/{{tenant_id}}/targets
```javascript
{
  "address": "192.168.1.1",
  "address_type": "ipv4",
  "authentication": {
    "type": "ssh",
    "username": "root",
    "key_id": "c534308e-4afa-4ba3-a0e0-4a26c1beb809"
  }
}
```


### Get Target

GET http://{{host}}/v1/{{tenant_id}}/targets/{{target_id}}

**Response**
```javascript
{
  "id": "83a57a53-4a50-42e5-acb4-dc301736062a",
  "address": "192.168.1.1".
  "name": "apache-01.ord.testcluster",
  "authentication": {
    "type": "ssh",
    "username": "root",
    "key_id": "c534308e-4afa-4ba3-a0e0-4a26c1beb809"
   }
}
```