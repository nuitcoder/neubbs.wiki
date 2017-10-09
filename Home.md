# Neubbs
东软校内论坛

# 技术栈
## 后端
+ JDK1.8.0_65
+ Tomcat8.0.41
+ Maven-3.3.9
+ MySQL5.7


# 目录结构

```
neubbs
├──README.md
├──pom.xml                                                                                                 
├──src                                                                                         
│  ├─main                                                                                            
│  │  ├─java                                                                                         
│  │  │  └─org                                                                                       
│  │  │      └─neusoft                                                                               
│  │  │          └─neubbs                                                                            
│  │  │              ├─constant            [常量]                                                                                                
│  │  │              ├─controller          [控制器]  
│  │  │              │  ├─annotation         [自定义注解]  
│  │  │              │  ├─api                [后端提供 api] 
│  │  │              │  ├─filter             [过滤器] 
│  │  │              │  └─interceptor        [拦截器]                                                                                                         
│  │  │              ├─dao                 [数据访问对象]                                                          
│  │  │              ├─dto                 [数据传输对象]                                                          
│  │  │              ├─entity              [数据对象]                                                          
│  │  │              ├─service             [定义业务接口]                                                        
│  │  │              │  └─impl               [业务接口实现类]                                                          
│  │  │              └─util                                                                          
│  │  ├─resources
│  │  │  └─mapping   [Mybatis xml映射文件]
│  │  │  │  jdbc.properties                [MySQL 连接属性文件]
│  │  │  │  log4j.properties               
│  │  │  │  redis.properties               [Redis 连接属性文件]
│  │  │  │  spring-context.xml             [Spring 配置文件]
│  │  │  │  spring-mvc.xml                 [Spring MVC 总控制器配置文件]
│  │  │  │  spring-mybatis-context.xml     [Spring-Mybatis 连接]
│  │  │  └─spring-redis-context.xml        [Spring-Redis 连接]                                                     
│  │  ├─sql           [数据脚本 or 设计文件]                                                                                
│  │  └─webapp                                                                                       
│  │      ├─app                                                                                      
│  │      │  ├─components                                                                            
│  │      │  ├─layouts                                                                               
│  │      │  └─reducers                                                                              
│  │      ├─resources                                                                                
│  │      │  └─css                                                                                   
│  │      └─WEB-INF                                                                                  
│  │          └─jsp                                                                                  
│  └─test                                 
```