# API目录
+ 登录
+ 注销
+ 注册
+ 用户信息
+ 修改密码
+ 修改权限
+ 邮箱验证码
+ 在线访问人数
+ 登录人数
+ 保存主题

## 提供管理员帐号用于测试
1. abonn-12345
2. AnAndroidXiang-12345
3. kayye-12345
4. topLynch-12345
5. Nancyshan-12345
6. suvan-12345



### 登录
```
requestUrl = "http://localhost:8080/neubbs/api/login"
method = "GET"
authentication: 

request{
    username: "",  
    password: ""  
}
response{
    status: true, 
    message: "",  
    model:{
        id: "",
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
requestUrl = "http://localhost:8080/neubbs/api/logout"
method = "GET"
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
requestUrl = "http://localhost:8080/neubbs/api/register"
method = "GET"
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
       id: "",
       username: "",
       password: "",
       birthday: "",
       phone: "",
       address: "",
       createtime: ""
    }
}
```



### 用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/user"
method = "GET"
authentication: @LoginAuthentication @AdminRank  //登录验证 和 管理员权限

request{
      username: ""
}
response{
    status: true, 
    message: "",  
    model:{
        id: "",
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
requestUrl = "http://localhost:8080/neubbs/api/user/update-password"
method = "GET"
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
requestUrl = "http://localhost:8080/neubbs/api/user/update-rank"
method = "GET"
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

### 邮箱验证码
```
requestUrl = "http://localhost:8080/neubbs/api/code"
method = "GET"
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

### 在线访问人数
```
requestUrl = "http://localhost:8080/neubbs/api/count/online/visit-user"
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


### 登录人数
```
requestUrl = "http://localhost:8080/neubbs/api/count/online/login-user"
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


### 保存主题
```
requestUrl = "http://localhost:8080/neubbs/api/topic"
method = "GET"
authentication: @LoginAuthorization

request{
    userid: ,                //int
    category: "",
    title: ""
}
response{
    status: true,
    message: "保存主题成功！",
     model:{
         id: ,                 //int
         userid: ,             //int
         category: "",
         title: "",
         comment: "",
         lastreplaytime: ""
     }
}
```
