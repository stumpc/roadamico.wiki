# Design Document

## Architecture

[Diagram of the Architecture](https://coggle.it/diagram/VfdvWNvMAehejjwu)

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

[Journey API Examples Responses and Data Models](https://github.com/stumpc/roadamico/wiki/Important-Journey-Endpoints-Documentation)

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


# User Manual

Here I will briefly take you through using the RoadAmico application as it stands right now. I will add some footnotes as well to comment possible issues that might occur as you navigate your way through the application.

## Getting Started

Starting off I'm assuming you have done at least one of the two things so far below. Please do so now if you haven't already. The first option will most likely yield the most recent code and changes that have been made, but you will have to go through the manual setup on your own. The second option is easiest as of right now but might it not be completely up to date.

1. Cloned the most recent version of the application from the appropriate repository located [here](https://github.com/stumpc/roadamico) and are currently running a local instance on your machine.
2. Have gone to the most recently pushed version located at our development site [here](http://ra-dev.herokuapp.com/)

## Landing Page

Currently there are two separate places of that new users can start at. New users will be brought directly to the current home page. However, there is also [a landing page specifically for Curators that RoadAmico may be trying to reach out to.](http://ra-dev.herokuapp.com/curators). RoadAmico will ideally utilize these two separate home pages in the future to appropriately adhere to either the _normal users_ or _content creators_. Currently there is little difference in the pages, but as the site grows and it gets closer to launch, these pages will likely be constantly populated with a lot of information pertaining to new interesting journeys or places to visit.

## Step by Step
* [**Landing Page:**](http://ra-dev.herokuapp.com/) This page will be what everyone hits first. It shows basic information about the team and the product.
* Click on the **"Get Involved"** button in the middle of the page. You should be brought [here](http://ra-dev.herokuapp.com/curators). This is the "Curator's Landing Page." This page shows information that should be important to the content creators. It tells them what to expect and how to get started.
* Click on the **"Check the Blog"** button in the middle of the page. You should be brought [here](http://blog.roadamico.com/). This is the current team blog. Look around as much as you like and read some of the entries created by the other team members! Great, now that you're done press the **"back button"**
* Back on the "Curator Landing Page." Click on the **"Be a Curator"** button in the middle of the page. You should be brought [here](http://ra-dev.herokuapp.com/signup). This is the sign up page where you can create a new account with RoadAmico! Please create a new account! Once you've created a new account, you will be brought to a new landing page for new users. There is likely not a lot going on at the moment.

> As of right now the page is most likely empty and you will have to instead find your way back to the home page or instead click on [this link here.](http://ra-dev.herokuapp.com)

* Hopefully you are back to the homepage. As of right now there is likely no clear way to reach the page for lists. This is due to some separate complications not involving anything on the technical side. So instead please [use this link](http://ra-dev.herokuapp.com/lists) to see a view of all the lists. There are likely no current Lists that have been made are the dev environment or your localhost version. Feel free to click on the "[**Create a New List](http://ra-dev.herokuapp.com/lists/create)**" button to create a couple yourself.

> There is a small chance you will experience some Authentication issues. You will know this has occurred if you are redirected to the home page at any point or if none of your Lists show up. This is normally due to some timeout issues that have been difficult to remedy.

* Now that you've done that please make your way to [this page.](http://ra-dev.herokuapp.com/places) This is a list of all the places currently within the application. There is no visible link to this page either (for the same reasons as the Lists pages above). Feel free to create new places that you might want other people to know about!

> Note: Errors found navigating Lists are also found here.

* Now that you've gone through that make your way once again to the home page (I'm sorry about the poor UX). Now that you're on the homepage please click the big "**Journey Creation Demo**" page. This page should send you to a page that shows the current list of all created journeys. If you are not seeing that please head to [this link here](http://ra-dev.herokuapp.com/journey). This is a list of all current Journey's that have been made (Likely few at this point). Now click on the "**Create a New Journey**" button and throw in some pictures, some text, a title, and some new destinations! Save the list once your done and you will see it populated in the list on the Journey's List page that you came from. You will also be able to alter the Journey after creating one as well. Simply click on a Journey and click "**Update**" instead of save and you will update the old version of the page. If you click Save it will generate a new page.

> Note: Once again, there will be possible errors that have proven very difficult to remedy. Occasionally when saving or updating a new Journey, the Post or Put request will not register for the Destination list and sometimes rarely for the main article itself.

## Final Notes

Feel free to roam around the site and play with things. I have left a handful of the current sites functionality out for various reasons but the guide above goes over the meat of the product and once you've managed to understand everything you've played with so far you should understand the majority of the product.

Cheers
