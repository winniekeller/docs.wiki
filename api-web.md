# 接口约定

根路由：``/manage``



# 登陆接口

## 验证码方案

参考：[EasyCaptcha](https://gitee.com/ele-admin/EasyCaptcha)

## 登陆接口

```
POST /login
request body:
{
    "name":"admin",
    "pwd":"827ccb0eea8a706c4c34a16891f84e7b",
    "code":"7886"
}
```

| 字段 | 类型 | 是否必须 | 说明 |
| --- | --- | --- | --- |
| name | string | 是 | 用户名 |
| pwd |string  | 是 |登陆密码，注意这里需要用md5加密 |
| code |string  | 是 |验证码 |

## 科室管理

## 用户管理

## 会议日志

## 操作日志

## 园区管理

## 系统设置