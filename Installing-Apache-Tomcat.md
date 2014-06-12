### Getting Apache Tomcat Server
1. Download [Apache Tomcat 7.0.x](http://tomcat.apache.org/download-70.cgi).
1. Unzip the downloaded apache-tomcat-7.0.x.zip to `<TOMCAT_DIR>`.
1. Delete everything contained (by default) in `<TOMCAT_DIR>/webapps`.  Nothing here is currently necessary.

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

### Adding the Enron database to Tomcat
The Graphene-Enron example currently uses a subset of the Enron dataset. You can download it [here](https://www.dropbox.com/s/tngbphxqgvfes11/enron.zip).

Unzip the `enron.zip` at `<TOMCAT_DIR>` so that you can find `enrondb.data` at &lt;TOMCAT_DIR&gt;/enron/enrondb.data