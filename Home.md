Initial structure is for events published into a rabbitmq instance to be stored in mongo. Events can be retrieved using event.data.id key and then used to generate the current state of an entity.

Event format

{ 
  "name" : "thing.created"
  "timestamp": "unix timestamp when it happened"
  "data" : {
    "id" : "entity id",
    "field-1":"a",
    "field-2":"b"
  }
}