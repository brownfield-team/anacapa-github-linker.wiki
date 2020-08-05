When testing with webhooks, one challenge is that you webhooks need to have a 
publicly available web address to send their replies back to.

Of course, if your server is running on localhost, that won't work.  For example:

```
POST https://api.github.com/orgs/ucsb-cs48-s20/hooks: 422 - Validation Failed
Error summary:
  resource: Hook
  code: custom
  message: Sorry, the URL host localhost is not supported because it isn't reachable over the public Internet // See: https://docs.github.com/rest/reference/orgs#create-an-organization-webhook
   (0.2ms)  COMMIT
Redirected to http://localhost:3000/courses/1
Completed 302 Found in 1057ms (ActiveRecord: 4.8ms)
```

So, one solution *might* be ngrok.  As yet, that's untested, but it's a candidate.  That way you don't have to keep
deploying on an Heroku instance to test webhook functionality.

The idea with ngrok is that you first create an account at [ngrok.com](https://ngrok.com/) (you can use GitHub as your login).  Then you can register a localhost server "as if" it's on the public internet.


