* Clients publish events to update the store.
* To generate a contact GET all the events for a contact id
* POST the array of events to the contact service
* contact service responds with a contact object

This structure isolates the contact service from the source of the events. It just deals with a json array of event objects.