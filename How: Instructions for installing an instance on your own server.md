

1. install Git
2. clone the repository from :  https://github.com/CommonAccord/Org.git
3. Run local webserver (MacOS)
	a. open System Preferences --> Sharing --> Web Sharing
	b. if there is no "Web Sharing" option, you have to activate it manually
		open Terminal and type:  sudo apachectl start
	c. type 'localhost' in your web browser: it should say "It Works!"
4. Symlink the repo you cloned into your Webserver folder
	a. find the path to the repository:
		- reveal it into GitHub
		- right-click --> info to find the path
	sudo ln -s /path/to/the/repository /Library/WebServer/Documents/commonaccord
5. activate php on your webserver
	a. sudo nano /etc/apache2/httpd.conf
	b. Use “control” + “w” to search and search for ‘php’ this will land you on the right line then uncomment the line (remove the #):
LoadModule php5_module libexec/apache2/libphp5.so
	c. save with 'control-o', then 'control-x'
6. sudo apachectl restart
7. go to your web-browser and load "http://localhost/commonaccord/index-local.php"