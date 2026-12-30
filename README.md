# J4A 班级学生成绩管理系统

技术栈：**JavaEE（Jakarta EE）+ Servlet + JSP + MySQL 8.0 + Tomcat 10 + Maven**

课程设计仓库：`javaee-cd-2026-24031951005-tanpeng`

课程设计文档：[需求文档](需求文档.md) ｜ [架构与数据库文档](架构与数据库文档.md) ｜ [AI_LOG](AI_LOG.md) ｜ [实验报告与代码对应说明](实验报告与代码对应说明.md) ｜ 数据库脚本：[sql/init.sql](sql/init.sql)

---

## 一、功能清单

| 角色 | 功能 |
| --- | --- |
| 教师 | 登录、录入成绩、修改成绩、删除成绩、查看全班成绩、按学生和及格状态筛选成绩、查看等级 / 是否及格、查看班级统计（总记录数、平均分、及格率、及格 / 不及格记录数） |
| 学生 | 登录、查询自己的成绩、查看个人统计（平均分、已修科目数、及格科目数） |

> 班级统计口径：平均分 = 全部成绩的平均值，及格率 = ≥60 分记录占比；筛选只影响下方列表，不影响顶部班级统计。

测试账号（密码都是 `123456`）：

- 教师：`teacher`
- 学生：`2024001` / `2024002` / `2024003`

初始示例成绩共 15 条（3 名学生 × 5 门科目，含 0、59.5、60、100 等边界分数），完整数据见 [sql/init.sql](sql/init.sql)。

---

## 二、目录结构

以下目录结构与仓库中的实际文件一致（省略 `.git/`）：

```
javaee-cd-2026-24031951005-tanpeng/
├── README.md                          # 项目说明 + 运行步骤
├── 需求文档.md                         # 需求规格说明
├── 架构与数据库文档.md                  # 架构、类设计与数据库设计
├── AI_LOG.md                          # AI 使用记录
├── 实验报告与代码对应说明.md             # 8 份实验报告的内容摘要与代码对应
├── pom.xml                            # Maven 配置（war，finalName=score）
├── sql/
│   └── init.sql                       # 建库 + 建表 + 测试数据
├── src/main/java/com/example/score/
│   ├── util/DBUtil.java               # 数据库连接（MySQL 密码在这里改）
│   ├── model/User.java                # 用户实体
│   ├── model/Score.java               # 成绩实体
│   ├── dao/UserDAO.java               # 用户登录、查学生列表
│   ├── dao/ScoreDAO.java              # 成绩 CRUD、筛选、平均分、及格率、记录计数
│   └── servlet/
│       ├── LoginServlet.java          # /login
│       ├── LogoutServlet.java         # /logout
│       ├── TeacherServlet.java        # /teacher/list、/teacher/edit、/teacher/delete
│       └── StudentServlet.java        # /student/my
├── src/main/webapp/
│   ├── WEB-INF/web.xml                # 欢迎页 login.jsp
│   ├── login.jsp                      # 登录页
│   ├── teacher/list.jsp               # 教师主页：统计 + 筛选 + 列表 + 新增
│   ├── teacher/edit.jsp               # 修改成绩
│   └── student/my.jsp                 # 学生主页
├── 24031951005-谭棚-JavaEE实验1-环境搭建与Servlet基础.docx
├── 24031951005-谭棚-JavaEE实验2-学生成绩管理MVC与JDBC.docx
├── 24031951005-谭棚-JavaEE实验3-会话过滤器与JSTL改造.docx
├── 24031951005-谭棚-JavaEE实验4-AI辅助编程与个人项目选题.docx
├── 24031951005-谭棚-JavaEE实验5-改分闭环与独立部署.docx
├── 24031951005-谭棚-JavaEE实验6-搭档项目独立部署与配对反馈.docx
├── 24031951005-谭棚-JavaEE实验7-双向部署与加固.docx
├── 24031951005-谭棚-JavaEE实验8-GitHub最终提交与课程总结.docx
├── .idea/                             # IntelliJ IDEA 工程配置
└── target/                            # Maven 构建输出（编译产物）
```

说明：`src/main/webapp/teacher/edit.jsp`（修改成绩页）在仓库中已存在，对应 `TeacherServlet` 的 `/teacher/edit` 路由；上面的目录清单与仓库实际文件一一对应。

---

## 三、运行环境说明

本项目运行在 **Tomcat 10** 上。Tomcat 10 及以后版本使用 **Jakarta EE** 命名空间，
Servlet 相关包名是 `jakarta.servlet.*`，而不是旧的 `javax.servlet.*`。

对应依赖版本（见 `pom.xml`）：

| 依赖 | 版本 |
| --- | --- |
| jakarta.servlet-api | 6.0.0 |
| jakarta.servlet.jsp-api | 3.0.0 |
| jakarta.servlet.jsp.jstl（Glassfish 实现） | 3.0.1 |
| mysql-connector-j | 8.0.33 |
| JDK | 17 |

JSP 页面中的 JSTL 标签库使用 Jakarta 命名空间：

```jsp
<%@ taglib prefix="c" uri="jakarta.tags.core" %>
<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>
```

---

## 四、IDEA 跑通步骤

### 1. 建数据库

在项目根目录执行：

