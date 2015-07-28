Installing ActiveMQ on Ubuntu

Tested with Version 5.11.1

```
cd /opt
wget https://repository.apache.org/content/repositories/releases/org/apache/activemq/apache-activemq/5.11.1/apache-activemq-5.11.1-bin.tar.gz
tar zxvf apache-activemq-5.11.1-bin.tar.gz
cd apache-activemq-5.11.1/bin
chmod 755 activemq
ln -snf  /opt/apache-activemq-5.11.1/bin/activemq /etc/init.d/activemq
sudo service activemq start
```

For production environment consider running activeMQ with its own user as explained [here](http://activemq.apache.org/unix-shell-script.html#UnixShellScript-Runningactivemqasaunixdaemon).