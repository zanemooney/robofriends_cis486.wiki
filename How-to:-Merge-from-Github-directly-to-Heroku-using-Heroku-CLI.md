Man... Whoever the guy is that hacked Heroku is a chump. This guide will help you take your code from Github and directly upload it to your Heroku project very easily using Heroku CLI.

### Step 1: Clone from Github

``` 
Open CMD
$: cd Desktop
$: git clone [url from github.com] 
```

### Step 2: Download Heroku CLI and Login

Download [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) and follow their guide to setup.

```
$: heroku --version
$: heroku login
$: heroku git:clone -a [project name from Heroku]
```

### Step 3: Replace .Git file (hidden) from Heroku's Repository to Github's Repository file.

This step is manually done using the file explorer.

### Step 4: Push & Merge files to Heroku's repo
```
$ git add .
$ git commit -am "make it better"
$ git push heroku main
```

***

Congratulations! You have now updated your code on Heroku while the active attack is going on with the OAuth keys.
