## 启动前配置文件mongo.conf
* 修改配置文件/etc/mongo.conf 常用配置`dbpath='数据储存位置', logpath='日志路径',auth='是否认证'，port='开启端口'`
## 启动mongo
* 这是其中一种启动方式必须有(--dbpath,--logpath)或(-f[--config] mongo.conf)，--fork后台启动方式, --rest开启http用户界面在http://localhost:28017/ 打开用户界面
    * `mongod --config /etc/mongodb.conf --fork` 
* 启动web页面 http://localhost:27017/ 看服务是否启动(并没神魔用)
## mongo可视化工具
* https://github.com/mrvautin/adminMongo
## mongo命令
* 
* 
* 
* 
* 
* 
* 
## pymongo命令
* 连接mongo`client = pymongo.MongoClient(host='127.0.0.1', port=27017)` 
* 操作cr_datadb数据库 `db = client['cr_data']`
* 操作weibo_wave集合 `coll = db['weibo_wave']`
* 
* 
* 