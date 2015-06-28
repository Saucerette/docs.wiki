* Clients publish contact events to the queue
* Event store is subscribed to contact events and persists them
* To generate a contact: 
  * GET all the events for a contact id **http://event-store/events?id=abcd**
  * POST the array of events to the contact service **http://contact-service/contact/**
  * The contact service responds with a contact object

This structure isolates the contact service from the source of the events. It just deals with a json array of event objects.

Use this glue script to do this

    GET http://eventstore/events?id=my-id | POST http://contact/contact/my-id

Add a render service instance to the mix to render json into HTML for example