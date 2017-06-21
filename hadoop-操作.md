# 日志查看
```
hdfs oev -i hadoop_data/namenode/current/edits_0000000000000005206-0000000000000005207 -o edits.xml
vim edits.xml

hdfs oiv -i hadoop_data/namenode/current/fsimage_0000000000000005449 -o fsimage.txt

hdfs oiv -i hadoop_data/namenode/current/fsimage_0000000000000005449 -p XML -o fsimage.xml

hdfs oiv -i hadoop_data/namenode/current/fsimage_0000000000000005449 -o fsimage.fd -p FileDistribution maxSize 1000 step 5 
```