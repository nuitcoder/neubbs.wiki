+ version: 2.0
+ release time: 2017-11-30 18:07
+ prompt: 功能迭代
+ specification： 
   1. [阿里巴巴Java开发手册（终极版）.pdf](https://github.com/alibaba/p3c/blob/master/%E9%98%BF%E9%87%8C%E5%B7%B4%E5%B7%B4Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%EF%BC%88%E7%BB%88%E6%9E%81%E7%89%88%EF%BC%89.pdf) 
   2. [阿里巴巴 Java 开发代码规约插件](https://github.com/alibaba/p3c)
   3. [Api 设计参考](https://cnodejs.org/api)

## 一.功能模块需求
### 待完成
+ [ ] 用户收藏话题功能，设计表与设计业务 api 接口

+ [ ] 消息通知系统
    - 单用户话题点赞，反对通知话题相关用户
    - 私信通知
    - 好友点赞，回复通知

+ [ ] 好友模块
    - 设计数据表，用户关联
    - 业务 api 设计
    - 关注，私信，即时聊天

+ [ ] 优化工具类
    - org.neusoft.neubbs.util 包
    - 可代码重构，可加入设计模式
    - 参考 jdk 源码，重点（java.lang.String , java.util包的 Math 和 Collections）

+ [ ] Spring Test 测试框架
    - 模拟 http
    - 测试 api
    - 编写测试脚本，可实现命令行启动

+ [ ] mapping.xml 文件优化
  - 根据 Mybatis 语法重构设计，加入事务与缓存

+ [ ] 搭建 Web 安全框架
  - 建议用 Spring Security 或者 Appache Shiro 
  - 初步设计用于防范 CSRF

+ [ ] MySQL 性能优化
  - 设计索引
  - 用户视图
  - 设计部分存储过程，应对复杂 SQL 操作

+ [ ] Reids 缓存模块
  - 二八原则，设计需缓存数据，
  - 缓存处理业务流程

+ [ ] 画图
  - 项目架构图
  - 数据库 ER 图

+ [ ] 远程部署 Tomcat 服务器
  - 热部署 与 热更新
  - 部署远程"线上"环境

+ [x] 异常类设计【Suvan】
   - 自定义异常(/controller/exception)
   - 项目 异常处理器(/controller/handler/ApiExceptionHandler.java)
   - 打印异常日志(@ApiException 标注属于 Neubbs 项目异常，实现 IPrintLog 接口 打印日志)


### 正在进行
+ 【Suvan】api 接口开发（需具备 mapper.xml，dao，service，serviceImpl，api，junit test cast 开发模块）
+ 【kayye】图片压缩处理（util 包下编写 ImageCompressionUtils.java 工具类，可对图片大于 1 MB 的图片进行压缩）（利用七牛，搭建免费图片库，云储存图片）
+ 【AnAndroidXiang】SQL语句联合查询，SQL 语句优化
+ 【topLynch】api 测试（根据项目 wiki 的《后端 API 交互协议》，推荐谷歌插件 postman，考虑不同场景输入与输出，BUG 测试，安全性测试，可要求 api 开发人员修改接口）
+ 【Nancyshan】压力测试（数据库量级用户 CURD测试，量级用户并发测试），无技术限制（Neubbs 已集成 JUnit，可加入新技术栈）


## 二.接口开发（[后端 API 交互协议](https://github.com/nuitcoder/neubbs/wiki/%E5%90%8E%E7%AB%AF-API-%E4%BA%A4%E4%BA%92%E5%8D%8F%E8%AE%AE)）
### 账户 api
+ [x] 获取用户信息
+ [x] 获取用户激活状态
+ [x] 登录
+ [x] 注销
+ [x] 注册
+ [x] 修改密码
+ [x] 修改邮箱
+ [x] 验证激活状态
+ [x] 账户激活（发送激活 email
+ [x] 激活账户（ 验证 toekn）
+ [x] 图片验证码（页面生成图片）
+ [x] 检查验证码（比较用户输入是否与图片一致）
+ [x] 忘记密码（发送临时密码 email）

### 统计 api
+ [x] 访问人数
+ [x] 登录人数

### 文件 api
+ [x] 上传用户头像（未进行压缩图片处理）

### 话题 api
+ [x] 查询话题信息
+ [x] 查询话题列表（分页，指定数量）
+ [x] 查询回复信息
+ [x] 发布话题
+ [x] 发布回复
+ [x] 删除话题
+ [x] 删除回复
+ [x] 修改话题内容
+ [x] 修改回复内容


### 仍然在设计中 api
+ 话题点赞 
+ 回复点赞与反对
+ 话题收藏
+ 话题分享
+ 消息通知（未读消息与以读消息）


## 三.开发环境
### MySQL 5.7
- 腾讯云服务器
- 数据 CURD
### Redis 3.2.100
- 腾讯云服务器
- 目前用前用于邮件服务计时器（单用户发送间隔 60s）
### FTP
- 腾讯云服务器
- window server 2012 自带 FTP 服务
- Neubbs 图片服务器，用户头像上传与储存

### Nginx 1.13.7
- 腾讯云服务器
- Http 代理访问服务器
- 访问 Neubbs FTP 目录，用于访问用户图片文件