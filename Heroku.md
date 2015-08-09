Welcome to the no-carrier wiki!

## Installing on Heroku

### Prerequisites

You need:

- [Heroku account](https://id.heroku.com/login)
- Installed [Heroku Toolbelt](https://toolbelt.heroku.com/)
- [GitHub user](https://github.com/signup) with access to repos
- Make a label for no-carrier in needed repos (usually, "awaiting reply")

### Process

```sh
# Make new dir for your app and switch to it
mkdir your-issues-closer-bot
cd your-issues-closer-bot
# Initialize git repo
git init
# Create an app on Heroku. See: heroku create --help
heroku apps:create your-issues-closer-bot
# Add heroku as remote to your git repo
heroku git:remote --app your-issues-closer-bot
# Fetch the latest no-carrier jar
wget https://github.com/twbs/no-carrier/releases/download/v1.0.0/no-carrier.jar
# Make special files to let Heroku know that you need Java 8
echo '<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <version>1.0-SNAPSHOT</version>
  <artifactId>issues-closer-bot</artifactId>
</project>' > pom.xml
echo 'java.runtime.version=1.8' > system.properties
# Set env variables with user credentials (keep it in secret)
heroku config:set GITHUB_USERNAME=your-closer GITHUB_PASSWORD=and-pass
# Make a script to run no-carrier (see Usage section in README: https://github.com/twbs/no-carrier#usage)
echo 'java -jar no-carrier.jar your-org/your-repo "awaiting reply" 14' > cron.daily.sh
chmod +x ./cron.daily.sh
# Add them all to git, push to heroku and pray!
git ci -a 'Yey!'
git push heroku master
# Check your cron script (it should print some data)
heroku run ./cron.daily.sh
# Add scheduler to your app
heroku addons:create scheduler:standard
# And add our script to daily run (after opening in browser you need to put ./cron.daily.sh into form)
heroku addons:open scheduler
```

That's it!