## Requirements

> The following instructions are based on Mac OS X and Homebrew.

* Git (`brew install git`)
* Node.js/NPM (`brew install node`)
* Ruby/Gem (`brew install ruby`)
* Yeoman (`npm install -g yo`)
* Bower (`npm install -g bower`)
* Grunt (`npm install -g grunt-cli`)
* MongoDB (`brew install mongodb`)

## Installation

First clone the repo:

```
git clone https://github.com/roadamico/roadamico.git
cd roadAmico
```

Then, install the deps:

```
npm install
bower install
gem install sass
```

## Running

Requires MongoDB to be running on localhost:

```
mkdir data
mongod --dbpath ./data
```

You can run the application with the `serve` Grunt task:

```
grunt serve
```