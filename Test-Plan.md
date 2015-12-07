# Test Plan

## Testing the Journey Front-End
* You should be able to move the google map pane that is shown when loading up an old journey, or creating a new one.
* When putting new text or images into the editor on a journey creation or edit page, there should be a live or near-live updating view below the editor, showing the result of what is in the editor.
* Adding a new Destination should put it into the sidebar, and the order of the sidebar should be able to be edited by dragging around the items.
* Clicking on "Final View" in either a journey creation or editing page should remove the editor and sidebar from view, showing your what a traveller would see upon looking at the journey that is currently being made.

## New Journey Endpoint
Documentation on the new journey endpoint can be located [here.](https://github.com/stumpc/roadamico/wiki/Important-Journey-Endpoints-Documentation)

Testing the journey endpoint is as simple as creating a new journey via the demo, then seeing if you can now see it on the list of journeys.  Make sure to include destinations and some example text/images in the main editor as well.  If you see it, then you've passed in journey creation.

The next thing to test is updating a currently existing journey.  Click on any already created journey and edit the text and images in the main editor, also add some destinations.  Then click "save journey".  Open the journey back up again, and if it shows the edits you made, then journey updating works properly as well.

Please see the documentation about the journey endpoint and the documentation below regarding setting up automated testing of the journey endpoint.

Everything below taken from the original testing documentation found [here](https://github.com/camman3d/RoadAmico/wiki/Test-Cases-and-Testing), and reproduced below for convenience:

## Running Test Cases

You can run all the test cases with the command:

```
grunt test
```

You can run just the server- or client- side tests with:

```
grunt test:server
grunt test:client
```

## Developing Test Cases

### Server-side tests

Server-side tests use [mocha.js](http://mochajs.org/).

To access an endpoint, use **supertest**.

```javascript
var request = require('supertest');
var should = require('should');
var app = require('../../app');

describe('Group API', function () {
  it('should return a list of groups', function (done) {
    request(app)
      .get('/api/groups')
      .expect(200)
      .expect('Content-Type', /json/)
      .end(function(err, res) {
        if (err) return done(err);
        res.body.should.be.instanceof(Array);
        done();
      });
  });
});
```

To test authenticated endpoints, you set the authorization header using the auth service:

```javascript
var request = require('supertest');
var should = require('should');
var app = require('../../app');
var auth = require('../../auth/auth.service');

describe('Group API', function () {
  it('should get a list of things', function (done) {
    request(app)
      .get('/api/groups/unapproved')
      .set('Authorization', 'Bearer ' + auth.signToken(user))
      .expect(200)
      .end(function(err, res) {
        if (err) return done(err);
        // TODO: Do test
        done();
      });
  });
});
```

### Client-side test

Client-side tests are tests of Angular components. They are driven by [Karma](http://karma-runner.github.io/0.12/index.html).
