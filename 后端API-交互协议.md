# API目录
+ 用户登录
+ 用户注销
+ 获取用户信息
+ 注册用户
+ 修改用户密码
+ 修改用户权限

## 提供管理员帐号用于测试
1. abonn-12345
2. AnAndroidXiang-12345
3. kayye-12345
4. topLynch-12345
5. Nancyshan-12345
6. suvan-12345



### 用户登录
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

### 用户注销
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


### username 获取用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/userinfo"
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


### 注册用户
```
requestUrl = "http://localhost:8080/neubbs/api/userinfo/register"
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


### 修改用户密码
```
requestUrl = "http://localhost:8080/neubbs/api/userinfo/update-password"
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

### 修改用户权限
```
requestUrl = "http://localhost:8080/neubbs/api/userinfo/update-rank"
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