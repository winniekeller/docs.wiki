## 接口说明

* 根路由：``/manage``。
* token：xxx。

## 验证码方案

参考：[EasyCaptcha](https://gitee.com/ele-admin/EasyCaptcha)。

## 登录接口

* 登录接口

```
POST /login
{
    "name": "admin",
    "pwd": "827ccb0eea8a706c4c34a16891f84e7b",
    "code": "1234"
}
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "name": "admin",
        "desc": "智慧医院管理员",
        "hospitalId": "hospital_827ccb0eea8a706c4c34a16891f84e7b",
        "email": "138888888888@mail.com",
        "phone": "138888888888"
    }
}
```

输入参数：

| 字段 | 类型 | 是否必须 | 说明 |
| --- | --- | --- | --- |
| name | string | 是 | 用户名 |
| pwd | string  | 是 |登陆密码，注意这里需要用 sha256（为64位的字符串）加密 |
| code | string  | 是 |验证码 |

输出参数：

| 字段       | 类型 | 是否必须 | 说明                   |
|----------| --- | --- |----------------------|
| name     | string | 是 | 用户名                  |
| desc     | string  | 是 | 用户描述                 |
| hospitalId | string  | 是 | 院区，当传 ALL 时为分管所有院区|
| email    | string  | 是 | 用户的 email            |
| phone    | string  | 是 | 用户电话                 |

## 科室管理

* 创建科室

```
POST /department
{
    "name": "心脏内科",
    "desc": "心脏内科",
    "hospitalId": "hospital_827ccb0eea8a706c4c34a16891f84e7b",
    "owner": "张三",
    "phone": "138888888888"
}
```

输入参数：

| 字段       | 类型 | 是否必须 | 说明       |
|----------| --- | --- |----------|
| name     | string | 是 | 科室名称     |
| desc     |string  | 是 | 科室描述     |
| hospitalId |string  | 是 | 所属院区的 id |
| owner    |string  | 是 | 科室责任人    |
| phone    |string  | 是 | 责任人电话    |

输出参数：无。

* 修改科室

```
PUT /department/:departmentId
{
    "name": "心脏内科",
    "desc": "心脏内科",
    "owner": "张三",
    "phone": "138888888888"
}
```

输入参数：

| 字段           | 类型 | 是否必须 | 说明       |
|--------------| --- | --- |----------|
| departmentId | string | 是 | 科室名 id   |
| name         | string | 是 | 科室名称     |
| desc         | string  | 是 | 科室描述     |
| owner        | string  | 是 | 科室责任人    |
| phone        | string  | 是 | 责任人电话    |

输出参数：无。

* 删除科室

```
DELETE /department/:departmentId
```

输入参数：

| 字段     | 类型 | 是否必须 | 说明       |
|--------| --- | --- |----------|
| departmentId   | string | 是 | 科室名 id   |

* 查询科室列表

```
GET /department
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "list": [
            {
                "id": "department_827ccb0eea8a706c4c34a16891f84e7b",
                "name": "心脏内科",
                "desc": "心脏内科",
                "tenantId": "hospital_827ccb0eea8a706c4c34a16891f84e7b",
                "tenantName": "智慧医院",
                "owner": "张三",
                "phone": "138888888888"
            }
        ]
    }
}
```

输入参数：无。

输出参数：

| 字段         | 类型 | 是否必须 | 说明       |
|------------| --- | --- |----------|
| id         | string | 是 | 科室 id    |
| name       | string | 是 | 科室名称     |
| desc       |string  | 是 | 科室描述     |
| tenantId   |string  | 是 | 所属园区的 id |
| tenantName |string  | 是 | 所属园区的名字  |
| owner      |string  | 是 | 科室责任人    |
| phone      |string  | 是 | 责任人电话    |

## 用户管理
> 注意：只有全局管理可以使用相关功能。

* 创建用户

```
POST /user
{
    "name":"管理员",
    "desc":"智慧医院管理员",
    "tenantId":"tenant_827ccb0eea8a706c4c34a16891f84e7b",
    "email":"138888888888@mail.com",
    "phone":"138888888888"
    "pwd":"827ccb0eea8a706c4c34a16891f84e7b"
}
```

输入参数：

| 字段       | 类型 | 是否必须 | 说明                   |
|----------| --- | --- |----------------------|
| name     | string | 是 | 用户名                  |
| desc     |string  | 是 | 用户描述                 |
| tenantId |string  | 是 | 分管园区，当传 ALL 时为分管所有园区 |
| email    |string  | 是 | 用户的 email            |
| phone    |string  | 是 | 用户电话                 |
| pwd      |string  | 是 | 用户密码，注意需要md5加密       |

输出参数： 无。

* 修改用户

```
PUT /user/:userId
{
    "name":"管理员",
    "desc": "智慧医院管理员",
    "tenantId": "tenant_827ccb0eea8a706c4c34a16891f84e7b",
    "email": "138888888888@mail.com",
    "phone": "138888888888",
    "pwd": "827ccb0eea8a706c4c34a16891f84e7b"
}
```

输入参数：

| 字段       | 类型 | 是否必须 | 说明                   |
|----------| --- | --- |----------------------|
| userId   | string | 是 | 用户 id                |
| name     | string | 是 | 用户名                  |
| desc     | string  | 是 | 用户描述                 |
| tenantId | string  | 是 | 分管园区，当传 ALL 时为分管所有园区 |
| email    | string  | 是 | 用户的 email            |
| phone    | string  | 是 | 用户电话                 |
| pwd      | string  | 是 | 用户密码，注意需要md5加密       |

输出参数：无。

* 删除用户

```
DELETE /user/:userId
```

输入参数：

| 字段       | 类型 | 是否必须 | 说明                  |
|----------| --- | --- |---------------------|
| userId   | string | 是 | 用户 id               |

输出参数：无。

* 查询所有用户

```
GET /user
 
Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "list": [
            {
                "id": "user",
                "name": "管理员",
                "desc": "智慧医院管理员",
                "tenantId": "tenant_827ccb0eea8a706c4c34a16891f84e7b",
                "tenantName": "智慧医院",
                "email": "138888888888@mail.com",
                "phone":"138888888888",
                "pwd":"827ccb0eea8a706c4c34a16891f84e7b"
            }
        ]
    }
}
```

输入参数：无。

输出参数：

| 字段       | 类型 | 是否必须 | 说明                   |
|----------| --- | --- |----------------------|
| id       | string | 是 | 用户 id                |
| name     | string | 是 | 用户名                  |
| desc     | string  | 是 | 用户描述                 |
| tenantId | string  | 是 | 分管园区，当传 ALL 时为分管所有园区 |
| email    | string  | 是 | 用户的 email            |
| phone    | string  | 是 | 用户电话                 |
| pwd      | string  | 是 | 用户密码，注意需要md5加密       |

## 会议日志

* 查询会议日志

```
GET /meeting
Parameter: startTime=1657954133000&endTime=1657954133000&subject=会议主题&host=张三

Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "list": [
            {
                "id": "meeting_827ccb0eea8a706c4c34a16891f84e7b",
                "subject": "会议主题",
                "starTime": "智慧医院管理员",
                "endTime": "tenant_827ccb0eea8a706c4c34a16891f84e7b",
                "host": "智慧医院",
                "duration": 1657954133000,
                "join": "智慧医院-心内科,智慧院区-内科"
            }
        ]
    }
}
```

输入参数：

| 字段       | 类型 | 是否必须 | 说明                   |
|----------| --- | --- |----------------------|
| startTime | date | 是 | 查询的起始时间  |
| endTime | date | 是 | 查询的结束时间 |
| subject | string | 是 | 会议的主题   |
| host | string | 是 | 会议的主持人 |

输出参数：

| 字段        | 类型     | 是否必须 | 说明        |
|-----------|--------| --- |-----------|
| id        | string | 是 | 会议号       |
| startTime | date   | 是 | 会议开始时间    |
| endTime   | date   | 是 | 会议的结束时间   |
| duration  | int    | 是 | 会议持续时间，毫秒 |
| join      | string | 是 | 会议参与者     |
| subject   | string | 是 | 会议的主题     |
| host      | string | 是 | 会议的主持人    |

## 操作日志

* 查询操作日志

```
GET /log
Parameter: startTime=1657954133000&endTime=1657954133000&ip=127.0.0.1&userId=user_user_827ccb0eea8a706c4c34a16891f84e7b

Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "list": [
            {
                "time": 1657954133000,
                "userId": "user_827ccb0eea8a706c4c34a16891f84e7b",
                "userName": "张三",
                "operate": "登陆系统",
                "ip": "127.0.0.1"
            }
        ]
    }
}
```

输入参数：

| 字段        | 类型 | 是否必须 | 说明      |
|-----------| --- | --- |---------|
| startTime | date | 是 | 查询的起始时间 |
| endTime   | date | 是 | 查询的结束时间 |
| ip        | string | 是 | 操作者 ip  |
| userId      | string | 是 | 操作者 id  |

输出参数：

| 字段       | 类型     | 是否必须 | 说明     |
|----------|--------| --- |--------|
| time     | date   | 是 | 操作时间   |
| userId   | string | 是 | 操作人 id |
| userName | string | 是 | 操作人姓名  |
| operate | string | 是 | 具体操作   |
| ip     | string | 是 | 操作ip   |

## 园区管理

> 说明：只有全局管理员可以使用下面的接口。

* 创建院区

```
POST /tenant
{
    "name":"管理员",
    "desc":"智慧医院管理员",
    "logo": "file_827ccb0eea8a706c4c34a16891f84e7b"
}
```

输入参数：

| 字段     | 类型     | 是否必须 | 说明              |
|--------|--------| --- |-----------------|
| name   | string | 是 | 院区名称            |
| desc   | string | 是 | 院区描述            |
| log    | string | 是 | 院区的logo文件 |

输出参数：无。

* 修改院区

```
PUT /tenant/:tenantId
{
    "name":"管理员",
    "desc":"智慧医院管理员",
    "logo": "file_827ccb0eea8a706c4c34a16891f84e7b"
}
```

输入参数：

| 字段       | 类型     | 是否必须 | 说明             |
|----------|--------| --- |----------------|
| tenantId | string | 是 | 院区 id          |
| name     | string | 是 | 院区名称           |
| desc     | date   | 是 | 院区描述           |
| logo     | string | 是 | 院区的 logo 文件 id |

输出参数：无。

* 删除院区

```
DELETE /tenant/:tenantId
```

输入参数：

| 字段  | 类型     | 是否必须 | 说明        |
|-----|--------| --- |-----------|
| tenantId | string | 是 | 院区 id     |

输出参数：无。

* 查看院区

```
GET /tenant

Response:
{
    "code": 0,
    "msg": "OK",
    "data": {
        "list":[
            {
                "id": "tenant_827ccb0eea8a706c4c34a16891f84e7b"
                "name": "智慧院区",
                "desc": "智慧院区",
                "logo": "file_827ccb0eea8a706c4c34a16891f84e7b",
                "craeteTime": 1657954133000
            }
        ]
    }
}
```

输入参数：无。

输出参数：

| 字段         | 类型     | 是否必须 | 说明             |
|------------|--------| --- |----------------|
| id         | string | 是 | 院区 id          |
| name       | string | 是 | 院区名称           |
| desc       | string | 是 | 院区描述           |
| logo       | string | 是 | 院区的 logo 文件 id |
| createTime | date   | 是 | 创建时间           |

## 系统设置

> 说明：只有全局管理员可以使用下面的接口。

* 上传文件

```
POST /file
{
    "file":file
}

Response:
{
    "id": "file_827ccb0eea8a706c4c34a16891f84e7b"
}
```

输入参数：

| 字段         | 类型     | 是否必须 | 说明             |
|------------|--------| --- |----------------|
| file | file | 是 | 文件二进制内容 |

输出参数：

| 字段  | 类型     | 是否必须 | 说明    |
|-----|--------| --- |-------|
| id  | string | 是 | 文件 id |

* 查看文件

```
GET /file/:fileId
```

输入参数：

| 字段         | 类型     | 是否必须 | 说明             |
|------------|--------| --- |----------------|
| fileId | file | 是 | 要查询的文件 id |

输出参数：二进制文件。

* 查看系统设置

```
GET /config
 
Response:
{
    "name": "管理员",
    "logo": "file_827ccb0eea8a706c4c34a16891f84e7b"
}
```

输入参数：无。

输出参数：

| 字段         | 类型     | 是否必须 | 说明             |
|------------|--------| --- |----------------|
| name       | string | 是 | 系统名称           |
| logo       | string | 是 | 系统logo         |

* 修改系统设置

```
PUT /config
{
    "name": "管理员",
    "logo": "file_827ccb0eea8a706c4c34a16891f84e7b"
}
```

输入参数：

| 字段         | 类型     | 是否必须 | 说明             |
|------------|--------| --- |----------------|
| name       | string | 是 | 系统名称           |
| logo       | string | 是 | 系统logo         |

输出参数：无。