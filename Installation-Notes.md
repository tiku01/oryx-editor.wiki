## Preparing the code-base
After getting the source you will at least need to do following things:
### Copy And Adjust hibernate.cfg
Set database name, user and password in hibernate.cfg.xml like this:

````
user@machine:/usr/local/src/oryx/oryx-editor$ cp poem-jvm/etc/hibernate.cfg.xml.example poem-jvm/etc/hibernate.cfg.xml
user@machine:/usr/local/src/oryx/oryx-editor$ vim poem-jvm/etc/hibernate.cfg.xml
    <property name="connection.url">jdbc:postgresql://localhost/poem</property>
    <property name="connection.username">poem</property>
    <property name="connection.password">poem</property>
````
### Copy And Adjust build.properties
Set database-access-parameters again in the build.properties file
````
user@machine:/usr/local/src/oryx/oryx-editor$ cp -a build.properties.example build.properties
user@machine:/usr/local/src/oryx/oryx-editor$ vim build.properties
    deploymentdir = /Library/Tomcat/Home/webapps
    #java-debug = on
    postgresql-hostname = localhost
    postgresql-username = poem
    postgresql-port = 5432
    postgresql-bin-dir = /Library/PostgreSQL/8.4/bin
````
### (optional) Adjust git-ignore
After the above steps, you might want to adjust your git-exclude accordingly like this:
````
user@machine:/usr/local/src/oryx/oryx-editor$ vim .git/info/exclude 
  # git ls-files --others --exclude-from=.git/info/exclude
  # Lines that start with '#' are comments.
  # For a project mostly in C, the following would be a good set of
  # exclude patterns (uncomment them if you want to use them):
  # *.[oa]
  # *~
  build.properties
  hibernate.cfg.xml
````
This way you will get a clean status on your repository, instead of git telling you about the new files you have created:
````
user@machine:/usr/local/src/oryx/oryx-editor$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
````