```bash
mysql -u root -p < sql/init.sql
```

或者登录 MySQL 后执行：

```sql
SOURCE 项目根目录/sql/init.sql;
```

成功后用 `SHOW DATABASES;` 能看到 `score_system`。

### 2. 确认数据库密码

打开 `src/main/java/com/example/score/util/DBUtil.java`，确认密码与本机 MySQL 一致（仓库中的当前配置是 `root` / `root`）：

```java
private static final String DB_PASSWORD = "root";
```

### 3. 导入项目

1. IDEA → `File` → `Open` → 选择项目根目录（含 `pom.xml` 的文件夹）。
2. 等 Maven 依赖下载完成。
3. `File` → `Project Structure` → `Project`，SDK 选择 JDK 17。

### 4. 配置 Tomcat 10

1. 右上角运行配置 → `Edit Configurations` → `+` → `Tomcat Server` → `Local`。
2. Application server 选择 Tomcat 10 主目录 `/usr/share/tomcat10`。
3. 切到 `Deployment` 标签 → `+` → `Artifact` → 选 `student-score-system:war exploded`。
4. Application context 改成 `/score`。

### 5. 启动

点绿色三角启动，控制台出现 `Server startup in xxx ms` 即成功。浏览器访问：

```
http://localhost:8080/score/login.jsp
```

用 `teacher / 123456` 登录测试录入成绩，再用 `2024001 / 123456` 查看学生端。

---

## 五、常见问题

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 中文乱码 | 请求编码未设置 | Servlet 已统一 `setCharacterEncoding("UTF-8")` |
| `Communications link failure` | MySQL 未启动或密码错误 | `sudo systemctl start mysql`；检查 DBUtil |
| `Unknown database 'score_system'` | 未执行 init.sql | 回到第一步 |
| Tomcat 报 `ClassNotFoundException: jakarta.servlet...` | 依赖或包名不匹配 | 确认使用 Tomcat 10 与 jakarta 依赖 |
| 404 | 未部署 Artifact 或 context 错误 | 检查 Deployment 与 `/score` |

---

## 六、主要访问路径

| 路径 | 说明 |
| --- | --- |
| `/score/login.jsp` | 登录页 |
| `POST /score/login` | 登录接口 |
| `/score/teacher/list` | 教师主页（列表 + 筛选 + 统计 + 新增），筛选示例：`/score/teacher/list?studentId=3&pass=fail`（`studentId` 为学生表主键，3 对应账号 2024002；`pass` 可取 `pass` / `fail`） |
| `/score/teacher/edit?id=x` | 编辑成绩 |
| `/score/student/my` | 学生主页（我的成绩） |
| `/score/logout` | 退出 |

---

## 七、实验报告与代码的对应关系

仓库根目录放了本学期 Java EE 实验 1~8 的 8 份报告（`.docx`），完整摘要见 [实验报告与代码对应说明](实验报告与代码对应说明.md)。简要对应如下：

| 实验 | 实验主题 | 对应本仓库的代码 / 文档 |
| --- | --- | --- |
| 实验 1 | 环境搭建与 Servlet 基础 | `pom.xml`、`web.xml`、`LoginServlet.java`、`login.jsp` |
| 实验 2 | 学生成绩管理 MVC 与 JDBC | `sql/init.sql`、`model/User.java`、`model/Score.java`、`dao/UserDAO.java`、`dao/ScoreDAO.java`、`util/DBUtil.java`、`teacher/list.jsp`、`student/my.jsp` |
| 实验 3 | 会话、过滤器与 JSTL 改造 | `LoginServlet` 的 `loginUser` Session、`TeacherServlet.isTeacher()`、`StudentServlet` 的角色校验、各 JSP 中的 JSTL / EL |
| 实验 4 | AI 辅助编程与个人项目选题 | `AI_LOG.md` 中的 AI 使用记录；本课程设计选题“J4A 班级学生成绩管理” |
| 实验 5 | 改分闭环与独立部署 | `TeacherServlet` 的 `/teacher/edit`、`teacher/edit.jsp`、`ScoreDAO.update()`、`README.md` 的部署步骤 |
| 实验 6 | 搭档项目独立部署与配对反馈 | 部署与排查方法对应 `README.md` 第四、五节 |
| 实验 7 | 双向部署与加固 | 配置集中管理（`DBUtil.java`）与部署验证（`README.md`）；实验七的 classscore7 工程代码不在本仓库 |
| 实验 8 | GitHub 最终提交与课程总结 | `README.md` 的目录与部署说明、`AI_LOG.md` 的 AI 使用总结、规范的提交信息 |

---

## 八、提交规范

自 2026-12-28 第二轮修改起，提交信息统一使用“类型(范围): 描述”的格式，例如：

- `docs(需求文档): 补全 NFR-05 ~ NFR-10 非功能需求`
- `docs(架构文档): 补全工程目录文件说明`
- `docs(README): 修正目录结构描述`
- `docs(AI_LOG): 补充实验 7~8 的 AI 使用记录`
- `feat(sql): 扩充测试数据覆盖多科目与边界分数`
- `docs(实验报告): 补充各实验关键代码的提交记录与修改要点`
- `feat(教师端): 成绩列表支持按学生和及格状态筛选并补充统计`

