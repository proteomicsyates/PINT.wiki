* [Download PINT](How-to-install-PINT#download-pint)
* [Deploy PINT in a web application server](How-to-install-PINT#deploy-pint-in-a-web-application-server)
* [Install PINT database](How-to-install-PINT#install-pint-database)

## Download PINT
Go to [http://sealion.scripps.edu/PINT](http://sealion.scripps.edu/PINT) to get the latest version of the war file _pint.war_
## Deploy PINT in a web application server
Since PINT is a web application, you first have to setup an application server. Web application servers are programs that runs in the web server and allow to deploy a web application, in this case, a Java web application.
One of the most popular web application servers is [Apache Tomcat](http://tomcat.apache.org/). You can go to that link and follow the instructions to install it in your server.  
  
Once you have the web application server installed and running you can copy the _pint.war_ file into the applications folder of the web application server. In case of tomcat, copy _pint.war_ to $tomcat_folder/webapps. Just copying it, will deploy PINT into the server and will be accessible through the URL _http://your_server//pint_
  
But first, you need to install the mySQL database that PINT where PINT is going to store the data.  

## Install PINT database