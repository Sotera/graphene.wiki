### Prerequisites
These instructions assume that Maven 3.0.4 or later and a recent version of JDK 1.7.x have been installed. Note: the Graphene project will not build successfully using JDK 1.8 at this time. The rest of this guide includes installing and configuring Tomcat, adding the Walker database, building the WAR file, and then starting the web app.

For project details, see the [README](https://github.com/Sotera/graphene#graphene-search-and-graph-your-data-).

### Getting Apache Tomcat Server
1. Download [Apache Tomcat 7.0.x](http://tomcat.apache.org/download-70.cgi).
1. Unzip the downloaded apache-tomcat-7.0.x.zip. 
1. Delete everything contained (by default) in `<TOMCAT_DIR>/webapps/`.  Nothing here is currently necessary.`<TOMCAT_DIR>` represents the entire file path where the file was unzipped.

### Setting the CATALINA_HOME env variable
You can set the CATALINA_HOME env variable one of two ways.

In the console, type:
```bash
$ set CATALINA_HOME = <TOMCAT_DIR>
```
...where `<TOMCAT_DIR>` is the entire file path to where you unzipped the initial apache-tomcat-7.0.x.zip.

The other way can be achieved in Windows by:
<ol>
<li>Click the <b>Start</b> menu button.</li>
<li>Right-click on <b>Computer</b> and select <i>Properties</i>.</li>
<li>In the resulting window, select <b>Advanced System Settings</b>.</li>
<li>In the System Properties window, click the <b>Environment Variables...</b> button.</li>
<li>Under the <i>System variables</i> table, click the <b>New...</b> button.</li>
<li>Enter "CATALINA_HOME" as the variable name and &lt;TOMCAT_DIR&gt; as the variable value.</li>
</ol>
and again, `<TOMCAT_DIR>` is the entire file path to where you unzipped the initial apache-tomcat-7.0.x.zip.

### Adding the Walker database to Tomcat
The Graphene-Walker example currently uses a subset of the Scott Walker dataset that Sotera has staged specifically for demonstration with Graphene. [You can download the Walker Database here](https://www.dropbox.com/s/vl0hlcqytj6m1aj/walker.zip).

Unzip the `walker.zip` at `<TOMCAT_DIR>` so that you can find `walkerdb.data` at `<TOMCAT_DIR>/walker/`

### Building the WAR File
Clone the three Graphene projects as listed below. They do not have to be in the same folder together but for the sake of these instructions, we will assume they are.
```
$ cd C:/Git/Graphene-Projects/
$ git clone https://github.com/Sotera/graphene.git graphene
$ git clone https://github.com/Sotera/graphene-walker.git graphene-walker
$ git clone https://github.com/Sotera/vande.git vande
```

`Vande` is a dependency of `Graphene-Parent`, so it must be built first.
Execute the included build script to automatically run the necessary Maven commands (takes approximately 2 minutes). 
```bash
$ cd /Git/Graphene-Projects/vande/
$ ./vande/BuildAll.bat
```
---
When that is done, build `Graphene-Parent`, the core of the Graphene application.
Execute the included build script to automatically run the necessary Maven commands (takes approximately 10 minutes).
```bash
$ cd /Git/Graphene-Projects/graphene/
$ ./graphene-parent/BuildAll.bat
```
---
Next, you will have to build the implementation project of Graphene (in this case, Graphene-Walker).
Execute the included build script to automatically run the necessary Maven commands (takes approximately 2 minutes).
```bash
$ cd /Git/Graphene-Projects/graphene-walker/graphene-walker/
$ ./graphene-walker/BuildAll.bat
```

When this completes, it will produce a .WAR file in `C:/Git/Graphene-Projects/graphene-walker/graphene-walker/graphene-walker/graphene-walker-web/target/`. Either copy/paste `graphene-walker-web.war` into %CATALINA_HOME%/webapps or try:
```bash
$ cd C:/Git/Graphene-Projects/graphene-walker/graphene-walker/graphene-walker/
$ move ./graphene-walker-web/target/graphene-walker-web.war %CATALINA_HOME%/webapps/
```
---
### Starting Tomcat and Graphene
Now that your Tomcat is configured, `%CATALINA_HOME%` is set, the Walker database is in place, and the graphene-walker-web.war file has been copied to  `<TOMCAT_DIR>/webapps/`, it is now time to start up the server and run the webapp. Run the appropriate 'startup' script for your OS in `<TOMCAT_DIR>/bin/` or
```bash
$ cd %CATALINA_HOME%/bin
$ ./startup.bat
```
Once the server has finished loading up all the records into memory, navigate your browser to
```
http://localhost:8080/graphene-walker-web/walker.html
```
to view the webapp.

Read the [user guide](https://www.dropbox.com/s/5so9pein1i2r959/Graphene%20User%20Guide.docx) to understand how to use Graphene.

