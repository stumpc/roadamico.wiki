# Design Document
## Architecture
RoadAmico is a MEAN-stack web application.  MEAN stands for Mongo, Express, Angular, and Node.  This means that RoadAmico is a full-stack javascript application that runs in conjunction with a Mongo database.  Components are as such:  
* Mongo: the database that stores all persisted data.  This application uses the database to store any data, and does not write directly to the server's filesystem.
* Express: a lightweight Node middleware to handle routing, creating APIs, and the like.
* Angular: this powers the entire client-side (front-end) of the application.
* Node: this powers the entire server-side (back-end) of the application.

## Decomposition
### Modules
Angular speaks via the APIs defined by Express to the Node server.  It does this via a REST API (so HTTP GETs, PUTs, POSTs, and the like).  The Node server then receives these HTTP requests and handles further server-side logic.  This mostly involves communication with the Mongo Database, either looking up info that might be contained inside of it, saving information into it, updating information that's already inside of it, or deleting information contained in the database.

### Data
In this project, users create HTML pages via a WYSIWYG editor and save them into the server's database.  These HTML pages can then be retrieved by either themselves or other users via the REST API that exists on the server.

## Detailed Definitions
### Modules
The major modules for this project are the journey front-end and back-end modules.

**Front-end:** 
The journey front-end module is made of two components.  The first is the ability to see and view journeys at <url>/journey, the second is the ability to edit and create journeys at <url>/journey/create.  The first is relatively simple, it queries the database for all available journeys stored within via using an HTTP GET method to /server/api/journey.  It then displays the results.  Viewing a specific journey is done by requesting it's ID from the database by using a HTTP GET method to /server/api/journey/:id.

Creating a new journey is done by having the user create an HTML page from the WYSIWYG editor, and then posting that information to the server using an HTTP POST method to /server/api/journey.  Updating a page is done by using a HTTP PUT method to /server/api/journey/:id.

**Back-end:** 
The journey back-end is a REST API powered by Express and Node.  This REST API allows the server to listen for HTTP GET, POST, PUT, and DELETE.  Detailed info on how the Journey endpoint works is [here](https://github.com/stumpc/roadamico/wiki/Journey-Endpoint).

### Data
The Journey data stored within the database is a JSON structured as follows:
* The id is given to the item when it is added to the database by the database software itself.
* The name of the journey in string format
* The Destinations in the journey in string format
* The HTML of the journey in string format