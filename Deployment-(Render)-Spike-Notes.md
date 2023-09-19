We need a host server to host the website and store the database so that our application is accessible via the internet. 

Render offers free cloud application hosting for developers and provides free (for the time period we need) TLS certificates, DDoS protection and auto deploy from Git. It is compatible with Rails and has PostgreSQL for managing databases which is what we need for our app.

Discussion points:

It would be useful for us all to have access to the Render account, however it looks like its easy to link to GitHub then use the repository. Therefore I would recommend the account is linked to the Acedit repository owner (Nayan). 

We need to integrate with the tool that runs the tests and provides continuous integration. Render connects with GitHub to deploy apps and websites automatically on every push to the project. Therefore I would suggest investigating if the testing tool can automatically push the code if it passes the tests to a deployment branch of the repo on Github. This would give continuous deployment. 

Suggested Tickets:

These might be good to have these tickets assigned to the same person/people and potentially paired, each step seems simple but I imagine there could be some trouble-shooting. 

The steps are taken from this link which is very useful - https://render.com/docs/deploy-rails
I have excluded steps in the instructions that are already correct in the code.

1. Set-up Render account linked to Github (1)

2. Create New PostgreSQL database on render. Note that in the database.yml file the production database details are listed which should be used (database name: pgapp_production, username: pgap) once created render gives you a password but I do not believe this needs to be added to the yml file or elsewhere. The internal database URL which is generated when you make the database will be needed to link the web service to the database. (2) 

3. Go Production ready: follow steps in link to update config/database.yml, config/puma.rb and config/environments/production.rb (1)

4. Create Build Script in repo bin/render-build.sh see link for details(1)

5. Deploy to Render, I recommend manually but it’s up to you, use instructions in the link. Create New Web Service to deploy git repository buy linking to Github, select Ruby for the runtime and set properties/env variables as in link. The internal database URL will be needed (2)

Note - the number in brackets is the estimated story points.
