# Purpose/Backbground

## Original Purpose: link course roster with organization

The original purpose of the anacapa-github-linker was to solve one problem, and one problem only:
* Getting the students on a course roster enrolled in a GitHub organization efficiently, reliably, and securely.

The intent was to be sure that all the students on the course roster could get enrolled, and *only* the students on that roster.  

At the time, GitHub classroom offered a way to get students into an organization, but it lacked two crucial features:
* The ability to restrict the ability to enroll *only* to students on the course roster
* The ability to connect a GitHub username to a specific course roster student.

The capability above remains the core feature of the product, and 80% of the instructors that use the product *only* use these features.

## BP-Pro: Brownfield Dashboard

As part of the NSF grant [Exploring Brownfield Programming Assignments](https://brownfield-team.github.io/) we proposed a "Brownfield Dashboard", or BP-Pro for short.   We have used the anacapa-github-linker as a platform on which to prototype and build features of the BP-Pro tool.  

To date, we have built features only to support:
* a limited number of instructors convenience functions (mainly for creating repos at scale)
* a limited number of researcher facing functions.

 We propose to start building features to support students, and some additional features for instructors for assessment (formative and summative)

# Formative and Summative Assessment

* Formative Assessment "informs" students about their learning progress.  It is primarily for feedback, rather than for "grades".  If it is incorporated into grades at all, it's usually "low stakes", i.e. small percentage of the grade.  Purely formative assessment is not for grading at all, but only for feedback.
* Summative Assessment is a "summary of what was learned".  It is typically something happens near the end of a unit, and is "high stakes" in terms of the final course grade.  

# Overall Architecture

Originally, this was a pure Ruby on Rails app.   

At a later stage, we began converting it, slowly, to use React for certain portions of the user interface, using the ['React on Rails'](https://github.com/shakacode/react_on_rails) gem (in Ruby, a _gem_ is a software module that can be used as a _dependency_, i.e. a third-party software package incorporated into the build.)

For any given page in the app, before you can make changes to it, you need to determine how the page is rendered:

* Old style _Embedded Ruby_ template files, i.e. an `.erb` file.
* A React component i.e. a `.jsx` file.

There may also be cases where there is hybrid of the two.

In the next section, we'll describe how you can investigate his for a given page, so you know where to start modifying code.

# Does this page come from an `.erb` or a `.jsx`?

First lets look at the difference:

## Intro to Embedded Ruby: `.erb` files

In a "classic" pure Ruby on Rails app (i.e. one that doesn't use a separate frontend framework such as React, Angular, etc.), the frontend is provided by `.erb` files found under the directory [`app/views`](https://github.com/brownfield-team/anacapa-github-linker/tree/master/app/views).

Here are some examples of the syntax you'll find in an `.erb` file.  Notice a few things:
* The default language of the file is HTML
* You can escape into a ruby expression with the syntax `<%= expression %>`; this will evaluate the ruby expression, and put the result in the rendered page.  In this case `@course` is an instance variable for a course object, and `.name` is a field (data member) in that object.

```erb
<p>
  <strong>Name:</strong>
  <%= @course.name %>
</p>
```

You can also find ruby executable code inside ` <% code %>` tags, typically for conditionals (if/else) or loops.   

Here is an example of a conditional.

```erb
   <% if !student.username.nil? and !student.username.empty? %>
     <td><a href="https://github.com/<%= student.username %>"><%= student.username %></td>
   <% else %>
     <td></td>
   <% end %>
```

Here is an example of a loop; loops are often expressed in a "functional programming" style in Ruby.  The first line also shows how to put a comment in Embedded ruby syntax, with `<%# comment %>`.   In this case, the variable `flash` is a list of messages, each of which has a method or field called `name` and `msg`.  The `|name, msg|` syntax pulls those members from each instance of the objects in the list `flash`, and makes them available to the body of the loop.   For each member of the array, we get a `<div>` element containing a `<button>` element, and then the respective flash message as content.

```erb
<%# Rails flash messages styled for Bootstrap 3.0 %>
<% flash.each do |name, msg| %>
  <% if msg.is_a?(String) %>
    <div class="alert alert-dismissible alert-<%= name.to_s == 'notice' ? 'success' : 'danger' %>">
      <button type="button" class="close" data-dismiss="alert" aria-hidden="true">&times;</button>
      <%= content_tag :div, sanitize(msg), :id => "flash_#{name}" %>
    </div>
  <% end %>
<% end %>
```



# The Ruby ecosystem: ruby Gems, `Gemfile`, `Gemfile.lock` and `bundler`

TODO

# The Node ecosystem: node modules, `yarn`, `package.json` and `package-lock.json`

TODO

# Database setup 

TODO

# The `rails s` and `rails c` commands

TODO

# Database migrations

TODO

# OAuth Setup

OAuth is a protocol that allows an application to delegate authentication (verifying the identify of a user via username/password) to another organization.  Websites that provide an option to "login via Google", "login via Facebook", etc. on a website, are using OAuth.

In our case, we use OAuth to implement "login via GitHub".

This requires us to get a "client id" and "client secret" from GitHub.  That is done via in GitHub via "Settings => Developer Settings => OAuth App".   The information you need to provide includes the "callback url", which for a localhost deployment is:

```
http://localhost:3000/users/auth/github/callback
```

For Heroku deployments, you would substitute `https://my-app-name.herokuapp.com` in place of `http://localhost:3000`, keeping the `/users/auth/github/callback` part.

What you get back is a client id and client secret.  Those are then placed into a file called `.env`.  The format of that file is shown in the repo in a file called [`dotenv.example`](https://github.com/brownfield-team/anacapa-github-linker/blob/master/dotenv.example).  The intention is that you copy `dotenv.example` to `.env` and then edit the `.env` file.   *Never commit a .env file to github* and be sure to protect the client secret from being exposed to the public.

Here is the part of the .env file where the client id and client secret go.  The name `OMNIAUTH` comes from the ruby gem (i.e. the software package) that is used to implement OAuth in our application.

```
OMNIAUTH_PROVIDER_KEY=<your omniauth provider key>
OMNIAUTH_PROVIDER_SECRET=<your omniauth provider secret>
```

# Machine User and Personal Access Token

The web app takes certain actions on behalf of the user; you can think of it as a kind of GitHub "bot" that, for example, can invite users to an organization,  create repos, create teams, etc.   The GitHub "user" that does all of these things on behalf of the user is called the "machine user".   

To bring up an instance on localhost, you need to provide a GitHub username and a "personal access token" created by that GitHub user.  Please note that a personal access token, in the hands of a knowledgeable adversary, _can be used just like a password to do things on GitHub in your name_.  _So take care to protect the personal access token_; treat it with the same care that you would your GitHub password.  

You may wonder why we don't just use a password; some key differences from a GitHub password: 
* It's hard to remember if you just glance at it
* It typically is configured with an automatic expiration date
* You don't have to keep it in sync with the password you use as a human; you can invalidate it at any time without changing your human password, and if you change your human password, it doesn't invalidate the personal access token(s).
* It can be limited in scope; rather than allowing access to _all_ GitHub functions, you can limit it to certain ones.

The machine user name and personal access token are put into the .env file in this section:

```
# Provide a github user, and an access token for that github user
# The scopes should be admin:org,admin:org_hook,repo

MACHINE_USER_NAME=<your machine user's name>
MACHINE_USER_KEY=<your machine user's key>
```

# Deployment

The production deployment is here: <https://ucsb-cs-github-linker.herokuapp.com/>

# Creating a new Course 

Before creating a new course you must:
* Create a GitHub organization
* Add the "machine user" as an "owner" of that organization

