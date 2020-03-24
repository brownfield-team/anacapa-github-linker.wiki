This assumes that you've properly configured/logged into your [heroku cli](https://devcenter.heroku.com/articles/heroku-cli).

You can then run the following command:

```
heroku pg:backups:restore `heroku pg:backups:url --app SOURCE-APP-NAME` DATABASE_URL --app DESTINATION-APP-NAME --confirm DESTINATION-APP-NAME
```