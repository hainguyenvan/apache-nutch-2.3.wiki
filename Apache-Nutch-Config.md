+ Cấu hình độ sâu
```
<property>
  <name>generate.max.distance</name>
  <value>-1</value>
  <description>The maximum distance of an URL that the generator is allowed
  to select for fetch. The distance is the smallest number of nodes (shortest path)
  of an URL from the original injected URL. (Injected URLs have distance 0).
  </description>
</property>
```
+ Cấu hình số lượng **URL** tối đa được sinh ra trên một link
```
<property>
  <name>generate.max.count</name>
  <value>-1</value>
  <description>The maximum number of urls in a single
  fetchlist.  -1 if unlimited. The urls are counted according
  to the value of the parameter generator.count.mode.
  </description>
</property>
```