+ version: 1.4
+ release time: 2017-10-19 10:41
+ prompt:（划线表示已经完成） 
+ specification：[阿里巴巴Java开发手册（终极版）.pdf](https://github.com/alibaba/p3c/blob/master/%E9%98%BF%E9%87%8C%E5%B7%B4%E5%B7%B4Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%EF%BC%88%E7%BB%88%E6%9E%81%E7%89%88%EF%BC%89.pdf) 和 [阿里巴巴 Java 开发代码规约插件](https://github.com/alibaba/p3c)

## 一.功能模块需求
+ api 接口开发（需具备 mapper.xml，dao，service，serviceImpl，api，junit test cast 开发模块）
+ 用户收藏话题功能，业务设计 与 CURD（数据表 forum_user_collect(fuc_id, fu_id, ft_id, fuc_createtime)，参考 sql/initNeubbs.sql）
+ 优化工具类（org.neubbs.util 包下，可代码重构，可加入设计模式，参考 jdk 源码，重点java.lang.String , java.util包的 Math 和 Collections）
+ ~~异常类设计（api 检测错误信息，抛出异常，由异常类定义 api返回错误信息 与 Log 日志信息）~~
+ Spring Test 框架 Http 测试（开发人员编写，初期使用 postman，后期移植到 test case）
+ mapping.xml 文件优化（根据 Mybatis 语法重构设计，加入事务与缓存）
+ 搭建 Web 安全框架（建议用 Spring Security 或者 Appache Shiro），初步设计用于防范 CSRF
+ SQL语句联合查询，SQL 语句优化
+ MySQL 性能优化（设计索引，用户视图，设计部分存储过程，应对复杂 SQL 操作） 
+ Reids 缓存模块（二八原则，设计需缓存数据，缓存处理业务流程）
+ api 测试（根据项目 wiki 的《后端 API 交互协议》，推荐谷歌插件 postman，考虑不同场景输入与输出，BUG 测试，安全性测试，可要求 api 开发人员修改接口）
+ 压力测试（数据库量级用户 CURD测试，量级用户并发测试，），无技术限制（Neubbs 已集成 JUnit，可加入新技术栈）
+ 项目架构图，数据库 ER 图，测试实例图（细分 api 功能），需使用专业工具
+ 远程部署 Tomcat 服务器（热部署 与 热更新），运维"线上"与"开发"环境

## 二.接口开发

### 账户 api
+ ~~获取用户信息~~
+ ~~登录~~
+ ~~注销~~
+ ~~注册~~
+ ~~修改密码~~
+ ~~激活账户~~
#### 注册验证码
    1.输入参数：
    2.生成注册码图片，发送给前端，服务端保存图片验证码
    3.注册时进行验证
    4.输出参数：success，message,model

#### 上传用户头像
    1.输入参数：用户名，图片文件
    2.规划上传路径，图片（用户id_用户名_image.png），复制到服务器指定目录
    3.修改数据：forum_user(fu_image),存放名
    4.输出参数：success，message


#### 添加用户收藏
    设计中
#### 取消用户收藏
    设计中

### 统计 api
+ ~~在线访问人数~~
+ ~~在线登录人数~~

### 邮件 api
+ ~~发送邮件（账户激活URL）~~


### 话题 api


#### 发布话题【@LoginAuthorization，登录后才能操作】
    1.输入参数：用户id，分类节点，标题，内容
    2.插入数据：forum_topic （fu_id,ft_category,ft_title）
    3.插入数据：forum_topic_content （ft_id,ft_content）
    4.输出参数：success，message

#### 发布回复【 @LoginAuthorizatio】
    1.输入参数：用户id，话题id，回复内容
    2.插入数据: forum_topic_reply （fu_id,ft_id,content）
    3.修改数据: forum_topic（ft_comment,ft_lastreplytime）,评论数+1 与 最后回复时间
    4.输出参数：success，message

##### 删除话题【@LoginAuthorization，@AdminRank，管理员才能删除】
    1.输入参数：话题id
    2.删除数据: forum_topic ，删除指定 id 的记录
    3.删除数据: forum_topic_content，删除 ft_id 所对应的（单条）记录
    4.删除数据: forum_topic_reply, 删除 ft_id 所对应的（所有）记录
    5.输出参数：success，message

##### 删除回复【@LoginAuthorization】
    1.输入参数：回复id
    2.删除数据: forum_topic_reply 删除指定 id 的记录
    3.修改数据: forum_topic 的 ft_comment ，回复-1
    4.输出参数：success，message

#### （首页）查询社区精华贴20条
    1.输入参数：无
    2.查询数据: forum_topic（fu_id，ft_category,ft_title,ft_lastreyplytime,ft_createtime）
    3.查询数据: 根据 fu_id 查询 forum_user，获取用户数据
    4.输出参数: success，message，model
    
#### 查询话题
    1.输出参数：话题id
    2.查询数据 forum_topic（fu_id，ft_category,ft_title,ft_lastreyplytime,ft_createtime）
    3.输出参数：success，message，model
    
#### 查询话题内容
    1.输入参数：话题 id
    2.查询数据：forum_topic_content (ftc_content,ftc_read),话题内容与阅读数
    3.输出参数：success,message,model
    
#### 查询话题回复（话题相关，回复列表）
    1.输入参数：话题 id
    2.查询数据：forum_topic_reply（fu_id,ftr_content,ftr_agree,ftr_oppose,ftr_createtime）
    3.查询数据：根据 fu_id，查询 forum_user，获取用户数据
    3.输出参数：sucess,message,model(list)
    
#### (搜索)查询话题（分类，分页）
    1.输入参数：话题分类，页数
    2.查询数据：forum_topic（ft_id,fu_id，ft_category,ft_title,ft_lastreyplytime,ft_createtime）
    3.查询数据：根据 ft_id，查询 forum_topic_content, 获取话题内容（摘要200字左右）
    4.输出数据：success,message,model(lsit)
    
#### 修改话题内容
    1.输入参数：话题id，新话题内容
    2.修改数据：forum_topic_content(ftc_content),更新话题内容
    3.输出参数：success，message

#### 修改回复内容
    1.输入参数：回复id，新回复内容
    2.修改数据：forum_topic_reply(ftr_content),更新回复内容
    3.输出参数：success，message

#### 修改话题点赞
    1.输入参数：话题id
    2.修改数据：forum_topic_content(ftc_agree)，更新话题点赞（+1 or 取消）
    3.输出参数：success，message
#### 修改回复点赞
    1.输入参数：回复id
    2.修改数据：forum_topic_reply（ftr_agree），更新话题点赞（+1 or 取消）
    3.输出参数：success，message
#### 修改回复反对
    1.输出参数：回复id
    2.修改数据：forum_topic_reply(ftr_oppose)，更新话题反对（+1 or 取消）
    3.输出参数：success,message


    
 