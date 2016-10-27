**Currently completed:**

**CreateCarpool** - From android client, user is able to create a new carpool with a start location, time, date, rate, and destination. From Swoop-Core(backend), a carpool gets created with the attributes entered by the user and it is stored into DynamoDB for that user (identified by the userId) along with a date to note the date of the carpool created. 

**DeleteCarpool** - From Swoop-Core, deleting a carpool from a user is possible in the backend. Unit Tests are done for this.

**RetrieveCarpoolByUserId** - From Swoop-Core, retrieving all carpool that belong to a user is possible. Unit Tests are done done this.

**UpdateCarpool** - from Swoop-Core, updating a carpool's information is possible. Unit Test is done for this by creating a Carpool object, updating and is returned with an Item with the updated values which are essentially the same values we used to create the Carpool Object.