# Journey Endpoints, Documentation, and Example Requests

The Journey Endpoint (where the REST API is listening for GETs, POSTs, PUTs, etc.) is located at /server/api/journey.

**Functionality is as follows:**

***

**GET** /api/journey/

Gives a list of all journey objects currently stored in the database.

_Example:_ /api/journey/

```
[
  {
    _id: "5653927b7529c4c778ea3f15"
    name: "Chapel Hill"
    html: " <h1>Chapel Hill</h1> <br> <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p> <img src="HTTP://36.MEDIA.TUMBLR.COM/0BB9B220B0E21BABF207AC2DB1008217/TUMBLR_NWRI8MYHG71UGH5STO1_1280.JPG" class="cent"> <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p> <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p> <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p> <img src="HTTPS://FARM6.STATICFLICKR.COM/5814/22170407055_1F82217A70_O.JPG" class="cent"> <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p> <p>We even have some extra stuff here!</p> "
    destinations: [0]
  },
  {
    _id: "565396a64fbf056c7933a400"
    name: "Chapel 2"
    html: " <h1>Chapel Hill</h1> <p>We even have stuff here!</p> "
    destinations: [0]
  },
  {
    _id: "565397034fbf056c7933a401"
    name: "Chapel 3"
    html: "<h1>This is a test</h1><p><br/></p>"
    destinations: [0]
  }
]
```

***

**GET** /api/journey/:id 

Gives the contents of a specific journey. Each journey is referenced by it's unique id

_Example:_ /api/journey/565913135f801db799b0b2a6

```
{
  _id: "565913135f801db799b0b2a6"
  name: "Chapel hill"
  html: "<h1>This is a body of a journey. It will have images and links all with HTML markup</h1>"
  destinations: [4]
    0:  "destination 1"
    1:  "destination 2"
    2:  "destination 3"
    3:  "destination 4"
}
```

***

**POST** /api/journey/ 

Creates a new journey and stores it in the database.

_Example:_

Model:
```
{
  name: String,
  html: String,
  destinations: [String]
}
```

***

**PUT** /api/journey/:id 

Updates a journey, located by it's ID in the database, with the data transmitted.

_Example:_

Model:
```
{
  name: String,
  html: String,
  destinations: [ ]
}
```

The destinations field is an array in MongoDB, understood to be an array of objects.

***

**DELETE** /api/journey/:id 

Deletes a journey, located by it's ID in the database.

_Example:_ Http status code: 204

***