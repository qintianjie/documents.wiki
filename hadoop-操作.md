# 日志查看
```
hdfs oev -i hadoop_data/namenode/current/edits_0000000000000005206-0000000000000005207 -o edits.xml
vim edits.xml

hdfs oiv -i hadoop_data/namenode/current/fsimage_0000000000000005449 -o fsimage.txt
```