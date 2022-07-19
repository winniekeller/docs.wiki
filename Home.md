## 系统概设
* [系统概设](https://github.com/winniekeller/docs/wiki/design)

## 数据库设计
* [数据库](https://github.com/winniekeller/medical-cloud-service/blob/develop/src/main/resources/tables.sql)

## API说明

### API列表
* [管理端API](https://github.com/winniekeller/docs/wiki/api-web)
* [PC端API](https://github.com/winniekeller/docs/wiki/api-pc)

### 公共说明
* id 生成规范

| 字段 | 生成规则 | 说明 |
| --- | --- | --- |
| hospital id | hospital_{MD5(UUID)} | 院区 id |
| department id | dept_{MD5(UUID)} | 部门 id |
| team id | team_{MD5(UUID)} | 协作组 id  |
| manager id | manager_{MD5(UUID)} | 管理端用户 id |
| operate log id | log_{MD5(UUID)} | 操作日志 |
| file id | file_{MD5(UUID)} | 文件 id |
| manager token | t_{MD5(UUID)} | 管理端 token |
| pc token | t_{MD5(UUID)} | pc 端 token |

* 协作码生成方法-Cooperation Code

1. 0~1bit：year % 4
2. 2~5bit：month % 16
3. 6~10bit：day % 32
4. 11~15bit：hour % 32
5. 16~21bit：minutes % 64
6. 22~28bit：自增 id % 128，[0,127]
7. 29~30bit：机器编号，支持 4 台 server

数字范围是：0~4294967295。

> 说明：由于协作码要经常更新，可以开启一个定时器每周更新一次，更新的时候，更新100条记录，然后等待3分钟再更新下一批。

* 管理端返回码参考

| 返回码 | 说明 |
| --- | --- |
| 0 | OK |

* PC端返回码参考

| 返回码 | 说明 |
| --- | --- |
| 0 | OK |

## 部署
* Nginx 配置

* 管理端部署

* PC端部署
