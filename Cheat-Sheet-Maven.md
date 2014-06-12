### Debugging maven:

```bash
$ mvn dependency:tree
$ mvn help:effective-pom
$ mvn dependency:copy-dependencies
```

Run `mvn dependency:list` and read carefully if there are any warning messages indicating that there may not be any transitive dependencies available.

To see detailed info what is maven complaining about, re-run it with -X flag:
```bash
$ mvn dependency:list -X
```

To disable the "Terminate Batch Job Y/N" prompt when canceling a running mvn command from the command line (like `mvn jetty:run`), add `< nul` to the end of the command.
```bash
$ mvn jetty:run < nul
```

### Maven tests:

The Maven build lifecycle now includes the "integration-test" phase for running integration tests, which are run separately from the unit tests run during the "test" phase. It runs after "package", so if you run `mvn verify`, `mvn install`, or `mvn deploy`, integration tests will be run along the way. If you want to skip tests, add `-DskipTests=true` to the end of your command.

By default, integration-test runs test classes named **/IT*.java, **/*IT.java, and **/*ITCase.java, but this can be configured.

### Dependencies
To grab all dependencies and sources:
```bash
$ mvn dependency:go-offline dependency:sources
```

Of course, this only works when you're online, which may not be possible depending on the circumstances.
The hack is to copy the project structure and the pom files (sans source) to an area on your computer that is accessible when you are able to go online.  Running it that way will grab the dependencies.

### Installing Third Party jars
To install a 3rd party jar (i.e. the SQL driver) into your local repo:
```bash
$ mvn install:install-file -Dfile=sqljdbc4.jar -Dpackaging=jar -DgroupId=com.microsoft.sqlserver -DartifactId=sqljdbc4 -Dversion=4.0
```

To sort your pom files (making them easier to read and find bugs), consider using the [SortPom](https://code.google.com/p/sortpom) plug-in.

If you want to run the SortPom plugin from commandline, it will be more convenient if you add a Plugin group to your general Maven Settings. To do this, open up ~/.m2/settings.xml and add the following plugin group:
```code
<settings>
        ...
        <pluginGroups>
                <pluginGroup>com.google.code.sortpom</pluginGroup>
        </pluginGroups>
        ...
</settings>
```
You can then omit the full specification for the plugin and run:
```bash
$ mvn sortpom:sort
$ mvn sortpom:verify
```
If you run this on the parent package, it will also run it on all child projects.

### Maven and Tapestry

To generate Tapestry component reports through a JavaDoc plugin, go [here](http://blog.tapestry5.de/index.php/2011/11/09/javadoc-plugin-for-component-reference-documentation).

(plugins) is used to specify the build process of your project (and all of the child projects that inherit from the parent project). If you include some plugin into this section, it will be executed in each of the child projects regardless of its type.

(pluginManagement) is used to specify common plugin settings for all of the projects that inherit from the parent project (for example, plugin version and configuration).

### HELP My Project won't build!

Problems cleaning your project:
Do you have the target directory open anywhere? (File explorer, Zip program, 
Command Line, etc)  If so Maven might fail when trying to delete the target folder contents.

Note, even running `mvn clean` repeatedly may fail a few times before succeeding.  
This is a windows issue that comes up sometimes, especially when there are many 
files. Some people have mentioned turning indexing off, or even excluding the build 
directory from virus scanners--basically try to eliminate the other services that 
could have open file handles on the target files you are trying to delete.


If maven clean still fails, it may be a Windows issue.  Try executing `mvn clean` on its own, there are times when this works better than doing `mvn clean install` ... all in one fell swoop.