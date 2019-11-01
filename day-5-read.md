Heroku works with Node.JS to setup Heroku CLI requires GIT (terminal) if one doesnt have GIT they can get it right here: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

Once Done and app can be prepared for demonstration purposes... to clone a local version of a sample these should be the commands that should be used.

git clone https://github.com/heroku/node-js-getting-started.git
cd node-js-getting-started

after this the git repository will be set up and ready togo with package.json

Now we are ready to deploy by typing

heroku create

note: Heroku generates a random name for your app

git push heroku master and nice the code has been deployed

type heroky ps: scale web=1 to ensure that at least one instance of our code is running

then type heroku open