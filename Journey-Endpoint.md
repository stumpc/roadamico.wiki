# The Journey Endpoint

The Journey Endpoint (where the REST API is listening for GETs, POSTs, PUTs, etc.) is located at /server/api/journey.

**Functionality is as follows:**

**GET** at /server/api/journey/ will give a list of all journey ID's currently stored in the database.

**GET** at /server/api/journey/:id will give the contents of a specific journey, located in the database by it's ID.

**POST** at /server/api/journey/ will create a new journey and store it in the database.

**PUT** or **PATCH** at /server/api/journey/:id will update a journey, located by it's ID in the database, with the data transmitted.

**DELETE** at /server/api/journey/:id will delete a journey, located by it's ID in the database.