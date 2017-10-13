# API目录
## 账户 api
+ 获取用户信息
+ 登录
+ 注销
+ 注册
+ 修改密码
+ 修改权限

## 统计 api
+ 在线访问人数
+ 在线登录人数

## 邮件 api
+ 邮箱验证码

## 提供管理员帐号用于测试
1. abonn-12345
2. AnAndroidXiang-12345
3. kayye-12345
4. topLynch-12345
5. Nancyshan-12345
6. suvan-12345


### 获取用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/account"
method = "GET"
authentication: @LoginAuthentication @AdminRank  //登录验证 和 管理员权限

request{
      username: ""
}
response{
    status: true, 
    message: "",  
    model:{
        id: ,           //int
        username: "",
        password: "",
        birthday: "",
        phone: "",
        address: "",
        createtime: ""
    }
}
```

### 登录
```
requestUrl = "http://localhost:8080/neubbs/api/account/login"
method = "POST"
authentication: 

request{
    username: "",  
    password: ""  
}
response{
    status: true, 
    message: "",  
    model:{
        id: ,           //int
        username: "",
        password: "",
        sex: "",
        birthday: "",
        phone: "",
        address: "",
        createtime: ""
    }
}
```

### 注销
```
requestUrl = "http://localhost:8080/neubbs/api/account/logout"
method = "POST"
authentication: @LoginAuthentication   //登录验证

request{
      //默认注入本地 token
}
response{
    status: true, 
    message: "注销成功",  
    model:null
}
```


### 注册
```
requestUrl = "http://localhost:8080/neubbs/api/account/register"
method = "POST"
authentication:

request{
     username: "",
     password: "",
     email: ""
}
response{
    status: true, 
    message: "",  
    model:{
       id: ,            
       username: "",
       password: "",
       birthday: "",
       phone: "",
       address: "",
       createtime: ""
    }
}
```



### 修改密码
```
requestUrl = "http://localhost:8080/neubbs/api/account/update-password"
method = "POST"
authentication: @LoginAuthorization 

request{
    username: "",
    password: ""
}
response{
    status: true, 
    message: "",  
    model:{}
}
```

### 修改权限
```
requestUrl = "http://localhost:8080/neubbs/api/account/update-rank"
method = "POST"
authentication: @LoginAuthorization @AdminRank

request{
    username: "",
    rank: ""
}
response{
    status: true, 
    message: "",  
    model:{}
}
```

### 在线访问人数
```
requestUrl = "http://localhost:8080/neubbs/api/count/online-visit-user"
method = "GET"
authentication: @LoginAuthorization @AdminRank

request{

}
response{
    status: true, 
    message: "",  
    model:{
        onlineVisitUser: ""
    }
}
```


### 在线登录人数
```
requestUrl = "http://localhost:8080/neubbs/api/count/online-login-user"
method = "GET"
authentication: @LoginAuthorization

request{

}
response{
    status: true, 
    message: "",  
    model:{
        onlineLoginUser: ""
    }
}
```


### 邮箱验证码
```
requestUrl = "http://localhost:8080/neubbs/api/email/code"
method = "POST"
authentication: 

request{
    email: ""
}
response{
    status: true, 
    message: "",  
    model:{
        emailcode: ""
    }
}
```

