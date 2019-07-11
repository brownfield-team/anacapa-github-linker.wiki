Some notes from AF Hack Day 2019

* Getting started with React: <https://facebook.github.io/create-react-app/docs/getting-started>

```
npx create-react-app users
```

Put `webpacker` in the Gemfile


```
rails webpacker:install
```


```
rails webpacker:install:react
```



```
npm run build
```


Getting GitHub developer credentials

Visit your GitHub profile > Settings > Developer Tools > New App
  * The app name can be whatever your heart desires.
  * Homepage URL: http://localhost:3000
  * User authorization callback URL: http://localhost:3000/users/auth/github/callback
  * User permissions > Emails: set to read-only
  * Where can this app be installed? Only on this account for development (Unsure 100%)