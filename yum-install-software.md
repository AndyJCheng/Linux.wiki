install java
vi  /etc/profile

将下面的三行粘贴到 /etc/profile   中：
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.51.x86_64
export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$PATH:$JAVA_HOME/bin

保存关闭，后，执行：source  /etc/profile  #让设置立即生效。

在输入以下命令，来确认这三个变量是否设成了我们想要的：

[root@~]# echo $JAVA_HOME
[root@ ~]# echo $CLASSPATH
[root@ ~]# echo $PATH