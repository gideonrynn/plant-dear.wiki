This repository is connected to Heroku, which is configured to automatically build the application once a merge request to main is successful. Using the sd account.

Current deployments are managed to Heroku via the Heroku CLI. Pre-2022, deployments were handled automatically by the Github-Heroku integration, which deployed the app to Heroku when merges to main were successful. Following the Salesforce-Heroku security breach that originated from Github, the Github integration was disabled. Deployments for this app have been managed using the Heroku CLI and a Github Action.

Note that the Github Action will report when it has successfully completed it's steps, NOT when the application is successfully deployed on Heroku. The application will need to be manually checked to verify that the Heroku side of the deployment was successful.

## Troubleshooting Deployments
To troubleshoot, use the Heroku CLI to view the logs. If this is not already installed on your machine, use the following: https://devcenter.heroku.com/articles/heroku-cli


## Heroku CLI

You can see heroku --help to see a list of commands.
https://devcenter.heroku.com/articles/logging#view-logs-with-the-heroku-cli

To view all error codes, go here:
https://devcenter.heroku.com/articles/error-codes

Heroku Git Notes: https://stackoverflow.com/questions/71892543/heroku-and-github-items-could-not-be-retrieved-internal-server-error

In the command line, navigate to the main branch. You may run the following to see the most recent logs for your app.

heroku logs --app --plant-dear

If the Github connection is not working for deployments, you can utilize the Heroku CLI to accomplish the same thing. 
https://stackoverflow.com/questions/71892543/heroku-and-github-items-could-not-be-retrieved-internal-server-error

Perform login with the heroku login command (for scd)

``
$ heroku login
``

You will be prompted with your default browser window for completing the login at the Heroku portal.

From the local repository's root directory, enter these commands:

``
$ git pull origin
``

This pulls your repo from GitHub, assuming that origin is your GitHub remote repo. Change this depending on your local setup. This will make sure all changes committed to GitHub are in your local git repo.

``
$ git checkout branch-to-deploy
``

This will checkout the branch you wish to deploy, for example master or main. You don't strictly need to do this if you are already working on this branch locally.

``
$ heroku git:remote -a plant-dear
``

This will create the heroku remote in your local repo for the app you wish to deploy to.

``
$ git push heroku branch-to-deploy (in this case, main)
``

This pushes the local branch to the Heroku app's git repository. You can change heroku depending on what you do in step 3. You can also use a different branch here if you are not deploying from main locally. The last part always needs to be main or master, as Heroku will only start builds for pushes to the main or master branch.