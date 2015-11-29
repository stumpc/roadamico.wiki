Info taken and adapted from [here](http://www.parsed.io/yeoman-travis-ci-heroku/).

### In Gruntfile.js
There will be something called grunt-buildcontrol.  Edit that to instead point to your heroku repo:
```
heroku: {
        options: {
          remote: 'git@heroku.com:<YOUR-HERKOU-APP-NAME>.git',
          branch: 'master'
        }
      },
```

### In travis.yml 
This file just needs to be changed to, upon success, run a bash file.  You can change this bash file's name and location to suit your needs, although I can't think of a good reason to do so.
```
after_success:
  - bash ./travis/after_success.sh
```