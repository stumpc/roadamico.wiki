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
```ruby
after_success:
  - bash ./travis/after_success.sh
```

### In ./travis/after_success.sh
This is where the main deployment logic will be contained.
```bash
git config --global user.email "<YOUR_EMAIL>"
git config --global user.name "<YOUR_NAME>"
echo "Host heroku.com" >> ~/.ssh/config
echo "   StrictHostKeyChecking no" >> ~/.ssh/config
echo "   CheckHostIP no" >> ~/.ssh/config;
echo "   UserKnownHostsFile=/dev/null" >> ~/.ssh/config;
if [[ $TRAVIS_PULL_REQUEST == "false" && $TRAVIS_BRANCH == "master" ]]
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
That's will cause the master branch, upon successful TravisCI testing, to deploy to your heroku instance.  There's still more work to do on the heroku side of things though.  You can change the "master" string in the if statement to the name of any branch you'd like to use for deployment instead of the master branch.  I have done this in the stumpc/roadamico fork to instead deploy off of the development branch by replacing "master" with "development".

### Herkou
Go to Heroku and look at your account settings, you'll need to obtain your API key.

Add a config variable to your heroku instance: NODE_ENV = production

### Travis CI
Login to travis-ci.org, make sure travis is able to access your repo properly.  After doing so you'll need to add your heroku API key to travis as another environment variable.  

Go to Travis CI > your-repo-name > Settings > Environment Variables and add a variable with key HEROKU_API_KEY and a value of your heroku API key, that you obtained via logging into heroku.

**You are now done!**
