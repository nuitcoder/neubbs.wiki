# API目录
+ 用户登录
+ 用户注销
+ id 获取用户信息
+ username 获取用户信息
+ 获取所有管理员用户信息
+ 获取指定日期注册用户信息 
+ 获取所有用户 
+ 注册用户
+ 删除用户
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
authentication: @LoginAuthentication 

request{
      //默认注入本地 token
}
response{
    status: true, 
    message: "注销成功",  
    model:null
}
```


### id 获取用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/get/userinfo-id"
method = "GET"
authentication: @LoginAuthentication @AdminRank //登录验证，管理员权限

request{
      id: ""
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

### username 获取用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/get/userinfo-name"
method = "GET"
authentication: @LoginAuthentication @AdminRank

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

### 获取所有管理员用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/get/userinfo-adminuser"
method = "GET"
authentication: @LoginAuthentication @AdminRank

request{
    
}
response{
    status: true, 
    message: "",  
    model:{
       //用户列表
    }
}
```


### 获取指定日期注册用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/get/userinfo-adminuser"
method = "GET"
authentication: @LoginAuthentication @AdminRank

request{
    year: "",   //年份
    month: ""   //月份
}
response{
    status: true, 
    message: "",  
    model:{
       //用户列表
    }
}
```

### 获取所有用户信息
```
requestUrl = "http://localhost:8080/neubbs/api/get/userinfo-all"
method = "GET"
authentication: @LoginAuthentication @AdminRank

request{

}
response{
    status: true, 
    message: "",  
    model:{
       //用户列表
    }
}
```

### 注册用户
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

### 删除用户
```
requestUrl = "http://localhost:8080/neubbs/api/remove"
method = "GET"
authentication: @LoginAuthorization @Admin

request{
    id: ""
}
response{
    status: true, 
    message: "",  
    model:{}
}
```

### 修改用户密码
```
requestUrl = "http://localhost:8080/neubbs/api/update-password"
method = "GET"
authentication: @LoginAuthorization 

request{
    id: "",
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
requestUrl = "http://localhost:8080/neubbs/api/update-rank"
method = "GET"
authentication: @LoginAuthorization @AdminRank

request{
    id: "",
    rank: ""
}
response{
    status: true, 
    message: "",  
    model:{}
}
```