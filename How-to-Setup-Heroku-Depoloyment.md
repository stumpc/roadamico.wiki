Info taken and adapted from [here](http://www.parsed.io/yeoman-travis-ci-heroku/).

### In Gruntfile.js
There will be something called grunt-buildcontrol.  Edit that to instead point to your heroku repo:
```javascript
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

### In ./travis/after_success.sh
This is where the main deployment logic will be contained.
```bash
git config --global user.email "christian.m.stump@gmail.com"
git config --global user.name "Christian Stump"
echo "Host heroku.com" >> ~/.ssh/config
echo "   StrictHostKeyChecking no" >> ~/.ssh/config
echo "   CheckHostIP no" >> ~/.ssh/config;
echo "   UserKnownHostsFile=/dev/null" >> ~/.ssh/config;
if [[ $TRAVIS_PULL_REQUEST == "false" && $TRAVIS_BRANCH == "development" ]]
  then
    gem install heroku
    echo yes | heroku keys:add
    grunt build
    echo yes | grunt buildcontrol:herokuDev
    heroku keys:remove `cat ~/.ssh/id_rsa.pub | cut -d \  -f 3`
fi

if [[ $TRAVIS_PULL_REQUEST == "false" ]]
  then
    echo $TRAVIS_BRANCH
fi
echo
echo "...done."
```