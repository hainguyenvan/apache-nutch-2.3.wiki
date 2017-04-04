### 1. Cấu hình **Hbase**
+ Sử dụng **hbase-0.98.8-hadoop2**
+ Cấu hình mọi thứ như phiên bản **hbase-0.94.27**
+ Cấu hình file **jhbase-site.xml**
```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/rombk/Downloads/ApacheNutch-2.3.1/data</value>
  </property>
  <property>
    <name>hbase.cluster.distributed</name>
    <value>false</value>
  </property>
  <property>
    <name>hbase.zookeeper.quorum</name>
    <value>crawler.io</value>
  </property>
  <property>
    <name>zookeeper.znode.parent</name>
    <value>/hbase-unsecure</value>
  </property>
</configuration>
```

### 2. Elasticsearch 1.7.5

### 3. Kibana 4.1.1

### 4. Apache Nutch 2.3.1
+ Cấu hình mọi thứ như phiên bản **Apache nutch 2.3**
+ Cấu hình file **$NUTCH-ROOT/conf/ivy/ivy.xml**
```
<dependency org="org.apache.gora" name="gora-core" rev="0.6.1" conf="*->default"/>
<dependency org="org.apache.gora" name="gora-hbase" rev="0.6.1" conf="*->default" />
<dependency org="org.apache.hbase" name="hbase-common" rev="0.98.8-hadoop2" conf="*->default" />
```



