+ version: 0.0.1
+ release time: 2017-10-25
+ executor：topLynch
+ expect finish time： 2017-11-2


### 目的
+ 考虑不同情况的 input 与 output，对 api 进行 BUG 测试，安全性测试（权限测试）

### 测试环境
+ 项目运行环境（pull Github 最新版本，本地 Tomcat 运行）

### 建议方式
+ PostMan（谷歌插件）
+ JUnit（编写 Test case）
+ QTP
+ shell 脚本

### 待测 api（需对已完成 api 进行测试）
+ 请参考[后端 API 交互协议](https://github.com/nuitcoder/neubbs/wiki/%E5%90%8E%E7%AB%AF-API-%E4%BA%A4%E4%BA%92%E5%8D%8F%E8%AE%AE)
+ 需对已完成 api 进行测试



### 每项 api 测试
+ 输入场景分析（简短语言顺序列出可能出现情况）
+ 参数测试（1.参数不存在；2.参数格式；3.参数错误）
+ 安全性测试（1.登录认证；2.用户激活认证；3.管理员权限）（不同用户操作api情况）
+ 结果分析（1.页面 api 返回结果；2.控制台 log 输出；3.数据库影响）