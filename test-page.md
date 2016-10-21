

接口列表
===

|    接口名        | HTTP方法  |  权限    |                  URL                   |
| ------------    | -------- | ------  | -------------------------------         |  
| 获取上传token     | GET     | user     | [/tokens/{userName}](#tokens_get)       |
| 获取用户的文件列表 | GET     | user     | [/users/{userName}/files](#user_files_get)    |

接口
<a href="" id="tokens_get" name="tokens_get"></a>
===

    /tokens/{userName}


描述
===

    用于获取上传权限的token

参数列表
===

|    参数名     | 必要 |   类型    |                  描述                    |
| ------------ | -------- | ------ | --------------------------------------  |
| {userName}     |  Y  | int    | 需要查询数据的cubeID |





返回值
===

    {
        "code" : 0,
        "msg" : "success",
        "result": {
          "token":"xxxxxxxxxxxxx",
          "expires":123423949238
        }
    }

例子
===
1、成功获取token
---
###### URL

    /tokens/huanghongqiang

###### 说明

    获取用户名为huanghongqiang的上传token

###### 返回值

    {
      "code" : 0,
      "msg" : "success",
      "result": {
        "token":"xxxxxxxxxxxxx",
        "expires":123423949238
      }
    }

2、获取token失败
---

###### URL

    /tokens/huanghongqiang

###### 说明

        获取用户名为huanghongqiang的上传token

###### 返回值

    {
      "code" : -1,
      "msg" : "failure user not yet activated",
      "result": {}
    }

接口
<a href="" id="user_files_get" name="user_files_get"></a>
===

    /tokens/{userName}


描述
===

    用于获取上传权限的token

参数列表
===

|    参数名     | 必要 |   类型    |                  描述                    |
| ------------ | -------- | ------ | --------------------------------------  |
| {userName}     |  Y  | int    | 需要查询数据的cubeID |





返回值
===

    {
        "code" : 0,
        "msg" : "success",
        "result": {
          "token":"xxxxxxxxxxxxx",
          "expires":123423949238
        }
    }

例子
===
1、成功获取token
---
###### URL

    /tokens/huanghongqiang

###### 说明

    获取用户名为huanghongqiang的上传token

###### 返回值

    {
      "code" : 0,
      "msg" : "success",
      "result": {
        "token":"xxxxxxxxxxxxx",
        "expires":123423949238
      }
    }

2、获取token失败
---

###### URL

    /tokens/huanghongqiang

###### 说明

        获取用户名为huanghongqiang的上传token

###### 返回值

    {
      "code" : -1,
      "msg" : "failure user not yet activated",
      "result": {}
    }
