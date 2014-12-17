To get Graphene up and running as quickly as possible, follow these directions:

1. Download [Tomcat 7](http://tomcat.apache.org/download-70.cgi).
1. [Set %CATALINA_HOME% env var](https://github.com/Sotera/graphene/wiki/Installing%20Apache%20Tomcat#setting-the-catalina_home-env-variable).
1. Download the [Walker database](https://github.com/Sotera/graphene/wiki/Graphene%20Installation%20Guide#adding-the-walker-database-to-tomcat) subset.
1. Clone [Vande](https://github.com/Sotera/vande), [Graphene](https://github.com/Sotera/graphene), and [Graphene-Walker](https://github.com/Sotera/graphene-walker).
1. Use the BuildAll scripts to [install Vande, Graphene, and Graphene-Walker](https://github.com/Sotera/graphene/wiki/Graphene%20Installation%20Guide#graphene-installation-guide).
1. Copy graphene-walker-web.war from graphene-walker/target to %CATALINA_HOME%/webapps.
1. Run %CATALINA_HOME%/bin/startup.bat or .sh to start Tomcat server.
1. When that finishes, navigate your Firefox or Chrome browser to [[http://localhost:8080/graphene-walker-web/walker.html]] to run the application.
1. Refer to the [User Guide](https://www.dropbox.com/s/5so9pein1i2r959/Graphene%20User%20Guide.docx) on how to use Graphene-Walker-Web.