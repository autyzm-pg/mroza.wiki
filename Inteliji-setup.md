# Local environment for MROZA development

I chose IntelliJ Community to develop MROZA. It is free tool perfect for open source project. [Information and download.](https://www.jetbrains.com/idea/).

## Download project

Make a fork of the repository and pull to your directory.

`
git pull https://github.com/autyzm-pg/mroza.git
`

Open IntelliJ with a project from the directory:

`
 /MROZA-Show
`

## Set up configuration:

Choose Edit Configurations in the nav bar.

![mroza-create-configuration](https://github.com/autyzm-pg/mroza/blob/55-prepare-local-env/docs/wiki/mroza-create-configuration.png)

In the opened window click plus and choose Maven.
* Insert name for your configuration. 
* In _Working directory_ insert path to MROZA-Show folder in your repository 

`
/path to repo/mroza/MROZA-Show
`

* In _Command line_ insert

`
install -DskipTests
`

the command will build your project without running tests. 
At the end confirm. All presented in the attached picture. 

![mroza-configuration](https://github.com/autyzm-pg/mroza/blob/55-prepare-local-env/docs/wiki/mroza-configuration.png)

Clik run button.

![mroza-run](https://github.com/autyzm-pg/mroza/blob/55-prepare-local-env/docs/wiki/mroza-run-configuration.png)

In the console at the bottom, you should see that build has finished successfully and file mroza-show-ear-1.0-SNAPSHOT.ear should exist in the directory:

 ``
 /mroza/MROZA-Show/MROZA-Show-ear/target/mroza-show-ear-1.0-SNAPSHOT.ear
 ``

## Run JBoss in docker
 
Download and install Docker. [More information.](https://docs.docker.com/install/)

in /MROZA-Show run command:

`docker-compose up`

It will up the container with JBoss and Postgres. Mroza schema will be created. The built ear file is shared with the container from the directory.

`` 
/mroza/MROZA-Show/MROZA-Show-ear/target/mroza-show-ear-1.0-SNAPSHOT.ear
 ``
So to see Mroza is running you need to build project first.

When Jboss finish loading the app, you should be able to see it in logs (no errors) go to the browser and search for:

``
http://127.0.0.1:8080/mroza-show-web/
``

You should see MROZA logo.