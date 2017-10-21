### 目录结构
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
│  │  │              ├─constant                                                                                                            
│  │  │              ├─controller            
│  │  │              │  ├─annotation         
│  │  │              │  ├─api                
│  │  │              │  ├─filter             
│  │  │              │  └─interceptor                                                                                                                
│  │  │              ├─dao                                                                           
│  │  │              ├─dto                                                                           
│  │  │              ├─entity                                                                        
│  │  │              ├─service                                                                       
│  │  │              │  └─impl                                                                       
│  │  │              └─util                                                                          
│  │  ├─resources
│  │  │  └─mapping
│  │  │  │  jdbc.properties
│  │  │  │  log4j.properties
│  │  │  │  redis.properties
│  │  │  │  spring-context.xml
│  │  │  │  spring-mvc.xml
│  │  │  │  spring-mybatis-context.xml
│  │  │  └─spring-redis-context.xml                                                             
│  │  ├─sql                                                                                          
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