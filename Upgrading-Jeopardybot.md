JeopardyBot is frequently updated with new features and bug fixes, so you're probably going to want to update your bot at some point. Hopefully 

## Heroku

This section will be coming soon. We're working on integrating the DB migration process to allow Heroku to automatically perform the migrations on a fresh pull.

## Linux

You'll want to pull the latest code from the repo. First, `cd` into the directory you cloned the repo into, and run the following code.

```bash
git pull origin master
npm install
```

This will pull the latest code and install all new dependencies. This will also re-build all of the required assets.

There's a chance that the database has changed since you set up your bot, so you should run the migrate script, which will automatically bring your database up to date. Run the following command, replacing the `MONGO_URL` environment variable with the correct url of your mongodb.

```bash
MONGO_URL="mongodb://localhost/jeopardy" npm run migrate
```

You can now restart the node process as your normally would.
