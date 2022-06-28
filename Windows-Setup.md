# Installing RVM


Instructions say to use gpg2, but plain gpg seems to be already installed on WSL.


```
gpg --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
```
Next Command:
```
command curl -sSL https://rvm.io/pkuczynski.asc | gpg --import -
\curl -sSL https://get.rvm.io | bash -s stable
source ~/.rvm/scripts/rvm
```


Then:
* If you've already cloned the directory with the repo, find the directory where the source repository has been cloned, 
  and cd into the directory. 
* Otherwise, use `cd` to your home directory for WSL and then do: 
  ```
  git clone git@github.com:brownfield-team/anacapa-github-linker.git
  ```
  Then `cd anacapa-github-linker`



You should see a message like this:


```
rvm install ruby-2.7.3
```
Next, use: 
```
gem install bundler
```
Followed by: 
``` 
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```
Next, install yarn:
```
curl -o- -L https://yarnpkg.com/install.sh | bash
```
Followed by installing rails:
```
sudo apt-get install libpq-dev
gem install pg -v '1.2.3' --source 'https://rubygems.org/'
bundle install
```
And installing postgress:
```
sudo apt-get install postgresql
```

It it is successful, you should see a line of output like this:

```
Success! You can now start the database server using:
   [there will be some command here]
```

It may vary from system to system.  Here are a few examples:

* Example 1: `pg_ctlcluster 12 main start`
* Example 2: `usr/lib/postgresql/10/bin/pg_ctl -D /var/lib/postgresql/10/main -l logfile start`

Copy this command and save it somewhere, but don't type it in yet.  We may need to do a few other things first.

```
sudo service postgresql start
sudo su - postgres
```

Then, type the following command, substituting your linux username in place of `YOURUSERNAME`

```
createuser --superuser YOURUSERNAME
```

Then, try the command to start the database server.


Finally:
```
yarn install
```
Temporary Link Drop, left off here debugging postgres issues:
```
https://stackoverflow.com/questions/55038942/fatal-password-authentication-failed-for-user-postgres-postgresql-11-with-pg

```
![image](https://user-images.githubusercontent.com/55995655/176059413-27605851-facb-4371-be81-ccea35af649b.png)
