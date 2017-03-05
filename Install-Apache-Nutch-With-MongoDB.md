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
$ nano /etc/environment
JAVA_HOME="/usr/lib/jvm/jdk1.7.0_79"
```
+ Kiểm tra java trên máy
```
$ source /etc/environment
$ java --version
```

## 2. Cài Ant 
+ Downloads Ant:  https://ant.apache.org/bindownload.cgi
+ Giải nén và xét biến môi trường 
```
Thêm đường dẫn đến Ant: $ANT_HOME/bin
# nano /etc/environment
```
+ Kiểm tra Ant trên máy
```
$ source /etc/environment
$ ant --version
```

## 3. Cài đặt elastich 
+ Downloads elastich 1.7 : https://www.elastic.co/blog/elasticsearch-1-7-3-released
+ Giải nén
+ Chạy elastich
```
$ ELASTICH_ROOT/bin ./elastich
```
+ Cổng  web elastich là:**9200**

## 4. Cài đặt MongoDB
+ Cài đặt mongo
```
# apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/debian wheezy/mongodb-org/3.0 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
# apt-get update
# apt-get install -y mongodb-org
```
+ Cấu hình hosts
```
[IP] mongo.io
```
+ Kiểm tra mongo trên máy
```
$ mongod --version
```

## 4.Cài đặt apache-nutch-2.3
+ Downloads apache-nutch-2.3 và giải nén : http://nutch.apache.org/

+ Them cau hinh vao file NUTCH_ROOT/ivy/ivy.xml
```
<dependency org="org.apache.gora" name="gora-mongodb" rev="0.5" conf="*->default" />
```
+ Them cau hinh vao file $NUCTH_ROOT/conf/gora.properties
```
gora.datastore.default=org.apache.gora.mongodb.store.MongoStore
gora.mongodb.override_hadoop_configuration=false
gora.mongodb.mapping.file=/gora-mongodb-mapping.xml
gora.mongodb.servers=mongo.io:27017
gora.mongodb.db=webpage
```
+ Them cau hinh vao file $NUTCH_ROOT/conf/nutch_site.xml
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
    <value>org.apache.gora.mongodb.store.MongoStore</value>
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
+ Chay cac lenh sau de build nutch
```
$ ant eclipse -verbose
$ ant runtime
```
+ Crawler voi nutch
```
file:///home/rombk/Downloads/crawler/seed/urls
Inject : ./nutch inject file:///home/rombk/Downloads/crawler/seed/urls
Generate : ./nutch generate -topN 10
Fetch : ./nutch fetch -all
Parse : ./nutch parse -all
Updatedb : ./nutch updatedb -all
Index : ./nutch index -all
```

# Chú ý
+ Nutch 2.3.1 không thể kết nối được với mongo khi chạy từ intellij mà vẫn kết nối được khi chạy từ runtime.Do thư viện gora mà nutch 2.3.1

# Tham khảo
+ http://wiki.apache.org/nutch/Presentations?action=AttachFile&do=get&target=apachecon09.pdf









