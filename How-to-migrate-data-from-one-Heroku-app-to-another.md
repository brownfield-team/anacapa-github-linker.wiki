This assumes that you've properly configured/logged into your [heroku cli](https://devcenter.heroku.com/articles/heroku-cli).

You can then run the command listed below.

* Note that `DATABASE_URL` should be left *as is*, not replaced.
* However `SOURCE-APP-NAME` and `DESTINATION-APP-NAME` should be replaced with the correct values everywhere they appear.

```
heroku pg:backups:restore `heroku pg:backups:url --app SOURCE-APP-NAME` DATABASE_URL --app DESTINATION-APP-NAME --confirm DESTINATION-APP-NAME
```