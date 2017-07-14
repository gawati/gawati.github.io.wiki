Gawati Server Setup
###################

Download Link
*************

https://github.com/gawati/setup-scripts/raw/master/gawati/gawati_server_setup.sh

The installer is to be run from root account. It will switch accounts as needed.

On first execution, the installer creates an installation configuration file called "gawati_server_setup.cfg" with our default values.
With the second execution of the installer, installation commences according to the configuration in "gawati_server_setup.cfg".


Intro
*****

The Gawati reference server is based on `CentOS`_ 7, Minimal Install.
For hosting the application, we use `eXistdb`_ as XML/document database and `jetty`_ as Java web application server.

We use two (2) instances of `eXistdb`_

 1) Backend - the main data repository / active data
 2) Staging - data in transit / for syncronisation

All services except for a (1) frontend Apache instance will be listening 127.0.0.1 only.
These installation instructions will be converged into an installer tool at a later stage.


Jetty
=====

Jetty will be configured with  configuration files in "start.d" directory.
Each JETTY_BASE folder will contain a link called "jettyserver" pointing to its JETTY_HOME.


eXistdb
=======

A random generated password will be configured for user "admin" which is displayed during installation.
The installation will pause so you can take a note.


Downloads
=========

Installation Resources will be downloaded into "/opt/Download"


Installation parameters
***********************

the default content for "gawati_server_setup.cfg"::

 export JETTY_USER="dev01"
 export JETTY_PORT="9084"
 export EXIST_BACKEND_USER="xstbe"
 export EXIST_BACKEND_PORT="10084"
 export EXIST_BACKEND_SPORT="10444"
 export EXIST_STAGING_USER="xstst"
 export EXIST_STAGING_PORT="10083"
 export EXIST_STAGING_SPORT="10443"

The variable names reflect the installation components as described in the `Intro`_.


System preparation
******************

The setup will install the following `CentOS`_ packages, if not already installed:

 - java-1.8.0-openjdk
 - httpd
 - wget
 - xmlstarlet
 - git

Install Jetty
*************

`jetty`_ binaries will be installed into /opt for shared use.

The Gawati jetty-base environment will be installed into a separate user account.
A JETTY_BASE folder will be created in that users ~/apps/ folder.
A link to its jetty installation in /opt will be created inside JETTY_BASE called "jettyserver".
JETTY_HOME will be configured as JETTY_BASE/jettyserver

Jetty will be installed as a system service starting with the boot process.


Install eXistdb
***************

Two (2) instances of `eXistdb`_ will be created. Each instance under a dedicated user account.
eXistdb will be installed in folder ~/apps/existdb with data in ~/apps/existdata.

The backend instance of eXistdb will be installed as a system service starting with the boot process.


Implementation considerations
*****************************

Applying eXistdb ports
======================

We deviate with our confguration method from recommendations by eXistdb for the reasoning as below.

mismatch between online documentation and installation content
--------------------------------------------------------------

Delivered in the package we have...

jetty.xml::

 <Configure id="Server" class="org.eclipse.jetty.server.Server">
    <New id="httpConfig" class="org.eclipse.jetty.server.HttpConfiguration">
      <Set name="securePort">
        <Property name="jetty.httpConfig.securePort" deprecated="jetty.secure.port">
          <Default>
            <SystemProperty name="jetty.secure.port" default="8443"/>

jetty-http.xml::

 <Configure id="Server" class="org.eclipse.jetty.server.Server">
   <Call name="addConnector">
     <Arg>
       <New id="httpConnector" class="org.eclipse.jetty.server.ServerConnector">
         <Set name="port">
           <Property name="jetty.http.port" deprecated="jetty.port">
             <Default>
               <SystemProperty name="jetty.port" default="8080"/>

jetty-ssl.xml::

  <Configure id="Server" class="org.eclipse.jetty.server.Server">
    <Call  name="addConnector">
      <Arg>
        <New id="sslConnector" class="org.eclipse.jetty.server.ServerConnector">
          <Set name="port">
            <Property name="jetty.ssl.port" deprecated="ssl.port">
              <Default>
                <SystemProperty name="jetty.ssl.port" deprecated="ssl.port" default="8443"/>

Compared to documentation at http://exist-db.org/exist/apps/doc/troubleshooting.xml which wants you to...

change this for nonSSL (which doesnt exist)::

 <Set name="port"><SystemProperty name="jetty.port" default="8080"/></Set>

change both of these for SSL (which dont exist)::

 <Set name="confidentialPort">8443</Set>
 <Set name="Port">8443</Set>

Options considered
------------------

changing jetty.xml, but doesnt produce the expected result::

 sed -i "s%^\(.*\)name=\"jetty.port\" default=\"[[:digit:]]*\"/>\(.*\)$%\1name=\"jetty.port\" default=\"${EXIST_PORT}\"/>\2%" "${EXIST_HOME}/tools/jetty/etc/jetty.xml"

changing the default for an undefined property instead of defining the property is not the right thing to do, but does work::

 xmlstarlet ed -u '/Configure[@id="Server"]/New[@id="httpConfig"]/Set[@name="securePort"]/Property[@name="jetty.httpConfig.securePort"]/Default/SystemProperty[@name="jetty.secure.port"]/@default' -v "8444" jetty.xml

Best candidate, defining probed system properties in jetty.xml::

  <Call class="java.lang.System" name="setProperty">
      <Arg>jetty.port</Arg>
      <Arg>10083</Arg>
  </Call>

  <Call class="java.lang.System" name="setProperty">
      <Arg>jetty.ssl.port</Arg>
      <Arg>10443</Arg>
  </Call>


References
**********

- http://exist-db.org/exist/apps/doc/advanced-installation.xml
- http://exist-db.org/exist/apps/doc/production_good_practice.xml
- http://exist-db.org/exist/apps/doc/configuration.xml
- http://exist-db.org/exist/apps/doc/java-admin-client.xml
- http://exist-db.org/exist/apps/doc/troubleshooting.xml


.. _CentOS: https://www.centos.org
.. _eXistdb: http://www.exist-db.org
.. _jetty: http://www.eclipse.org/jetty/
