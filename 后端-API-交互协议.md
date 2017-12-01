# API目录
## 账户 api
+ [获取用户信息](#获取用户信息)
+ [获取用户激活状态](#获取用户激活状态)
+ 登录
+ 注销
+ 注册
+ 修改密码
+ 修改邮箱
+ 账户激活（发送激活 email）
+ 激活账户（ 验证 token）
+ 图片验证码（页面生成图片）
+ 检查验证码（比较用户输入是否与图片一致）
+ 忘记密码（发送临时密码 email）

## 统计 api
+ 访问人数
+ 登录人数

## 文件 api
+ 上传用户头像（未进行压缩图片处理）

## 话题 api
+ 获取话题信息
+ 获取话题列表（分页，指定数量）
+ 获取回复信息
+ 获取话题总页数
+ 获取所有话题分类
+ 发布话题
+ 发布回复
+ 删除话题
+ 删除回复
+ 修改话题内容
+ 修改回复内容


## 提供管理员帐号用于测试
1. ahonn-123456
2. AnAndroidXiang-123456
3. kayye-123456
4. topLynch-123456
5. Nancyshan-123456
6. suvan-123456

***********************************************
### 获取用户信息
```
requestUrl = "http://localhost:8080/api/account"
method = "GET"
prompt: username（支持 用户名 or 邮箱）,
        未登录（只判断用户存在），已登录（判断存在，且获取用户信息）

request-params {
      username: "",         //两个参数选1个即可（都输入的话，username 优先）
      email: ""             
}
response {
    success: true,                  
    message: "",                   
    model:{                        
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
   username: ""
}
response{
    success: true, 
    message: ""
}
```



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

request {
      //默认注入本地 token
}
response {
    success: true, 
    message: ""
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
            "id": ,        //int
            "name": "",
            "email": "",
            "sex": "",
            "birthday": "",
            "address": "",
            "description": "",
            "personalprofile": "",
            "image": "",
            "createtime": ""
    }
}
```


### 修改密码
```
requestUrl = "http://localhost:8080/api/account/update-password"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation //登录验证 + 用户激活

request-body {
   " {"username":"","password":""} "    //JSON String
}
response {
    success: true, 
    message: "",  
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
}
```

### 账户激活（发送激活 email）
```     
requestUrl = "http://localhost:8080/api/account/activate"
method = "POST"

request-body {
   " {"email":""} "         //JSON String
}
response {
    success: true, 
    message: ""
}
```


### 激活账户（ 验证 token）
```
requestUrl = "http://localhost:8080/api/account/validate"
method = "GET"

request-params {
    token: ""
}
response {
    success: true, 
    message: ""
}
```

### 图片验证码（页面生成图片）
```
requestUrl = "http://localhost:8080/api/account/captcha"
method = "GET"

response-image {
   captcha.jpg   //页面会直接显示图片验证码
}
```

### 检查验证码（比较用户输入是否与图片一致）
```
requestUrl = "http://localhost:8080/api/account/check-captcha"
method = "GET"

request-params {
    captcha:""    //输入验证码
}
response-image {
    success: true,
    message: ""
}
```

### 忘记密码（发送临时密码 email）
```     
requestUrl = "http://localhost:8080/api/account/forget-password"
method = "POST"

request-body {
   " {"email":""} "         //JSON String
}
response{
    success: true, 
    message: ""
}
```

***********************************************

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

***********************************************

### 上传用户头像（未进行压缩图片处理）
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

***********************************************


### 获取话题信息
```
requestUrl = "http://localhost:8080/api/topic"
method = "GET"

request-params {
    "topicid": "",           //话题id
}
response {
    success: true,
    message: ""
    model {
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
            "username": ""    //发表人用户名
            "avator": "",      //发表人头像地址
        }
        - lastreplyuser {
           "username": ""     //最后回复人用户名
           "avator": "",        //最后回复人头像地址
        }
        - replys{           //回复信息列表
            -{
                "content": "",       //回复内容
                "agree":  ,          //点赞数,int
                "oppose": ,          //反对数，int
                "createtime", ""     //发表时间（格式：xxx 天前）
                "replyid": ,         //回复id
                - user{
                    "username": ""    //发表回复用户名
                    "avator": "",     //发表回复用户头像地址
                }
             },
            -{
                ...
             }
        }
    }
}
```

### 获取话题列表（分页，指定数量）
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
        "content": "",       //回复内容
        "agree":  ,          //点赞数,int
        "oppose": ,          //反对数，int
        "createtime", ""     //发表时间（格式：时间戳）
        "replyid": ,         //回复id
        - user{
             "username": "",      //发表回复用户名
             "avator": "",         //用户头像地址
         }
     }
}
```

### 获取话题总页数
```
requestUrl = "http://localhost:8080/api/topic/pages"
method = "GET"

request-params {
    "limit": "",           //可选，每页显示数量（如未输入该参数，默认是 25, 可修改 neubbs.properties 相应字段）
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


### 发布回复
```
requestUrl = "http://localhost:8080/api/topic/reply"
method = "POST"
authentication: @LoginAuthorization，@AccountActivation

request-body {
   "{
      "userid": ,           //回复用户的id，int 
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
requestUrl = "http://localhost:8080/api/topic/content-update"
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
requestUrl = "http://localhost:8080/api/topic/reply/content-update"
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
