The best way to properly test a change before a production release is to test in an environment as close to production as possible. One way to do this is to clone a production DB with the latest data and use it in the staging environment. The following are steps that can be done to accomplish this in the Housing Bay Area Heroku setup

### Create a cloned version of the production database
1. Login to Heroku and go to the housingbayarea -> hba-0-3-alameda-prod heroku instance
2. Go to the "Resources" tab and click on the "Heroku Postgre" that is "Attached as DATABASE". There might be one that is attached as "HEROKU_POSTGRESQL_<color>" so make sure you select the one called "DATABASE"
![image](https://user-images.githubusercontent.com/42942267/202821502-0a232490-27c6-40de-9c3c-496ad783c088.png)
3. Once in the postgres view click on "Settings" tab and click the button that says "Fork Database..". Make sure the same plan that that DB uses is selected and then click "Fork Database"
![image](https://user-images.githubusercontent.com/42942267/202821917-0ef814a4-8c95-4eca-bc0e-11c40b17329c.png)
4. The provisioning can take a while and the ui doesn't show how far in the provisioning it is so you might want to check in on it sporadically using the heroku cli. Make sure you have the [heroku cli](https://devcenter.heroku.com/articles/heroku-cli) installed locally and run this command: `heroku pg:info --app hba-0-3-alameda-prod`. It will output the status of all postgres DBs associated to that app, the one getting provisioned will have it's status/provisioning percentage.

### Attach the DB to stage environment
TODO: add details

### Promote the new DB and run migrations
TODO: add details