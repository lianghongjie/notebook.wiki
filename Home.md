## 启动hadoop
* start-dfs.sh 
    * `hadoop-daemon.sh start namenode`
    * `hadoop-daemon.sh start datanode`
    * `hadoop-daemon.sh start secondarynamenode`
## 启动yarn
* start-yarn.sh
    * `yarn-daemon.sh start resourcemamager` 
    * `yarn-daemon.sh start nodemanager`
## 启动历史记录
* mr-jobhistory-daemon.sh start historyserver
## hive
* 启动hive
    * 'hive'
* 操作hive
    * 创建表`create table test(id int, name char(20));`
    * 删除表`drop table 'table_name';`
    * 高级查询语句
        * 1.
        * 2.
        * 3.
        * 4.
        * 5.
    * 从本地csv文件导入hive
        * `create table 'table_name'(id int, name sting) row format delimited fields terminated by '\t' stored as textfile;`
        * `load data local inpath 'local path' into table 'table_name';`
## yarn web端口
* web端口 http://hjliang-pc:8088/cluster
## scrapyd web端口
* http://127.0.0.1:6800/
