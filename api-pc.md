## Rest接口
### 科室登录

* 登录接口

```
POST /user/login
{
    "hospitalId": "hospital_827ccb0eea8a706c4c34a16891f84e7b",
    "deptId": "dept_827ccb0eea8a706c4c34a16891f84e7b"
}
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "token": "t_79823c416ecfacd95",
        "hospitalId": "hospital_827ccb0eea8a706c4c34a16891f84e7b",
        "hospitalName": "浙一",
        "deptId": "dept_827ccb0eea8a706c4c34a16891f84e7b",
        "deptName": "心血管科室",
        "videoAccount": "",
        "videoToken": ""
    }
}
```

* 获得音视频账号

> 说明：刷新一下 token。

```
GET /user/video
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "videoAccount": "",
        "videoToken": ""
    }
}
```

### 获取科室列表

* 获得科室列表接口

```
GET /dept/list
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "list": [
            {
                "deptId": "",
                "deptName": ""
            }
        ]
    }
}
```

### 协作组管理

* 创建协作组

```
POST /teams
{
    "teamName": "",
    "deptIds": []
}

Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "teamId": "",
        "teamName": "",
        "deptList": [
            {
                "deptId": "",
                "deptName": ""
            }
        ]
    }
}
```

* 编辑协作组

```
PUT /teams/{teamId}
{
    "teamName": "",
    "deptIds": []
}

Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "teamId": "",
        "teamName": "",
        "deptList": [
            {
                "deptId": "",
                "deptName": ""
            }
        ]
    }
}
```

* 删除协作组

```
DELETE /teams/{teamId}
 
Response:
{
    "code": 0,
    "msg": "OK"
}
```

* 查询协作组

```
GET /teams
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "total": 10,
        "list": [
            {
                "teamId": "",
                "teamName": "协作组1",
                "list": [
                    {
                        "deptId": "",
                        "deptName": ""
                    }
                ]
            },
            {
                "teamId": "",
                "teamName": "协作组2",
                "list": [
                    {
                        "deptId": "",
                        "deptName": ""
                    }
                ]
            }
        ]
    }
}
```

### 发起/预约会议

* 发起和预约会议接口

```
POST /meeting
{
   "host": "dept_001", // 如果不传，表示是当前登录科室
   "subject": "会议名", // 前端，用户不填写则可以默认一个
   "password": "xxx", // 可以不传，则表示没有密码
   "type": 1, // 1是快速；3是预约; type=3 的时候需要传起止时间
   "joinDeptIds": ["dept_xxx", "dept_yyy"],
   "startTime": 1654136043454,
   "endTime": 1654136044000
}
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "meetingId": ""
    }
}
```

### 会议历史

* 获取可用会议列表

```
GET /meeting/list

Response:
{
    "code": 0,
    "msg": "",
    "data": {
        "total": 7,
        "list": [
            {
                "meetingUniqueId": 1173295,
                "meetingId": "440043966",
                "subject": "你好",
                "startTime": 1654136043454,
                "endTime": 1654157643000,
                "password": "",
                "status": 1, // 会议的状态：0.无效，1.未开始，2.进行中，3.已终止，4.已取消，5.已回收
                "deptId": "",
                "deptName": "",
                "type": 1  // 1是快速；3是预约;
            }
        ]
    }
}
```

* 获取可下载录屏列表

```
```

### 获取科室状态

* 查询科室状态

```
GET /dept/status
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "list": [
            {
                "deptId": "",
                "status": 0 // 0-当前用户空闲；1-当前用户在会议中；2-当前用户离线
            }
        ]
    }
}
```

## Websocket接口

| 消息类型 | 说明 |
| --- | --- |
| heart | 心跳 |
| push_dept_status | 推送科室状态 |
| push_join | 推送会议加入 |
| push_logout | 推送登出  |

### websocket连接相关

```
建立连接 onopen：ws//{域名/IP:port}/api/wss/{token}  

关闭连接 onclose  

接收消息 onmessage
```

### 客户端心跳（client -> server）

```
{
    "action": "heart",
    "data": {
        "status": 0 // 0-当前用户空闲；1-当前用户在会议中；2-当前用户离线
    }
}
```

### 推送科室所处状态（server -> client）

```
{   
    "action": "push_dept_status",   
    "data": {        
        "deptId": "dept_xxx",    
        "status": 0 // 0-当前用户空闲；1-当前用户在会议中；2-当前用户离线    
    }
}
```

### 通知客户端加入会议（server -> client）

```
{
    "action": "push_join",
    "data": {
        "meetingId": "123456789"
    }
}
```

### 通知退出（server -> client）

```
{
    "action": "push_logout"
}
```