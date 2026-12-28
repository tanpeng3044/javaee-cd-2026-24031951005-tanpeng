# AI_LOG（AI 使用记录）

> 说明：本文件记录本学期 Java EE 课程设计过程中使用 AI 工具的情况，包括用了什么工具、问了什么、AI 给了什么结果、我做了哪些核对和修改。所有代码和文档均已在本机运行/对照源码核实。

## 使用记录

| 日期 | 工具 | 用途 / 提问要点 | AI 给出的结果 | 我的核对与修改 |
| --- | --- | --- | --- | --- |
| 2026-11-03 | 豆包 | 题目：J4A 班级学生成绩管理系统，要求 Servlet + JSP + MySQL，生成 Maven Web 工程骨架 | 给出 `pom.xml`、`sql/init.sql`、`User`/`Score` 实体、`UserDAO`/`ScoreDAO`、`LoginServlet`/`LogoutServlet`/`TeacherServlet`/`StudentServlet` 和 4 个 JSP 页面的初稿 | 在本机 MySQL 8.0 执行 `sql/init.sql` 建库建表；把 `DBUtil` 的数据库密码改成自己环境的密码；按 `util/model/dao/servlet` 分包放入 `src/main/java/com/example/score`，在 IDEA 里配置 Tomcat 10 跑通 |
| 2026-11-03 | 豆包 | 报错排查：Tomcat 10 部署后访问 404、JSP 标签不生效 | 指出 Tomcat 10 使用 `jakarta.servlet.*` 命名空间，JSTL 要改成 `jakarta.tags.core` / `jakarta.tags.fmt`，并给出依赖版本 | 把 Servlet 的 import、`web.xml` 的 schema、JSP 的 taglib 全部从 `javax.*` 批量改为 `jakarta.*`；在 `pom.xml` 中确认 `jakarta.servlet-api 6.0.0`、`jakarta.servlet.jsp.jstl 3.0.1`、`mysql-connector-j 8.0.33` |
| 2026-11-03 | 豆包 | 界面美化：登录页、教师工作台、学生页的样式太朴素 | 给出渐变背景、卡片式布局、统计卡片和表格样式 | 采纳了样式，按自己页面的 EL 变量和 JSTL 判断（`c:if test="${s.score >= 60}"`）调整了代码，确认页面显示和交互正常 |
| 2026-11-05 | 豆包 | 排查 `git push` 报 443 超时和 `Bad credentials` | 说明 GitHub 已不支持账号密码推送，要用 Personal Access Token，并说明 PAT 需要勾选 `repo` 权限 | 重新生成带 repo 权限的令牌，确认远程仓库 `javaee-homework` 中的代码、SQL、README 与本地一致 |
| 2026-11-26 ~ 2026-11-28 | 豆包 / CodeBuddy | 撰写 JavaEE 实验 1~8 的实验报告和课程总结 | 给出每份报告的结构、实验步骤文字、问题与解决方法 | 按老师模板逐份修改排版，截图全部来自自己电脑上的真实运行结果，删掉了与自己的代码不一致的内容 |
| 2026-12-28 | 豆包 | 按老师要求把原选题仓库迁移为课程设计仓库 `javaee-cd-2026-24031951005-tanpeng`，补写课程设计文档 | 给出 `需求文档.md`、`架构与数据库文档.md`、`AI_LOG.md` 初稿和 README 补充说明 | 对照 `src` 源码和 `sql/init.sql` 逐条核对类名、方法名、URL 和表字段，把文档里与代码不一致的地方改掉后再提交 |

## 说明

1. 代码中的核心业务逻辑（登录分流、教师端成绩增删改查、平均分与及格率统计、学生端个人成绩查询）都由我实际部署到 Tomcat 10 + MySQL 8.0 运行验证过。
2. AI 生成的内容只作为初稿和排错参考，最终提交的代码与文档以仓库中的版本为准。
3. 后续每一轮按老师评语修改仓库时，会继续在本文件中补充对应的 AI 使用记录。