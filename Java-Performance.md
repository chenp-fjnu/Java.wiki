# Wiki
Java 应用性能调优实践: https://www.ibm.com/developerworks/cn/java/j-lo-performance-tuning-practice/index.html

Java性能调优工具: http://www.cnblogs.com/timlearn/p/4088626.html

Java GC系列: http://www.importnew.com/13504.html

Java性能调优原则: http://www.cnblogs.com/lancidie/p/4439123.html

CAP原理与最终一致性 强一致性 透析: http://www.blogjava.net/hello-yun/archive/2012/04/27/376744.html

关于 JVM 命令行标志您不知道的 5 件事: https://www.ibm.com/developerworks/cn/java/j-5things11/

# Visual VM (All-in-One Java Troubleshooting Tool)
jvisualvm

jstat/jmap/jstack/jhat

# Unable to remotely connect to JMX via jvisualvm?

### Use JVM params:

-Dcom.sun.management.jmxremote

-Dcom.sun.management.jmxremote.port=[jmx port]

-Dcom.sun.management.jmxremote.local.only=false

-Dcom.sun.management.jmxremote.authenticate=false

-Dcom.sun.management.jmxremote.ssl=false

-Djava.rmi.server.hostname=[server ip from step 1]
