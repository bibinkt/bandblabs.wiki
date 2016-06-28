
**Configuration**

It is configured out of the box with default settings in order to be ran without having to configure anything. By default it uses H2 in memory database. an embedded instance of Elasticsearch and a Content management system CMS also running embedded.

It is recommended to revise the default configurations for production environments.
The following section describes the configurations:

* **Database configuration**
* **Email server configuration**
* **Search component configuration**
* **Content management (CMS) configuration**
* **Application configuration**


**Database configuration**

It is currently supports and has been tested with H2 and MySQL databases.

It comes pre-configured with H2 database. H2 is an embedded database configured by default to save data on files. This pre-configuration should only be used for testing and never be used in a production environment.

**Configure with H2 database:**

By default H2 files are saved into your application server runtime directory. To change the location where the files have to be saved. Edit sm-shop/src/main/resources/database.properties and edit the line 
db.jdbcUrl=jdbc\:h2\:file\:c:/SALESMANAGER;AUTOCOMMIT\=OFF;INIT\=CREATE SCHEMA IF NOT EXISTS SALESMANAGER 
Make sure the file path is a valid existing directory. In this case the configuration file will be saved in c:\.

**Configure with MySQL database:**

Log to your MySQL as root and create schema SALESMANAGER 

 mysql>CREATE DATABASE SALESMANAGER;
 mysql>GRANT USAGE, SELECT ON *.* TO 'YOURUSER'@localhost IDENTIFIED BY 'YOURPASSWORD' with grant option;
 mysql>GRANT ALL ON SALESMANAGER.* TO 'YOURUSER'@localhost;
 mysql>GRANT FILE ON *.* TO 'YOURUSER'@localhost;
 mysql>FLUSH PRIVILEGES;
The procedure above will create the required database 'SALESMANAGER', it will also create a user, assign a password and set the required privileges to that user.

Note:

Database and table names are not case sensitive in Windows, and case sensitive in most varieties of Unix-Linux. Consequently MySQL which uses lower case schema and table names will not be able to see the schema and tables which are created upper case in Shopizer. If you get an exception of a table not being found and being displayed in lower case in the error message, you will have to specify this property in My.cnf.To resolve the issue set the lower_case_table_names to 1 in My.cnf configuration file 
lower_case_table_names=1.

**Search configuration**

Search functionality has been implemented on top of Elasticsearch (www.elasticsearch.com). Search functionality supports 2 modes; local and remote. Local mode is configured by default so that search server runs in the same JVM than the application server running the deployed application. This configuration is only recommended when evaluating the software or when setting up a quick deployment. Remote mode is the recommended approach which requires running a seperate server or cluster of Elasticsearch and let the application connect to that cluster.

- Running search in local mode:

By default Shopizer is configured to run in local mode, meaning that an embedded Elastic search server is created inside the main process which will create search indexes in the working directory of the JVM. 
Edit sm-core/src/main/resources/spring/shopizer-search.xml and make sure the mode is local 
<property name="mode" value="local"/>

Running search on a seperate Elasticsearch cluster:

edit sm-core/src/main/resources/spring/shopizer-search.xml and make sure the mode is remote. Also specify the ip address and port of the Elasticsearch cluster 

 <property name="mode" value="remote"/>
 <property name="clusterHost" value="127.0.0.1"/>
 <property name="clusterPort" value="9300"/>

**Email server configuration**

The email settings can be configured from the admin tool for each specific store. This section will let you create a global email server configuration that can be shared accross multiple store or can be used if individual email servers are not configured from the admin tool.
Edit sm-core/resources/email.properties.

server=
port=
user=
password=
CMS configuration

Shopizer stores images, files and content in the underlying CMS mplementation which is built on top of JBoss Infinispan. Infinispan is a distributed persistent caching system that can store files on disk or in a database. The content is also distributed across multiple nodes when configured in a cluster mode.Edit sm-core/src/main/resources/cms/infinispan_configuration.xml. 
Change the file location to the desired path. By default files will be stored in the working directory.

<property name="location" value="./infinispan/store"/>
Application configurations

TODO

**Recaptcha configuration:**

Shopizer uses Recaptcha https://www.google.com/recaptcha/intro/index.html (free) in various online forms such as customer registration form. That component requires a public and private key to be configured. Edit sm-shop/src/main/webapp/WEB-INF/spring/appServlet/shopizer-properties.xml.

 <prop key="shopizer.recapatcha_public_key">6Lc1Pe0SAAAAADQDlWbv3MYYj7lGEeCEanwC42bv</prop>
<prop key="shopizer.recapatcha_private_key">6Lc1Pe0SAAAAAFMolDugwnZN9Xe3CnapokqoQjhg</prop>
Populate test data:

It is possible to load test data in the initial startup, that will give an overview on how to configure an online store.Edit sm-shop/src/main/webapp/WEB-INF/spring/appServlet/shopizer-properties.xml.

   < prop key="POPULATE_TEST_DATA">false</prop >