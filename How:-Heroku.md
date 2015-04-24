Make your own CommonAccord.  There are currently a few subdomains, including www.mit.commonaccord.org, www.startup.commonaccord.org, www.fr.commonaccord.org.  

[[How:-Heroku-by-MChan]]

Fork your own and dig in:

     Fork on GitHub the repo at commonaccord.org or any of the other subsites such as startup.commonaccord.org.

     Open an account at Heroku.  [[How:-Heroku-by-MChan]]

     Create an app at Heroku for your CommonAccord app.

     In Heroku 'Deploy'

        connect the Heroku app to your GitHub fork

	 enable Automatic Deploys

     On GitHub, change two files so that your "GitHub" links on CommonAcccord pages go to the right place.  The file "source.php" and "list.php" both have links in them that read 

     `"<a href=https://github.com/CommonAccord/Org/blob/master/Doc/$rootdir[dirname]/$filenameX>GitHub</a>"`

    Change the "CommonAccord/Org/ part so that it points at your fork on GitHub.  


    Edit your own CommonAccord:

         From the app:  make the changes, then save them by
 
                 copying the text (not the whole page)
 
                 clicking on the "Edit in GitHub" link

                 pasting the text into the GitHub text window

                 saving in GitHub. 
