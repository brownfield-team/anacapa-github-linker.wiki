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

# OAuth Setup

OAuth is a protocol that allows an application to delegate authentication (verifying the identify of a user via username/password) to another organization.  Websites that provide an option to "login via Google", "login via Facebook", etc. on a website, are using OAuth.

In our case, we use OAuth to implement "login via GitHub".

This requires us to get a "client id" and "client secret" from GitHub.  That is done via in GitHub via "Settings => Developer Settings => OAuth App".   The information you need to provide includes the "callback url", which for a localhost deployment is:

```
http://localhost:3000/users/auth/github/callback
```

For Heroku deployments, you would substitute `https://my-app-name.herokuapp.com` in place of `http://localhost:3000`, keeping the `/users/auth/github/callback` part.

# Deployment

The production deployment is here: <https://ucsb-cs-github-linker.herokuapp.com/>

# Creating a new Course 

Before creating a new course you must:
* Create a GitHub organization
* Add the "machine user" as an "owner" of that organization

