Gawati Server Setup
###################

Intro
*****

The Gawati reference server is based on `CentOS`_ 7, Minimal Install.
For hosting the application, we use `eXistdb`_ as XML/document database and `jetty`_ as Java web application server.

These installation instructions will be converged into an installer tool at a later stage.

All commands are to be run from root account.
Sections for non root user execution include a command to switch from root to that user.
The notification about different users in front of the code blocks is made for descriptive purposes.
If you do not deviate from the code below, you do not need to switch users yourself.


Jetty
=====

Jetty will be configured with
 - configuration files in "start.d" directory.
 - listen port 8011


eXistdb
=======

A random generated password will be configured for user "admin" which is displayed during installation.
The installation will pause so you can take a note.


Installation parameters
***********************

as root::

 export JETTY_USER="dev01"
 export JETTY_PORT="8011"
 export EXIST_USER="exist"


System preparation
******************

as root::

 yum -y install java-1.8.0-openjdk httpd wget
 echo 'JAVA_HOME="`readlink -f /usr/bin/java | sed "s:/bin/java::"`"' >~/.javarc
 echo 'export JAVA_HOME' >>~/.javarc
 grep '\.javarc' ~/.bash_profile >/dev/null || { echo >>~/.bash_profile ; echo '[ -f ~/.javarc ] && . ~/.javarc' >>~/.bash_profile ; }
 . ~/.javarc
 grep "^${JETTY_USER}:.*" /etc/passwd >/dev/null || useradd "${JETTY_USER}"
 grep "^${EXIST_USER}:.*" /etc/passwd >/dev/null || useradd "${EXIST_USER}"
 export JETTY_HOME="/home/${JETTY_USER}"
 export EXIST_HOME="/home/${EXIST_USER}"


Install Jetty
*************

as JETTY_USER::

 su - "${JETTY_USER}"
 echo 'JAVA_HOME="`readlink -f /usr/bin/java | sed "s:/bin/java::"`"' >~/.javarc
 echo 'export JAVA_HOME' >>~/.javarc
 grep '\.javarc' ~/.bash_profile >/dev/null || { echo >>~/.bash_profile ; echo '[ -f ~/.javarc ] && . ~/.javarc' >>~/.bash_profile ; }
 . ~/.javarc
 [ -d ~/run ] || mkdir -p ~/run
 [ -d ~/logs ] || mkdir -p ~/logs
 [ -d ~/apps ] || mkdir -p ~/apps
 [ -d ~/Download ] || mkdir ~/Download
 cd ~/Download
 wget -c "http://central.maven.org/maven2/org/eclipse/jetty/jetty-distribution/9.4.6.v20170531/jetty-distribution-9.4.6.v20170531.tar.gz"
 cd ~/apps
 tar -xzf ~/Download/jetty-distribution-9.4.6.v20170531.tar.gz
 ln -s jetty-distribution-9.4.6.v20170531 jettyserver
 echo "JETTY_HOME='${HOME}/apps/jettyserver'" >~/.jettyrc
 echo "export JETTY_HOME" >>~/.jettyrc
 grep '\.jettyrc' ~/.bash_profile >/dev/null || { echo >>~/.bash_profile ; echo '[ -f ~/.jettyrc ] && . ~/.jettyrc' >>~/.bash_profile ; }
 . ~/.jettyrc
 cd "${JETTY_HOME}"
 mv start.ini start.ini.orig
 java -jar start.jar --create-startd
 java -jar start.jar --add-to-start=server,http,console-capture,deploy,ext,jsp,resources,jstl,websocket,webapp,home-base-warning
 exit

as root::

 sed -i 's%^.*jetty.http.host=.*$%jetty.http.host=127.0.0.1%' "${JETTY_HOME}/apps/jettyserver/start.d/http.ini"
 sed -i "s%^.*jetty.http.port=.*$%jetty.http.port=${JETTY_PORT}%" "${JETTY_HOME}/apps/jettyserver/start.d/http.ini"
 echo "JETTY_USER='${JETTY_USER}'" >/etc/default/jetty
 echo "JETTY_HOME='${JETTY_HOME}/apps/jettyserver'" >>/etc/default/jetty
 echo "JETTY_RUN='${JETTY_HOME}/run'" >>/etc/default/jetty
 chcon -u system_u /etc/default/jetty
 cat "${JETTY_HOME}/apps/jettyserver/bin/jetty.sh" >/etc/init.d/jetty
 chcon -u system_u -t initrc_exec_t /etc/init.d/jetty
 chkconfig --add jetty
 chkconfig jetty on


