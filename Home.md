# 启动hadoop
* start-dfs.sh 
** hadoop-daemon.sh start namenode
** hadoop-daemon.sh start datanode
** hadoop-daemon.sh start secondarynamenode
* start-yarn.sh
** yarn-daemon.sh start resourcemamager
** yarn-daemon.sh start nodemanager
* mr-jobhistory-daemon.sh start historyserver