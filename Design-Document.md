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
**Front-end***
The journey front-end module is made of two components.  The first is the ability to see and view journeys at <url>/journey, the second is the ability to edit and create journeys at <url>/journey/create