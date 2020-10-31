# Using Apache

***

Install httpd using the following command:

* > yum install httpd

To add a port to your firewall you can use the following command (for this example we're going to be adding port 80):

* > firewall-cmd --permanent --add-port=port80/tcp

* >> Don't forget to reload the firewall after your done. Don't forget the permanent tag!!

Use systemctl to enable and the start httpd

Now you should be able to search your server up on a browser by its hostname. It'll show you the welcome page which you can change. 