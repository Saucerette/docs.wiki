Initial structure is for events published into a rabbitmq instance to be stored in mongo. 

Events can be retrieved using **event.data.id** key and then used to generate the current state of an entity.

Event format

    { 
      "name" : "namespace.thing.created"
      "timestamp": "unix timestamp when it happened",
      "content-type": "vnd.name.event-v1+json"
      "data" : {
        "id" : "entity id",
        "field-1":"a",
        "field-2":"b"
       }
    }

**name** needs to be unique in the system

**content-type** indicates both version of the data and its type, having a version allows for future changes to the data payload to be released

**timestamp** allows for events to be delivered in any order