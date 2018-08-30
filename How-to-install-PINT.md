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
PINT database is tested in a mySQL database server, but it could work on any other database system.  
MySQL can be downloaded and installed for free (in case of the community edition) in your server from [here](https://dev.mysql.com/downloads/mysql/). 
Using Windows, you can download the Windows-specific installer [here](https://dev.mysql.com/downloads/windows/installer/) which will provide a wizard for its installation. During its installation in Windows it is possible that you need to install some third party resources needed such as _Microsoft .NET Framework 4.5_ and _Visual C++ Redistributable for Visual Studio 2015_. Just follow the instructions and install them all.
Once the installation is finished, you will be able to configure the server specifying the following parameters:
* port, 
* user_name, 
* password  

Then, you need to create the database in the server. To do that, download this SQL script file:  
 * [pint_DB_structure_v1.1.sql](https://raw.githubusercontent.com/proteomicsyates/PINT/master/pint.mysql/pint_DB_structure_v1.1.sql) and run it. It will create the database in your mysql server.  

You can also explore the model of the database from the model file that can be opened from the MySQL Workbench:
 * [model_v1.1.mwb](https://github.com/proteomicsyates/PINT/raw/master/pint.mysql/model_v1.1.mwb).  
 