Install eXistdb
***************

as EXIST_USER::

 su - "${EXIST_USER}"
 echo 'JAVA_HOME="`readlink -f /usr/bin/java | sed "s:/bin/java::"`"' >~/.javarc
 echo 'export JAVA_HOME' >>~/.javarc
 grep '\.javarc' ~/.bash_profile >/dev/null || { echo >>~/.bash_profile ; echo '[ -f ~/.javarc ] && . ~/.javarc' >>~/.bash_profile ; }
 . ~/.javarc
 [ -d ~/Download ] || mkdir ~/Download
 cd ~/Download
 wget -c "https://bintray.com/existdb/releases/download_file?file_path=eXist-db-setup-3.3.0.jar" -O "eXist-db-setup-3.3.0.jar"
 echo "EXIST_HOME='${HOME}/apps/existdb'" >~/.existrc
 echo 'export EXIST_HOME' >>~/.existrc
 grep '\.existrc' ~/.bash_profile >/dev/null || { echo >>~/.bash_profile ; echo '[ -f ~/.existrc ] && . ~/.existrc' >>~/.bash_profile ; }
 . ~/.existrc
 echo "JETTY_HOME='${EXIST_HOME}'" >~/.jettyrc
 echo "export JETTY_HOME" >>~/.jettyrc
 grep '\.jettyrc' ~/.bash_profile >/dev/null || { echo >>~/.bash_profile ; echo '[ -f ~/.jettyrc ] && . ~/.jettyrc' >>~/.bash_profile ; }
 . ~/.jettyrc
 mkdir -p "${EXIST_HOME}/bin"
 cd "${EXIST_HOME}"
 touch bin/setup.sh
 chmod 600 bin/setup.sh
 echo "INSTALL_PATH=${HOME}/apps/existdb" > existdb.options
 echo "dataDir=${HOME}/apps/existdata" >> existdb.options
 echo "MAX_MEMORY=2048" >> existdb.options
 echo "cacheSize=256" >> existdb.options
 export adminPasswd="`< /dev/urandom tr -dc _A-Z-a-z-0-9 | head -c8`"
 java -jar ~/Download/eXist-db-setup-3.3.0.jar -options existdb.options
 sed -i "s%^.*wrapper.app.account=.*$%wrapper.app.account=${USER}%" ~/apps/existdb/tools/yajsw/conf/wrapper.conf
 bin/client.sh --no-gui --local --user admin --xpath "xmldb:change-user('admin','${adminPasswd}','dba','/db')"
 echo "Your eXistDB admin password is: >${adminPasswd}<"
 read -n 1 -s -r -p 'Take note of this password for user "admin". Press any key to continue.'
 exit

as root::

 export EXIST_HOME="/home/${EXIST_USER}/apps/existdb"
 export RUN_AS_USER="${EXIST_USER}"
 cd "${EXIST_HOME}"
 yes | tools/yajsw/bin/installDaemon.sh
 [ -f /etc/systemd/system/eXist-db.service ] && {
   chcon -u system_u /etc/systemd/system/eXist-db.service
   systemctl enable eXist-db
   }
 [ -f /etc/init.d/eXist-db ] && {
   chcon -u system_u /etc/init.d/eXist-db
   chkconfig --add eXist-db
   chkconfig eXist-db on
   }


References
**********

- http://exist-db.org/exist/apps/doc/advanced-installation.xml
- http://exist-db.org/exist/apps/doc/production_good_practice.xml
- http://exist-db.org/exist/apps/doc/java-admin-client.xml
- http://exist-db.org/exist/apps/doc/troubleshooting.xml


.. _CentOS: https://www.centos.org
.. _eXistdb: http://www.exist-db.org
.. _jetty: http://www.eclipse.org/jetty/
