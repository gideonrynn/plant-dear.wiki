This repository is connected to Heroku, which is configured to automatically build the application once a merge request to main is successful. Using the sd account.

To troubleshoot, use the Heroku CLI to view the logs. If this is not already installed on your machine, use the following: https://devcenter.heroku.com/articles/heroku-cli

You can see heroku --help to see a list of commands.
https://devcenter.heroku.com/articles/logging#view-logs-with-the-heroku-cli

To view all error codes, go here:
https://devcenter.heroku.com/articles/error-codes

In the command line, navigate to the main branch. You may run the following to see the most recent logs for your app.

heroku logs --app --plant-dear

If the Github connection is not working for deployments, you can utilize the Heroku CLI to accomplish the same thing. 
https://stackoverflow.com/questions/71892543/heroku-and-github-items-could-not-be-retrieved-internal-server-error