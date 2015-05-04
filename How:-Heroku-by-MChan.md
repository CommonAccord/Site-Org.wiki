(Hazardj: Great that MChan has piloted this.  I think you don't need to do this step of picking a language.  My understanding is that when Heroku "Deploys" from the GitHub repo, it notices that the app looks like PHP and does the housekeeping.) 

For rest of procedure, see: [[How:-Heroku]]

https://github.com/mcchan1 :

As a newbie to heroku...

Deployment

Go the devcenter at Heroku and choose a language that you can work in (I chose Python).  

https://devcenter.heroku.com/articles/getting-started-with-python#introduction.

NOTE: I was confused at first on whether to use the language of the code I was forking in Github vs one where I already had installed all the tools. I used Python as I knew I already had the tools, such as virtualenv, already installed on my computer and I've worked in Python before.

Once the app is deployed. If you did not assign a name at deployment (on the command line: $heroku create name-blah-blah), Heroku will assign a random name, such as "peaceful-fjord-4951" which will have the web address https://peaceful-fjord-4951.herokuapp.com

Go to the Heroku dashboard and the name of your app should appear.

Click on the name of your app.

Connect the Heroku app to your personal Github fork.  

Optional: Go to settings on your Heroku app and change the name. 
E.g. From https://peaceful-fjord-4951.herokuapp.com to

http://miketest-commonaccord.herokuapp.com

If you want to have your personal domain name host the app instead of herokuapp.com the go to "Settings" in the dashboard of your app and scroll to "Domains"




