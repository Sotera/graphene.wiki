To get Graphene up and running as quickly as possible, follow these directions:

1. Download [Tomcat 7](http://tomcat.apache.org/download-70.cgi).
1. [Set %CATALINA_HOME% env var](https://github.com/Sotera/graphene/wiki/Installing%20Apache%20Tomcat#setting-the-catalina_home-env-variable).
1. Download the [Enron database](https://github.com/Sotera/graphene/wiki/Installing%20Apache%20Tomcat#adding-the-enron-database-to-tomcat) subset.
1. Clone [Vande](https://github.com/Sotera/vande), [Graphene](https://github.com/Sotera/graphene), and [Graphene-Enron](https://github.com/Sotera/graphene-enron).
1. Use the BuildAll scripts to [install Vande, Graphene, and Graphene-Enron](https://github.com/Sotera/graphene/wiki/Installing%20Graphene#installing-graphene).
1. Copy graphene-enron-web.war from graphene-enron/target to %CATALINA_HOME%/webapps.
1. Run %CATALINA_HOME%/bin/startup.bat or .sh to start Tomcat server.
1. When that finishes, navigate your Firefox or Chrome browser to [http://localhost:8080/graphene-enron-web/enron.html](http://localhost:8080/graphene-enron-web/enron.html) to run the application.
1. Refer to the [User Guide](https://www.dropbox.com/s/5so9pein1i2r959/Graphene%20User%20Guide.docx) on how to use Graphene-Enron-Web.