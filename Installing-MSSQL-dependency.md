### Installing SQL Driver into your maven repo:
CD to the directory that [sqljdbc4.jar](http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=11774) is located.

Run this command to install it to your repo:
```bash
mvn install:install-file -Dfile=sqljdbc4.jar -DgroupId=com.microsoft.sqlserver -DartifactId=sqljdbc4 -Dversion=4.0 -Dpackaging=jar
```