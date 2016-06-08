## Know what has been added recently from devices
    dmesg | tail


## 30 Handy Bash Shell Aliases For Linux / Unix / Mac OS X
    http://www.cyberciti.biz/tips/bash-aliases-mac-centos-linux-unix.html

## file tree
    alias tree="find . -print | sed -e 's;[^/]*/;|____;g;s;____|; |;g'"
## turn screen off
    alias screenoff="xset dpms force off"
## list folders by size in current directory
    alias usage="du -h --max-depth=1 | sort -rh"
## e.g., up -> go up 1 directory
## up 4 -> go up 4 directories
    up()
    {
            dir=""
            if [[ $1 =~ ^[0-9]+$ ]]; then
            x=0
            while [ $x -lt ${1:-1} ]; do
                dir=${dir}../
                x=$(($x+1))
            done
        else
             dir=..
        fi
        cd "$dir";
    }

# Setup htop

## enable EPEL6 by changing enabled=0 -> enabled=1
    sudo vim /etc/yum.repos.d/epel.repo

    sudo yum install htop

# Tomcat path
Normally tomcat should start with specific command like this:

    sudo service tomcat7 stop
    sudo service tomcat7 start

# Change Tomcat default heap memory usage
    `echo 'export CATALINA_OPTS="-Xms512M -Xmx1024M"' > /usr/share/tomcat7/bin/setenv.sh`

# Graylog startup string

## Elasticsearch
    `/usr/bin/java -Xms256m -Xmx1g -Xss256k -Djava.awt.headless=true -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -        XX:CMSInitiatingOccupancyFraction=75 -XX:+UseCMSInitiatingOccupancyOnly -XX:+HeapDumpOnOutOfMemoryError -XX:+DisableExplicitGC -Delasticsearch -Des.pidfile=/var/run/elasticsearch/elasticsearch.pid -Des.path.home=/usr/share/elasticsearch -cp :/usr/share/elasticsearch/lib/elasticsearch-1.3.4.jar:/usr/share/elasticsearch/lib/*:/usr/share/elasticsearch/lib/sigar/* -Des.default.path.home=/usr/share/elasticsearch -Des.default.path.logs=/var/log/elasticsearch -Des.default.path.data=/var/lib/elasticsearch -Des.default.path.work=/tmp/elasticsearch -Des.default.path.conf=/etc/elasticsearch org.elasticsearch.bootstrap.Elasticsearch`

## Graylog server
    `/usr/bin/java -jar -Dlog4j.configuration=file:///etc/graylog2/server/log4j.xml /usr/share/graylog2-server/graylog2-server.jar -p /var/run/graylog2-server/graylog2-server.pid -f /etc/graylog2.conf`

