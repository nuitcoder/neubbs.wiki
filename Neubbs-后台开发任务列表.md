+ version: 1.6
+ release time: 2017-10-22 09:41
+ prompt:（划线表示已经完成） 
+ specification：[阿里巴巴Java开发手册（终极版）.pdf](https://github.com/alibaba/p3c/blob/master/%E9%98%BF%E9%87%8C%E5%B7%B4%E5%B7%B4Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%EF%BC%88%E7%BB%88%E6%9E%81%E7%89%88%EF%BC%89.pdf) 和 [阿里巴巴 Java 开发代码规约插件](https://github.com/alibaba/p3c)

## 一.功能模块需求
+ api 接口开发（需具备 mapper.xml，dao，service，serviceImpl，api，junit test cast 开发模块）
+ 用户收藏话题功能，业务设计 与 CURD（数据表 forum_user_collect(fuc_id, fu_id, ft_id, fuc_createtime)，参考 sql/initNeubbs.sql）
+ 【kayye】图片压缩处理（util 包下编写 ImageCompressionUtils.java 工具类，可对图片大于 1 MB 的图片进行压缩）（利用七牛，搭建免费图片库，云储存图片）
+ 优化测试代码（test 目录下，jUnit 的  Testcase），模块化
+ 优化工具类（org.neubbs.util 包下，可代码重构，可加入设计模式，参考 jdk 源码，重点java.lang.String , java.util包的 Math 和 Collections）
+ ~~异常类设计（api 检测错误信息，抛出异常，由异常类定义 api返回错误信息 与 Log 日志信息）~~
+ Spring Test 框架 Http 测试（开发人员编写，初期使用 postman，后期移植到 test case）
+ mapping.xml 文件优化（根据 Mybatis 语法重构设计，加入事务与缓存）
+ 搭建 Web 安全框架（建议用 Spring Security 或者 Appache Shiro），初步设计用于防范 CSRF
+ 【AnAndroidXiang】SQL语句联合查询，SQL 语句优化
+ MySQL 性能优化（设计索引，用户视图，设计部分存储过程，应对复杂 SQL 操作） 
+ Reids 缓存模块（二八原则，设计需缓存数据，缓存处理业务流程）
+ 【topLynch】api 测试（根据项目 wiki 的《后端 API 交互协议》，推荐谷歌插件 postman，考虑不同场景输入与输出，BUG 测试，安全性测试，可要求 api 开发人员修改接口）
+ 【Nancyshan】压力测试（数据库量级用户 CURD测试，量级用户并发测试），无技术限制（Neubbs 已集成 JUnit，可加入新技术栈）
+ 项目架构图，数据库 ER 图，测试实例图（细分 api 功能），需使用专业工具
+ 远程部署 Tomcat 服务器（热部署 与 热更新），部署远程"线上"环境


## 后台代码目录结构
```

【java源码目录】src/main/java
└─org
    └─neusoft
        └─neubbs
            ├─constant           [常量包]
            │  ├─ajax                [ajax常量]
            │  ├─api                 [api常量]
            │  ├─log                 [日志常量（存放 log4j 本地 打印 warn 信息）]
            │  └─secret              [加密常量（加密信息，密钥）]
            ├─controller         [控制器]
            │  ├─annotation            [自定义注解]
            │  ├─api                   [api 控制器（此处主要编写接口，提供给前端）]
            │  ├─exception             [自定义异常]
            │  ├─filter                [过滤器]
            │  ├─handler               [处理器（解析器）]
            │  ├─interceptor           [拦截器]
            │  └─listener              [监听器]
            ├─dao                [DAO接口（根据 mapping.xml，封装 SQL 语句操作）]
            ├─dto                [数据传输对象]
            ├─entity             [实体类（对应数据表，领域对象）]
            ├─service            [业务包（存放业务接口 + 业务实现类）]
            │  └─impl                  [实现类]
            └─util               [开发工具包（自主开发工具类，应用用于各个模块）]

**********************************************************

【测试目录（可放置测试脚本，目前只含 java jUnit 测试）】
src/test         
└─test
    └─org
        └─neusoft
            └─neubbs
                ├─api   [api 测试 （模拟 HTTP，未完善）]
                ├─db    [数据库层测试（主要针对 DAO 和 Service）]
                ├─log   [日志测试（目前只时简单测试，log4j 打印日志信息）]
                └─util  [工具类测试（测试开发工具包内工具）]

```


## 开发建议
1. 函数名能见名知意（不怕长），函数注释规范，完整说明（功能，参数语义，返回值语义）
2. 类中不要包含 main() 函数，请在 test 目录下，编写 TestCase，并注释说明测试目的
3. IDEA 中，按住 Ctrl + (鼠标左键点击类 or 方法)，可直接跳到引用类中

## 二.接口开发
### 账户 api
+ ~~获取用户信息~~
+ ~~登录~~
+ ~~注销~~
+ ~~注册~~
+ ~~修改密码~~
+ ~~激活账户~~
+ ~~图片验证码~~
+ ~~检查验证码~~
    
#### 添加用户收藏
    设计中
    
#### 取消用户收藏
    设计中

### 统计 api
+ ~~在线访问人数~~
+ ~~在线登录人数~~

### 邮件 api
+ ~~发送邮件（账户激活URL）~~

### 文件 api
+ ~~上传用户头像~~（未进行压缩图片处理）

### 话题 api


#### 发布话题【@LoginAuthorization，登录后才能操作】
    1.输入参数：用户id，分类节点，标题，内容
    2.插入数据：forum_topic （fu_id,ft_category,ft_title）
    3.插入数据：forum_topic_content （ft_id,ft_content）
    4.输出参数：success，message

#### 发布回复【 @LoginAuthorizatio】
    1.输入参数：用户id，话题id，回复内容
    2.插入数据: forum_topic_reply （fu_id,ft_id,content）
    3.修改数据: forum_topic（ft_comment,ft_lastreplyuserid,ft_lastreplytime）,评论数+1，最后回复人id 和 最后回复时间
    4.输出参数：success，message

##### 删除话题【@LoginAuthorization，@AdminRank，管理员才能删除】
    1.输入参数：话题id
    2.删除数据: forum_topic ，删除指定 ft_id 的记录
    3.删除数据: forum_topic_content，删除 ft_id 所对应的（单条）记录
    4.删除数据: forum_topic_reply, 删除 ft_id 所对应的（所有）记录
    5.输出参数：success，message

##### 删除回复【@LoginAuthorization】
    1.输入参数：回复id
    2.删除数据: forum_topic_reply 删除指定 ftr_id 的记录
    3.修改数据: forum_topic 的 ft_comment ，回复 -1
    4.输出参数：success，message
    
#### 查询话题
    1.输出参数：话题id
    2.查询数据 forum_topic（fu_id，ft_category,ft_title,ft_lastreyplytime,ft_createtime）
    3.输出参数：success，message，model    

#### （首页）查询社区最新发布的n条
    1.输入参数：显示话题数count
    2.查询数据: forum_topic（fu_id，ft_category,ft_title,ft_lastreplyuserid,ft_lastreyplytime,ft_createtime）
    3.查询数据: 根据 fu_id 查询 forum_user，获取用回复人数据
    4.查询数据：根据 fu_lastreplyuserid 查询 forum_user，获取最后回复人数据
    5.输出参数: success，message，model(list)
    
#### 查询话题内容
    1.输入参数：话题 id
    2.查询数据：forum_topic_content (ftc_content,ftc_read),指定话题内容与阅读数
    3.输出参数：success,message,model
    
    
#### 查询话题回复
    1.输入参数：回复id
    2.查询数据：forum_topic_reply（fu_id,ftr_content,ftr_agree,ftr_oppose,ftr_createtime）,获取回复的具体信息
    3.输出参数：sucess,message,model
    
#### 查询话题回复（话题相关，回复列表）
    1.输入参数：话题 id
    2.查询数据：forum_topic_reply（fu_id,ftr_content,ftr_agree,ftr_oppose,ftr_createtime）,获取指定话题id 的所有回复
    3.查询数据：根据 fu_id，查询 forum_user，获取用户数据
    4.输出参数：sucess,message,model(list)
    
#### （搜索）关键字查询话题
    1.输入参数：关键字
    2.查询数据：forum_topic（fu_id，ft_category,ft_title,ft_lastreplyuserid,ft_lastreyplytime,ft_createtime）
    3.查询数据：forum_topic_content (ftc_content,ftc_read)
    4.查询数据：forum_topic_reply（fu_id,ftr_content,ftr_agree,ftr_oppose,ftr_createtime）
    5.输出参数：success,message,model(list)
   
#### (搜索)查询类别话题
    1.输入参数：话题类别category，页数page
    2.查询数据：forum_topic（ft_id,fu_id，ft_category,ft_title,ft_lastreyplytime,ft_createtime）
    3.查询数据：根据 ft_id，查询 forum_topic_content, 获取话题内容（摘要200字左右）
    4.输出数据：success,message,model(lsit)
    
#### 修改话题内容【@LoginAuthorization】
    1.输入参数：话题id，新话题内容
    2.修改数据：forum_topic_content(ftc_content),更新话题内容
    3.输出参数：success，message

#### 修改回复内容【@LoginAuthorization】
    1.输入参数：回复id，新回复内容
    2.修改数据：forum_topic_reply(ftr_content),更新回复内容
    3.输出参数：success，message

#### 修改话题点赞【@LoginAuthorization】
    1.输入参数：话题id
    2.修改数据：forum_topic_content(ftc_agree)，更新话题点赞（+1 or -1），显示更新后数量，需记录用户点赞状态（无法重复点赞，下次点击表示取消）
    3.输出参数：success，message，model

#### 修改话题阅读数【@LoginAuthorization】
    1.输入参数：话题id
    2.修改数据：forum_topic_content(ftc_read)，更新话题阅读数（+1），显示更新后数量，需记录用户已阅读状态（无重复阅读）
    3.输出参数：success，message,model
    
#### 修改回复点赞【@LoginAuthorization】
    1.输入参数：回复id
    2.修改数据：forum_topic_reply（ftr_agree），更新话题点赞（+1 or -1），显示更新后数量,需要记录用户点赞状态
    3.输出参数：success，message,model
    
#### 修改回复反对【@LoginAuthorization】
    1.输出参数：回复id
    2.修改数据：forum_topic_reply(ftr_oppose)，更新话题反对（+1 or -1），显示更新后数量，需记录用户反对状态
    3.输出参数：success,message,model


    
 