The main goals are to
* create a slack integration app
* retrieve and expose slack app secrets to the deployed application in Heroku


1. Go here and create a slack app https://api.slack.com/apps
2. Once created, the 3 primary credentials we need to expose are the client id, the client secret, and the signing secret. All should be exposed in the format `SLACK_*` (for example, `SLACK_CLIENT_ID`).
3. Configure callback urls under Features > OAuth & Permissions > Redirect URLs to point to `https://production.com/slack/auth/callback`
4. Create the commands under Features > Slash Commands. As of writing this, the only command is `/whois @name`, which retrieves the information about the student.