## 1. Cài đặt Java
+ Downloads Java
```
wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/7u79-b15/jdk-7u79-linux-x64.tar.gz"
```
+ Tạo một thư mục jvm
```
# mkdir /usr/lib/jvm/
```
+ Di chuyển vào thư mục jdk vừa downloads và chạy
```
# mv jdk1.7.0_x/ /usr/lib/jvm/jdk1.7.0_x
```
+ Cài đặt Java
```
# update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.7.0_x/jre/bin/java 0
```
+ Xét Java_Home
```
# nano /etc/environment
# JAVA_HOME="/usr/lib/jvm/jdk1.7.0_79"
```
+ Kiểm tra Java trên máy
```
$ source /etc/environment
$ java -version
```

## 2. Cài Ant 
+ Downloads Ant: https://ant.apache.org/bindownload.cgi

+ Giải nén và xét biến môi trường 
```
Thêm đường dẫn đến Ant: $ANT_HOME/bin
# nano /etc/environment
```
+ Kiểm tra ant trên máy
```
$ source /etc/environment
$ ant --version
```

## 3. Cài Hbase 
+ Downloads Hbase version 0.94.27: https://www.apache.org/dist/hbase/

+ Giaỉ nén Hbase
+ Thêm đường dẫn Java vào file $HBASE_HOME/conf/hbase-env.sh
```
export JAVA_HOME=/usr/lib/jvm/jdk1.7.0_79/
```
+ Thêm cấu hình vào file $HBASE_HOME/conf/hbase-site.xml
```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/rombk/Downloads/Crawler/Nutch/Data/tmp</value>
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
  <property>
    <name>hbase.rpc.timeout</name>
    <value>2592000000</value>
  </property>
</configuration>
```
+ Thêm cấu hình vào file  $HBASE_HOME/conf/regionservers
```
crawler.io
```
+ Thêm cấu hình vào /etc/hosts 
```
[IP] crawler.io
```
+ Đổi hostname
```
crawler.io
```
+ Chạy Hbase
```
$HBASE_ROOT/bin ./start hbase
```
+ Công web của hbase là : **60010**

## 4. Cài đặt elastich 
+ Downloads elastich 1.7:https://www.elastic.co/blog/elasticsearch-1-7-3-released
+ Giải nén
+ Chạy elastich
```
$ELASTICH_ROOT/bin ./elastich
```
+ Cổng  web elastich là:**9200**

## 5.Cài đặt apache-nutch-2.3
+ Downloads apache-nutch-2.3 và giải nén : http://nutch.apache.org/
+ Thêm cấu hình vào file NUTCH_ROOT/ivy/ivy.xml
```
<dependency org="org.apache.gora" name="gora-hbase" rev="0.5" conf="*->default" />
 ```
+ Thêm cấu hình vào file $NUCTH_ROOT/conf/gora.properties
```
gora.datastore.default=org.apache.gora.hbase.store.HBaseStore
```
+ Thêm cấu hình vào file $NUTCH_ROOT/conf/nutch_site.xml
```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
  <property>
    <name>plugin.folders</name>
    <value>plugins</value>
  </property>
  <property>
    <name>http.agent.name</name>
    <value>my name</value>
  </property>
  <property>
    <name>http.robots.agents</name>
    <value>my name</value>
  </property>
  <property>
    <name>storage.data.store.class</name>
    <value>org.apache.gora.hbase.store.HBaseStore</value>
  </property>
  <property>
    <name>plugin.includes</name>
    <value>protocol-http|protocol-httpclient|urlfilter-regex|parse-(html|tika|metatags)|index-(basic|anchor)|query-(basic|site|url)|summary-basic|scoring-opic|urlnormalizer-(pass|regex|basic)|indexer-elastic|index-(metadata|more|basic|anchor|metadata)</value>
  </property>
  <property>
    <name>db.ignore.external.links</name>
    <value>true</value>
  </property>
  <property>
    <name>elastic.host</name>
    <value>localhost</value>
  </property>
  <property>
    <name>elastic.index</name>
    <value>webpage</value>
  </property>
  <property>
    <name>http.accept.language</name>
    <value>en-us,en-gb,en;q=0.7,*;q=0.3,vi,vi-VN</value>
  </property>
  <property>
    <name>http.redirect.max</name>
    <value>2</value>
  </property>
  <property>
    <name>db.max.outlinks.per.page</name>
    <value>-1</value>
  </property>
  <property>
    <name>parser.skip.truncated</name>
    <value>false</value>
  </property>
  <property>
    <name>storage.crawl.id</name>
    <value></value>
  </property>
</configuration>
```
+ Thêm cấu hình vào file $NUTCH_ROOT/conf/hbase-site.xml
```
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:///home/rombk/Downloads/crawler/database</value>
  </property>
  <property>
    <name>hbase.cluster.distributed</name>
    <value>false</value>
  </property>
  <property>
    <name>hbase.zookeeper.quorum</name>
    <value>hbase.io</value>
  </property>
  <property>
    <name>zookeeper.znode.parent</name>
    <value>/hbase-unsecure</value>
  </property>
  <property>
    <name>hbase.rpc.timeout</name>
    <value>2592000000</value>
  </property>
</configuration>
```
+ Chạy các lệnh sau để build nutch
```
$ ant eclipse -verbose
$ ant runtime
```
+ Crawler với Nutch
```
file:///home/rombk/Downloads/crawler/seed/urls
Inject : ./nutch inject file:///home/rombk/Downloads/crawler/seed/urls
Generate : ./nutch generate -topN 10
Fetch : ./nutch fetch -all
Parse : ./nutch parse -all
Updatedb : ./nutch updatedb -all
Index : ./nutch index -all
```

## Note
![](https://cdn-enterprise.discourse.org/elastic/uploads/default/original/2X/3/318f4161463e107bce23e296704aa27525e0e585.png)
+ https://discuss.elastic.co/t/kibana-version-for-elasticsearch-1-7-5/45219/2

## Tham khảo
+ http://wiki.apache.org/nutch/Presentations?action=AttachFile&do=get&target=apachecon09.pdf










