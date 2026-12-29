# 在线投票与结果统计系统

[99源码网首页](https://ym.maptoface.com/) · [GitHub](https://github.com/ouyangxiaobai/online-voting-servlet) · [Gitee](https://gitee.com/asdfasdasdfe/online-voting-servlet)

系统以投票主题和选项为核心，管理端维护题目，前台展示投票表单。QuestionManage 处理题目，ShowSurvey 展示内容，StatisManage 负责结果统计。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 在线投票首页

![在线投票首页](docs/1.png)

### 投票选项编辑

![投票选项编辑](docs/2.png)

### 投票结果统计

![投票结果统计](docs/3.png)

### 后台投票管理

![后台投票管理](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 9 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_toupiao CHARACTER SET utf8mb4;
USE db_toupiao;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8，将 src 设为源码及资源目录，WebContent 设为 Web 根目录。按依赖清单补齐类库后部署到 Tomcat 8.5。 在 [Tomcat 数据源](WebContent/META-INF/context.xml) 填写本地连接参数。保留资源名称，将 JDBC 驱动放在容器可加载的位置，访问 index.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/wenjuan`，访问 `http://localhost:8080/wenjuan/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

建立含两个选项的测试主题，分别投票并检查统计条形图。核对总票数，再检查主题关闭后的前台状态。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
commons-fileupload-1.2.1.jar
commons-io-1.3.2.jar
msbase.jar
mssqlserver.jar
msutil.jar
mysql-connector-java-8.0.11.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
