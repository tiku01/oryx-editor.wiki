# Database and other Dependencies
## Postgresql Configuration
Postgres by default does not allow logins by password from the localhost. To change this so that Oryx can login:
````
root@machine:~# vim /etc/postgresql/9.4/main/pg_hba.conf
[...]
# "local" is for Unix domain socket connections only
#local   all             all                                     peer
local   all             all                                     md5
[...]
````

# Getting and Preparing the Code
After getting the source you will at least need to do following things:
## Copy And Adjust hibernate.cfg
Set database name, user and password in hibernate.cfg.xml like this:

````
user@machine:/usr/local/src/oryx/oryx-editor$ cp poem-jvm/etc/hibernate.cfg.xml.example poem-jvm/etc/hibernate.cfg.xml
user@machine:/usr/local/src/oryx/oryx-editor$ vim poem-jvm/etc/hibernate.cfg.xml
    <property name="connection.url">jdbc:postgresql://localhost/poem</property>
    <property name="connection.username">poem</property>
    <property name="connection.password">poem</property>
````
## Copy And Adjust build.properties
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
## (optional) Adjust git-ignore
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
# Configuring Tomcat

## (optional) HTTP-AUTH
One can use http-auth to restrict all access to the installation. Note that this only provides security if using SSL as well (see the sections below on how to use SSL). To use http-auth one first defines an according role and user within the Tomcat-configuration:
````
user@machine:~# vim /etc/tomcat7/tomcat-users.xml
  <role rolename="basic-access"/> 
  <user username="yourusername" password="yourpasswordforthatuser" roles="basic-access"/> 
````
It now is possible to restrict the access by extending the file web.xml of the server-component (backend) similar to this:
````
user@machine:/usr/local/src/oryx-editor/# vim ./poem-jvm/etc/web.xml
<security-role> 
    <role-name>basic-access</role-name> 
</security-role> 
<security-constraint> 
                <web-resource-collection> 
                        <web-resource-name>OryxAccessRestriction</web-resource-name> 
                        <url-pattern>/*</url-pattern> 
                        <http-method>GET</http-method> 
                        <http-method>POST</http-method> 
                </web-resource-collection> 
                <auth-constraint> 
                        <role-name>tomcat-user</role-name> 
                </auth-constraint> 

                <user-data-constraint> 
                        <!-- transport-guarantee can be CONFIDENTIAL, INTEGRAL, or NONE --> 
                        <transport-guarantee>NONE</transport-guarantee> 
                </user-data-constraint> 
        </security-constraint> 
        <login-config> 
            <auth-method>BASIC</auth-method> 
            <realm-name>Secure Area</realm-name> 
        </login-config> 
````

## (optional) SSL Certificates (self-signed)
To be able to use SSL when connecting to the server, one needs to configure Tomcat with certificates accordingly. The basics are described well in https://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html - at least if using self-generated certificates. One can generate such self-signed certificates by running:
````
user@machine:/etc/tomcat7/cert# keytool -genkey -alias tomcat -keyalg RSA
[...]
````

## (optional) SSL Certificates (signed by CA)

To use certificates signed by a CA, one typically needs to convert the provided certificates into the Java keystore format. Assuming one has the files host.crt and host.key this conversion is achieved like this:
````
user@machine:~# openssl pkcs12 -export -in host.crt -inkey host.key > host.p12
user@machine:~# keytool -importkeystore -srckeystore host.p12 -destkeystore host.jks -srcstoretype pkcs12
````
These commands will ask for passwords/passphrases, which will need to be identical to work within Tomcat.

## (optional) Getting Tomcat to use the Certificates

To tell Tomcat to use such a certificate:
````
user@machine:~# vim /etc/tomcat7/server.xml
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11Protocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               keystoreFile="/etc/tomcat7/cert/.keystore" keystorePass="thekeystorepassword"
               clientAuth="false" sslProtocol="TLS" />
[...]
````