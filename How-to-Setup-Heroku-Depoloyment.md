Info taken and adapted from [here](http://www.parsed.io/yeoman-travis-ci-heroku/).

### In gruntfile.js
There will be something called grunt-buildcontrol.  Edit that to instead point to your heroku repo:
`    heroku: {  `
        `    options: {  `
          `    remote: 'git@heroku.com:road-amico.git',  `
          `    branch: 'master'  `
        `    }  `
      `    },  `
