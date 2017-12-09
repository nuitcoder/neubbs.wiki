# 目录
+ [测试账号](#测试账号)
+ [账号](#账号)
  + [登录](#登录)
  + [注销](#注销)
  + [注册](#注册)
  + [修改密码](#修改密码)
  + [修改邮箱](#修改邮箱)
  + [账户激活](#账户激活)
  + [激活账户](#激活账户)
  + [图片验证码](#图片验证码)
  + [检查验证码](#检查验证码)
  + [忘记密码](#忘记密码)
  + [获取用户信息](#获取用户信息)
  + [获取用户激活状态](#获取用户激活状态)

+ [话题](#话题)
  + [获取话题信息](#获取话题信息)
  + [获取话题列表](#获取话题列表)
  + [获取回复信息](#获取回复信息)
  + [获取话题总页数](#获取话题总页数)
  + [获取所有话题分类](#获取所有话题分类)
  + [发布话题](#发布话题)
  + [发布回复](#发布回复)
  + [删除话题](#删除话题)
  + [删除回复](#删除回复)
  + [修改话题内容](#修改话题内容)
  + [修改回复内容](#修改回复内容)

+ [统计](#统计)
  + [访问人数](#访问人数)
  + [登录人数](#登录人数)

+ [文件](#文件)
  + [上传用户头像](#上传用户头像)

## 测试账号
+ ahonn-123456
+ AnAndroidXiang-123456
+ kayye-123456
+ topLynch-123456
+ Nancyshan-123456
+ suvan-123456

## 账号

### 登录
```
requestUrl = "http://localhost:8080/api/account/login"
method = "POST"
authentication:
prompt: username（支持用户名 or 邮箱[必须符合格式] 登录）

request-body {
    " {"username":"","password":""} "   //JSON String
}
response{
    success: true,
    message: ""
    model:{
            "authentication": "",    //JWT token
    }
}
```

### 注销
```
requestUrl = "http://localhost:8080/api/account/logout"
method = "GET"
authentication: @LoginAuthentication   //登录验证
prompt：用户需登录，才能注销

response {
    success: true,
    message: "",
    model: []
}
```

### 注册
```
requestUrl = "http://localhost:8080/api/account/register"
method = "POST"

request-body {
     " {"username":"","password":"","email":""} "  //JSON String
}
response {
    success: true,
    message: "",
    model:{
            "username": "",      //用户名
            "email": "",         //邮箱
            "sex": "",           //性别
            "birthday": "",      //出生年月日
            "position": "",      //所在地
            "description": "",   //描述
            "avator": "",        //用户头像地址（默认头像 http 地址）  
            "state": ,           //int，激活状态
            "createtime": ""     //注册时间
    }
}
```

### 修改密码
```
requestUrl = "http://localhost:8080/api/account/update-password"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation 

request-body {
   " {"username":"","password":""} "    //JSON String
}
response {
    success: true,
    message: "",
    model: ""
}
```

### 修改邮箱
```
requestUrl = "http://localhost:8080/api/account/update-email"
method = "POST"
authentication: @LoginAuthorization

request-body {
   " {"username":"","email":""} "     //JSON String
}
response {
    success: true,
    message: "",
    model: []
}
```

### 账户激活
```
requestUrl = "http://localhost:8080/api/account/activate"
method = "POST"
prompt： 同用户发送激活邮件间隔 60s，重复调用接口会提示 {success: false; message: wait for timer; model: {...} }
         且出现 $.model.timer，表示同用户下次发送邮件剩余时间

request-body {
   " {"email":""} "         //JSON String
}
response {
    success: true,
    message: "",
    model: {
       timer: ;   //int,用户下次可发送邮件倒计时（60s 间隔）
    }
}
```


### 激活账户
```
requestUrl = "http://localhost:8080/api/account/validate"
method = "GET"

request-params {
    token: ""
}
response {
    success: true,
    message: "",
    model: []
}
```

### 图片验证码
```
requestUrl = "http://localhost:8080/api/account/captcha"
method = "GET"
prompt： 页面会生成图片验证.jpeg, 并 session 储存相应验证码文本

response-image {
   captcha.jpeg  //图片验证码
}
```

### 检查验证码
```
requestUrl = "http://localhost:8080/api/account/check-captcha"
method = "GET"

request-params {
    captcha: ""    //输入验证码文本（根据 captcha 验证码图片）
}
response-image {
    success: true,
    message: ""，
    model: []
}
```

### 忘记密码
```
requestUrl = "http://localhost:8080/api/account/forget-password"
method = "POST"
prompt: 将会自动生成随机密码，数据库修改用户密码
        并向用户邮箱，发送已修改为临时密码提示信息

request-body {
   " {"email":""} "         //JSON String
}
response{
    success: true,
    message: "",
    model: []
}
```

### 获取用户信息
```
requestUrl = "http://localhost:8080/api/account"
method = "GET"
prompt: username（支持 用户名 or 邮箱）

request-params {
      username: "",         //两个参数选1个即可（都输入的话，username 优先）
      email: ""             //可选
}
response {
    success: true,         //true-用户存在，false-用户不存在
    message: "",
    model:{               //未登录不显示用户信息，已登陆，显示用户信息
            "username": "",
            "email": "",
            "sex": "",
            "birthday": "",
            "position": "",
            "description": "",
    }
}
```

### 获取用户激活状态
```
requestUrl = "http://localhost:8080/api/account/state"
method = "GET"

request-params {
   username: ""      //必选（支持 用户名 or 邮箱）
}
response{
    success: true,
    message: ""，
    model: []
}
```

## 话题

### 获取话题信息
```
requestUrl = "http://localhost:8080/api/topic"
method = "GET"
prompt: 每次调用接口，阅读数自动 +1

request-params {
    "topicid": "",            //话题id
}
response {
    success: true,
    message: ""
    model {
        "title:"："",          //标题
        "replies": ,           //int, 回复数
        "lastreplytime":"",    //最后回复时间（格式：时间戳）
        "createtime", ""，     //发表时间（格式：时间戳）
        "topicid": ,           //int, 话题id
        "content": "",         //回复内容
        "read":  ,             //int, 阅读数
        "like": ,              //int, 喜欢人数
        - category {
            "id": "",          //String, 话题昵称
            "name": ""         //话题名称
         }
        - user {
            "username": ""     //发表人用户名
            "avator": ""       //发表人头像地址
        }
        - lastreplyuser {
           "username": ""     //最后回复人用户名
           "avator": ""       //最后回复人头像地址
        }
        - replys{      //回复信息列表
            -{
                "topicid": ,         //int，对应话题 id
                "content": "",       //回复内容
                "agree":  ,          //int，点赞数,
                "oppose": ,          //int，反对数
                "createtime": ""     //发表时间（格式：时间戳）
                "replyid": ,         //int，该回复 id
                - user {
                    "username": ""   //发表回复用户名
                    "avator": ""     //发表回复用户头像地址
                }
             },
            -{
                ...
             }
        }
    }
}
```

### 获取话题列表
```
requestUrl = "http://localhost:8080/api/topics"
method = "GET"
prompt:
   a.必须输入 page 参数
   b.不能同时输入 category 和 usernmae 参数（二选其一）


request-params {
    page: "",         //必须，跳转到指定页数
    limit: "",        //可选（默认值 25, 可修改 neubbs.properties）
    category: "",     //可选，指定话题类别（分类获取, 结果集 category 字段）
    username: ""      //可选，指定用户名（用户名获取，结果集无 user 集合字段）
}
response {
    success: true,
    message: ""
    model {      //话题列表
        -{
             "category": "",        //话题分类
             "title:"："",          //标题
             "lastreplytime":"",   //最后回复时间（格式：时间戳）
             "createtime":"",      //发表时间（格式：时间戳）
             "topicid": ,          //话题id，int
             "replies"："",         //回复数
             "content": "",        //回复内容
             "read":  ,            //阅读数, int
             "agree": ,            //点赞数，int
             "createtime", ""，    //发表时间（格式：xxx 天前）
             - user {
               "username": ""      //发表人用户名
               "avator": "",       //发表人头像地址
             }
             - lastreplyuser {
               "username": ""      //最后回复人用户名
               "avator": "",       //最后回复人头像地址
             }
         },
        -{
         ...
         }
     }
}
```

### 获取回复内容
```
requestUrl = "http://localhost:8080/api/reply"
method = "GET"

request-params {
    "replyid": "",           //回复id
}
response {
    success: true,
    message: ""
    model {
        "topicid": ,         //int, 对应话题 id
        "content": "",       //回复内容
        "agree":  ,          //点赞数,int
        "oppose": ,          //反对数，int
        "createtime", ""     //发表时间（格式：时间戳）
        - user{
             "username": "",      //发表回复用户名
             "avator": "",         //用户头像地址
         }
     }
}
```

### 获取话题总页数
```
requestUrl = "http://localhost:8080/api/topics/pages"
method = "GET"
prompt:
   a.不能同时输入 category 和 usernmae 参数（二选其一）

request-params {
    "limit": "",           //可选，每页显示数量（如未输入该参数，默认是 25, 可修改 neubbs.properties 相应字段）
    "category", "",        //可选，类别显示
    "username", ""         //可选，用户名显示
}
response {
    success: true,
    message: ""
    model {
       "totalpages": ""  //话题总页数
    }
}
```

### 获取所有话题分类
```
requestUrl = "http://localhost:8080/api/topic/categorys"
method = "GET"

response {
    success: true,
    message: ""
    model {
        "categorys" :{
            "分类 1",
            "分类 2"，
            ......
        }
    }
}
```

### 发布话题
```
requestUrl = "http://localhost:8080/api/topic"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation

request-body {
   "{
      "category": "",         //话题分类
      "title": "",            //话题标题
      "content": ""           // 1<= length <= 10000
   }"
}
response {
    success: true,
    message: ""
    model:{
       topicid: ,           //int,话题id
    }
}
```


### 发布回复
```
requestUrl = "http://localhost:8080/api/topic/reply"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation

request-body {
   "{
      "topicid" ,           //话题id，int
      "content": ""         // 1<= length <= 150
   }"
}
response {
    success: true,
    message: ""
    model:{
       replyid: ,           //回复id，int
    }
}
```

### 删除话题
```
requestUrl = "http://localhost:8080/api/topic-remove"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation,@AdminRank

request-body {
   "{
      "topicid": ,           //话题id ,int
   }"
}
response {
    success: true,
    message: ""
}
```

### 删除回复
```
requestUrl = "http://localhost:8080/api/reply-remove"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation,@AdminRank

request-body {
   "{
      "replyid": ,           //回复id, int
   }"
}
response {
    success: true,
    message: ""
}
```

### 修改话题内容
```
requestUrl = "http://localhost:8080/api/topic-update"
method = "POST"
authentication: @LoginAuthorization， @AccountActivation

request-body {
   "{
      "topicid": ,           //话题id, int
      "title": "",           //话题标题
      "category": ""         //话题分类
      "content": ""          //话题内容
   }"
}
response {
    success: true,
    message: ""
}
```

### 修改回复内容
```
requestUrl = "http://localhost:8080/api/topic/reply-update"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation

request-body {
   "{
      "replyid": ,           //回复id, int
      "content", ""          //回复内容
   }"
}
response {
    success: true,
    message: ""
}
```

## 统计

### 在线访问人数
```
requestUrl = "http://localhost:8080/api/count/visit"
method = "GET"

response{
    success: true,
    message: "",
    model: {
        onlineVisitUser: ""
    }
}
```

### 在线登录人数
```
requestUrl = "http://localhost:8080/api/count/login"
method = "GET"
authentication:

response{
    success: true,
    message: "",
    model: {
        onlineLoginUser: ""
    }
}
```

## 文件

### 上传用户头像
```
requestUrl = "http://localhost:8080/api/file/avator"
method = "POST"
authentication: @LoginAuthorization @AccountActivation

enctype= "multipart/form-data"   // html 表单需添加此属性
html-form-input {
    <form action="api/file/upload-user-image" enctype="multipart/form-data" method="post">
        <input type="file" name="image">   // 此处：name = "avatorImage"
        <input type="submit">
    </form>
}

response {
    success: true,
    message: ""
}
```