## Graylog web interface
    `java -Xms1024m -Xmx1024m -XX:MaxPermSize=256m -XX:ReservedCodeCacheSize=128m -Duser.dir=/usr/share/graylog2-web -Dconfig.file=/etc/graylog2/web/graylog2-web-interface.conf -Dlogger.file=/etc/graylog2/web/logback.xml -Dpidfile.path=/var/lib/graylog2-web/application.pid -Dhttp.address=0.0.0.0 -Dhttp.port=9000 -cp /usr/share/graylog2-web/lib/graylog2-web-interface.graylog2-web-interface-0.91.3.jar:/usr/share/graylog2-web/lib/org.scala-lang.scala-library-2.10.3.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/com.typesafe.play.sbt-link-2.2.2.jar:/usr/share/graylog2-web/lib/org.javassist.javassist-3.18.0-GA.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-exceptions-2.2.2.jar:/usr/share/graylog2-web/lib/com.typesafe.play.templates_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/com.github.scala-incubator.io.scala-io-file_2.10-0.4.2.jar:/usr/share/graylog2-web/lib/com.github.scala-incubator.io.scala-io-core_2.10-0.4.2.jar:/usr/share/graylog2-web/lib/com.jsuereth.scala-arm_2.10-1.3.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-iteratees_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/org.scala-stm.scala-stm_2.10-0.7.jar:/usr/share/graylog2-web/lib/com.typesafe.config-1.0.2.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-json_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-functional_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-datacommons_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/org.joda.joda-convert-1.3.1.jar:/usr/share/graylog2-web/lib/org.scala-lang.scala-reflect-2.10.3.jar:/usr/share/graylog2-web/lib/com.typesafe.netty.netty-http-pipelining-1.1.2.jar:/usr/share/graylog2-web/lib/org.slf4j.jul-to-slf4j-1.7.5.jar:/usr/share/graylog2-web/lib/org.slf4j.jcl-over-slf4j-1.7.5.jar:/usr/share/graylog2-web/lib/ch.qos.logback.logback-core-1.0.13.jar:/usr/share/graylog2-web/lib/ch.qos.logback.logback-classic-1.0.13.jar:/usr/share/graylog2-web/lib/com.typesafe.akka.akka-actor_2.10-2.2.0.jar:/usr/share/graylog2-web/lib/com.typesafe.akka.akka-slf4j_2.10-2.2.0.jar:/usr/share/graylog2-web/lib/org.apache.commons.commons-lang3-3.1.jar:/usr/share/graylog2-web/lib/com.ning.async-http-client-1.7.18.jar:/usr/share/graylog2-web/lib/oauth.signpost.signpost-core-1.2.1.2.jar:/usr/share/graylog2-web/lib/oauth.signpost.signpost-commonshttp4-1.2.1.2.jar:/usr/share/graylog2-web/lib/xerces.xercesImpl-2.11.0.jar:/usr/share/graylog2-web/lib/xml-apis.xml-apis-1.4.01.jar:/usr/share/graylog2-web/lib/javax.transaction.jta-1.1.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-java_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/org.yaml.snakeyaml-1.12.jar:/usr/share/graylog2-web/lib/org.hibernate.hibernate-validator-5.0.1.Final.jar:/usr/share/graylog2-web/lib/javax.validation.validation-api-1.1.0.Final.jar:/usr/share/graylog2-web/lib/org.jboss.logging.jboss-logging-3.1.1.GA.jar:/usr/share/graylog2-web/lib/com.fasterxml.classmate-0.8.0.jar:/usr/share/graylog2-web/lib/org.springframework.spring-context-3.2.3.RELEASE.jar:/usr/share/graylog2-web/lib/org.springframework.spring-core-3.2.3.RELEASE.jar:/usr/share/graylog2-web/lib/org.springframework.spring-beans-3.2.3.RELEASE.jar:/usr/share/graylog2-web/lib/org.reflections.reflections-0.9.8.jar:/usr/share/graylog2-web/lib/com.google.code.findbugs.jsr305-2.0.1.jar:/usr/share/graylog2-web/lib/javax.servlet.javax.servlet-api-3.0.1.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-cache_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/net.sf.ehcache.ehcache-core-2.6.6.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-java-ebean_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-java-jdbc_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/com.typesafe.play.play-jdbc_2.10-2.2.2.jar:/usr/share/graylog2-web/lib/com.jolbox.bonecp-0.8.0.RELEASE.jar:/usr/share/graylog2-web/lib/com.h2database.h2-1.3.172.jar:/usr/share/graylog2-web/lib/tyrex.tyrex-1.0.1.jar:/usr/share/graylog2-web/lib/org.avaje.ebeanorm.avaje-ebeanorm-3.2.2.jar:/usr/share/graylog2-web/lib/org.avaje.ebeanorm.avaje-ebeanorm-agent-3.2.1.jar:/usr/share/graylog`

##Clean graphite directory
    find /opt/graphite/storage/whisper -type f -mtime +120 -name \*.wsp -delete
    find /opt/graphite/storage/whisper -depth -type d -empty -delete

##Jenkins
    find /var/lib/jenkins/workspace/ -type f -mtime +120 -name \*.* -delete
    find /var/lib/jenkins/workspace/ -depth -type d -empty -delete

##Find top 10 biggest folders in current folder
    du -hsx * | sort -rh | head -10

##Linux
To find the largest 10 files (linux/bash):

    find . -type f -print0 | xargs -0 du | sort -n | tail -10 | cut -f2 | xargs -I{} du -sh {}

To find the largest 10 directories:

    find . -type d -print0 | xargs -0 du | sort -n | tail -10 | cut -f2 | xargs -I{} du -sh {}

Only difference is -type {d:f}.