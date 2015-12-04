# FAQ

__I've updated my new Journey, but my changes are not saved occasionally. What is going on?__

Occasionally when saving or updating a new Journey, the Post or Put request will not register for the Destination list and sometimes rarely for the main article itself. 

__There used to be a lot more links to places and lists. Where did they go?__

Do to some unforeseen circumstances, RoadAmico has had to go through some last minute changes. The data that you used to see is still available and if you look through the [Design Manual](https://github.com/stumpc/roadamico/wiki/Design-Document) you will be able to find out how to go about this.  

__I've found Lists and Places but I'm being redirected. What is going on?__

There are a couple of Authorization errors that the development team is trying to fix. These errors are also occasionally due to timeout errors. Please bear with us as we attempt to resolve this issue.

__What is the architecture of RoadAmico?__

[Diagram of the Architecture](https://coggle.it/diagram/VfdvWNvMAehejjwu)

## Users

#### Traveler

A traveler is someone looking to have a unique journey that has been molded to their specific interests.

The traveler will access the main page of the website and click the button that corresponds with being a traveler.

The traveler would be presented with a map.
The traveler would pick the starting point of the journey.
Additional options for specfic interests would be present. a. How would we do this, exactly? We could end up with some very obscure interests that might not be available. b. This be a potential place for an error to occur if the criteria is not met.
After the user narrows down their interests via the options presented, the map reflects the locations of places that can meet those interests.
The user is asked to checkout, or pay.

#### Student

The student studying abroad would be very similar to that of the traveler.

The student would follow the same links as the traveler.
The student would be presented with options that were aimed at their field of study once said area had been given by the student on the website.
The student would also have an extra option to check out their classmates and see what other journeys they are going on.
The students can also have suggestions given to them by their professors or peers as well.

## Curators

A curator is a cultural expert with access to unique experiences and knowledge that would enrich a vacationers tourist experience beyond a conventional tour guide.

The curator will access the main page of the website and click the button that corresponds with their background.

Two more buttons asking which level curator they are applying for should come next ((Amico@Curator (button) or (Maestro@Curator (button))
An application will be filled out by the potential curator.
A place in which a resume can be attached should be provided.
The curator will also be allowed to submit a sample journey/playlist.

## Administrator

### Heroku

[Heroku Setup](https://github.com/stumpc/roadamico/wiki/How-to-Setup-Heroku-Depoloyment)