The best way to properly test a change before a production release is to test in an environment as close to production as possible. One way to do this is to clone a production DB with the latest data and use it in the staging environment. The following are steps that can be done to accomplish this in the Housing Bay Area Heroku setup

### Create a cloned version of the production database
1. Login to Heroku and go to the housingbayarea -> hba-0-3-alameda-prod heroku instance
2. Go to the "Resources" tab and click on the "Heroku Postgre" that is "Attached as DATABASE". There might be one that is attached as "HEROKU_POSTGRESQL_<color>" so make sure you select the one called "DATABASE"
![image](https://user-images.githubusercontent.com/42942267/202821502-0a232490-27c6-40de-9c3c-496ad783c088.png)
3. Once in the postgres view click on "Settings" tab and click the button that says "Fork Database..". Make sure the same plan that that DB uses is selected and then click "Fork Database"
![image](https://user-images.githubusercontent.com/42942267/202821917-0ef814a4-8c95-4eca-bc0e-11c40b17329c.png)
4. The provisioning can take a while and the ui doesn't show how far in the provisioning it is so you might want to check in on it sporadically using the heroku cli. Make sure you have the [heroku cli](https://devcenter.heroku.com/articles/heroku-cli) installed locally and run this command: `heroku pg:info --app hba-0-3-alameda-prod`. It will output the status of all postgres DBs associated to that app, the one getting provisioned will have its status/provisioning percentage.

### Attach the DB to stage environment
1. Once the DB is fully provisioned you should be able to click on the link called `Attached as HEROKU_POSTGRES_<color>`. From there there should be a "Manage Attachments" button.

![image](https://user-images.githubusercontent.com/42942267/203090990-05f445df-aa51-464b-8c38-a3799d95f0b2.png)

2. In the drawer you can now attach the database to the stage environment. It will assign a different color to staging.

![image](https://user-images.githubusercontent.com/42942267/203091071-20d1655e-35c0-4d80-9163-540a91bd7207.png)

### Promote the new DB in staging
1. After the above steps you should be able to traverse to the staging app and find the new postgres listed in the resources tab.
![image](https://user-images.githubusercontent.com/42942267/203094284-6338b5b2-4667-47e8-82bf-d4a9b7ae20a4.png)
2. In your local terminal using the [heroku cli](https://devcenter.heroku.com/articles/heroku-cli) you can do the `pg:promote` command. For the below sample replace `<color>` with the appropriate color, in the case of the above screenshot it should be `CHARCOAL`
```
heroku pg:promote HEROKU_POSTGRESQL_<color>_URL --app hba-0-3-alameda-staging
```
3. You will know that it worked if you refresh the page and `DATABASE` is listed in the attachments dropdown
![image](https://user-images.githubusercontent.com/42942267/203094864-2cd671e0-4961-4ea4-87ac-274a6eb953db.png)

### Run migrations - potentially optional
1. If there have been new migrations added that aren't in production yet you will need to run the migrations. If you open up papertrail for staging it will have an error if there are migrations that need to be run.
2. Go to the "More" button on the top right of Heroku and click "Run Console".

![image](https://user-images.githubusercontent.com/42942267/203095976-1c9f6f78-6c36-4b52-9ed5-bf1a94befe46.png)

3. In the Console that opens up run this command: `yarn db:migration:run`. It will output the progress of the migrations so make note that it can fail and will output the errors.
 