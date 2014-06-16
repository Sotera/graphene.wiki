### Prerequisites
These instructions assume that you have already cloned the necessary source code from Github.
If not, see:
* https://github.com/Sotera/graphene
* https://github.com/Sotera/graphene-enron
* https://github.com/Sotera/vande

These instructions assume you have already set up a Tomcat server (see [here](https://github.com/Sotera/graphene/wiki/Installing%20Apache%20Tomcat)).

For project details, see the [README](https://github.com/Sotera/graphene#graphene-search-and-graph-your-data-).

### Installing Graphene
To begin, ensure you are in the directory where you cloned the three Graphene Github projects.
They do not have to be in the same folder together, but for the sake of these instructions, we will assume they are.

We will assume you cloned all three projects in this way:
```
$ cd C:/Git/Graphene-Projects/
$ git clone https://github.com/Sotera/graphene.git graphene
$ git clone https://github.com/Sotera/graphene-enron.git graphene-enron
$ git clone https://github.com/Sotera/vande.git vande
```

`Vande` is a dependency of `Graphene-Parent`, so it must be built first.
Execute the included build script to automatically run the necessary Maven commands.
```bash
$ cd /Git/Graphene-Projects/vande/
$ ./vande/BuildAll.bat
```
---
When that is done, build `Graphene-Parent`, the core of the Graphene application.
Execute the included build script to automatically run the necessary Maven commands.
```bash
$ cd /Git/Graphene-Projects/graphene/
$ ./graphene-parent/BuildAll.bat
```
---
Next, you will have to build the implementation project of Graphene (in this case, Graphene-Enron).
Execute the included build script to automatically run the necessary Maven commands.
```bash
$ cd /Git/Graphene-Projects/graphene-enron/
$ ./graphene-enron/BuildAll.bat
```

When this completes, it will produce a .WAR file in `C:/Git/Graphene-Projects/graphene-enron/graphene-enron/graphene-enron-web/target/`. Either copy/paste `graphene-enron-web.war` into %CATALINA_HOME%/webapps or try:
```bash
$ cd C:/Git/Graphene-Projects/graphene-enron/graphene-enron/
$ move ./graphene-enron-web/target/graphene-enron-web.war %CATALINA_HOME%/webapps/
```
---
Now with the resulting .WAR file in place, it is now time to start up the server and run the webapp.
```bash
$ cd %CATALINA_HOME%/bin
$ ./startup.bat
```

Once the server has finished loading up all the records into memory, navigate your browser to
```
http://localhost:8080/graphene-enron-web/enron.html
```
to view the webapp.

Read the [user guide](https://www.dropbox.com/s/5so9pein1i2r959/Graphene%20User%20Guide.docx) to understand how to use Graphene.