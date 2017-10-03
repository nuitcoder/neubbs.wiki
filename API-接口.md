### 登录接口
```
requestUrl = "http://localhost:8080/neubbs/api/login"
methdo = "GET"
authentication: null
***
request{
    username: "",  
    password: ""  
}
***
response{
    status: true, //or false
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
***
```

### 注销接口
```
requestUrl = "http://localhost:8080/neubbs/api/logout"
methdo = "GET"
authentication: @LoginAuthentication
***
request{
      //Default check local token
}
***
response{
    status: true, 
    message: "注销成功",  
    model:null
}
***
```


### 获取信息
```
requestUrl = "http://localhost:8080/neubbs/api/get/userinfo"
methdo = "GET"
authentication: @LoginAuthentication
***
request{
      username: ""
}
***
response{
    status: true, 
    message: "获取用户信息成功",  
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
***
```