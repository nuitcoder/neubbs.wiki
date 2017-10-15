# API目录
## 账户 api
+ 获取用户信息
+ 登录
+ 注销
+ 注册
+ 修改密码
+ 激活账户

## 统计 api
+ 在线访问人数
+ 在线登录人数

## 邮件 api
+ 发送邮件（账户激活URL）

## 提供管理员帐号用于测试
1. abonn-123456
2. AnAndroidXiang-123456
3. kayye-123456
4. topLynch-123456
5. Nancyshan-123456
6. suvan-123456


### 获取用户信息
```
requestUrl = "http://localhost:8080/api/account"
method = "GET"
authentication: @LoginAuthentication @AdminRank  //登录验证 和 管理员权限

request{
      username: ""
}
response{
    success: true, 
    message: "获取用户信息成功！",  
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

### 登录
```
requestUrl = "http://localhost:8080/api/account/login"
method = "POST"
authentication: 

request{
    username: "",  
    password: ""  
}
response{
    success: true, 
    message: "用户通过验证，登录成功，将在7天内自动登录!",  
    model:{
            "Authentication": "",    //JWT token
    }
}
```

### 注销
```
requestUrl = "http://localhost:8080/api/account/logout"
method = "GET"
authentication: @LoginAuthentication   //登录验证

request{
      //默认注入本地 token
}
response{
    success: true, 
    message: "用户注销成功!",  
}
```


### 注册
```
requestUrl = "http://localhost:8080/api/account/register"
method = "POST"
authentication:

request{
     username: "",
     password: "",
     email: ""
}
response{
    success: true, 
    message: "注册用户成功！",  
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
authentication: @LoginAuthorization 

request{
    username: "",
    password: ""
}
response{
    success: true, 
    message: "",  
    model:{}
}
```

### 激活账户
```
requestUrl = "http://localhost:8080/api/account/activation"
method = "POST"
authentication: 

request{
    token: ""
}
response{
    success: true, 
    message: " xxx@xxx.com 邮箱，指定账户已经成功激活！",  
}
```

***********************************************

### 在线访问人数
```
requestUrl = "http://localhost:8080/api/count/online-visit-user"
method = "GET"
authentication: @LoginAuthorizatio

request{

}
response{
    success: true, 
    message: "",  
    model:{
        onlineVisitUser: ""
    }
}
```


### 在线登录人数
```
requestUrl = "http://localhost:8080/api/count/online-login-user"
method = "GET"
authentication: @LoginAuthorization

request{

}
response{
    success: true, 
    message: "",  
    model:{
        onlineLoginUser: ""
    }
}
```

***********************************************

### 发送邮件（账户激活URL）
```
requestUrl = "http://localhost:8080/api/email/account-activation"
method = "POST"
authentication: 

request{
    email: ""
}
response{
    success: true, 
    message: "已成功发送账户激活链接，到指定用户邮箱，有效期 24小时！"
}
```