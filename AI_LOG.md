# AI_LOG（AI 使用记录）

> 说明：本文件记录本学期 Java EE 课程设计过程中使用 AI 工具的情况，包括用了什么工具、问了什么、AI 给了什么结果、我做了哪些核对和修改。所有代码和文档均已在本机运行/对照源码核实。

## 使用记录

| 日期 | 工具 | 用途 / 提问要点 | AI 给出的结果 | 我的核对与修改 |
| --- | --- | --- | --- | --- |
| 2026-11-03 | 豆包 | 题目：J4A 班级学生成绩管理系统，要求 Servlet + JSP + MySQL，生成 Maven Web 工程骨架 | 给出 `pom.xml`、`sql/init.sql`、`User`/`Score` 实体、`UserDAO`/`ScoreDAO`、`LoginServlet`/`LogoutServlet`/`TeacherServlet`/`StudentServlet` 和 4 个 JSP 页面的初稿 | 在本机 MySQL 8.0 执行 `sql/init.sql` 建库建表；核对 `DBUtil` 连接参数与本地环境一致（`DB_USER=root`、`DB_PASSWORD=root`，URL 指向 `localhost:3306/score_system`）；按 `util/model/dao/servlet` 分包放入 `src/main/java/com/example/score`，在 IDEA 里配置 Tomcat 10 跑通 |
| 2026-11-03 | 豆包 | 报错排查：Tomcat 10 部署后访问 404、JSP 标签不生效 | 指出 Tomcat 10 使用 `jakarta.servlet.*` 命名空间，JSTL 要改成 `jakarta.tags.core` / `jakarta.tags.fmt`，并给出依赖版本 | 把 Servlet 的 import、`web.xml` 的 schema、JSP 的 taglib 全部从 `javax.*` 批量改为 `jakarta.*`；在 `pom.xml` 中确认 `jakarta.servlet-api 6.0.0`、`jakarta.servlet.jsp.jstl 3.0.1`、`mysql-connector-j 8.0.33` |
| 2026-11-03 | 豆包 | 界面美化：登录页、教师工作台、学生页的样式太朴素 | 给出渐变背景、卡片式布局、统计卡片和表格样式 | 采纳了样式，按自己页面的 EL 变量和 JSTL 判断（`c:if test="${s.score >= 60}"`）调整了代码，确认页面显示和交互正常；逐页的变量替换与 JSTL 调整细节见下文《关键代码修改细节（2026-11-03 界面美化）》 |
| 2026-11-05 | 豆包 | 排查 `git push` 报 443 超时和 `Bad credentials` | 说明 GitHub 已不支持账号密码推送，要用 Personal Access Token，并说明 PAT 需要勾选 `repo` 权限 | 重新生成带 repo 权限的令牌，确认远程仓库 `javaee-homework` 中的代码、SQL、README 与本地一致 |
| 2026-11-26 | 豆包 / CodeBuddy | 撰写实验 1~4 报告：环境搭建与 Servlet 基础、学生成绩管理 MVC 与 JDBC、会话过滤器与 JSTL 改造、AI 辅助编程与个人项目选题 | 给出每份报告的章节结构、实验步骤文字、问题与解决方法 | 按老师模板逐份修改排版，对照自己工程里的类名、端口和截图核对，删掉与代码不一致的内容；截图全部来自自己电脑上的真实运行结果 |
| 2026-11-27 | 豆包 / CodeBuddy | 撰写实验 5~6 报告：改分闭环与独立部署、搭档项目独立部署与配对反馈 | 给出部署步骤、DEPLOY.md 的结构、问题排查思路和报告文字 | 按自己独立实例的端口 8085 / 8086 与真实命令修改；AI 建议中与课程 JavaEE8 + Tomcat 9 基线冲突的部分（如升级到 Tomcat 10）没有采纳 |
| 2026-11-28 | 豆包 / CodeBuddy | 实验 7 双向部署与加固：配置外置、`/health` 健康检查、冒烟脚本、部署决策说明 | 给出 AppConfig 配置读取顺序、HealthServlet 与 smoke-test 脚本的初稿，以及若干加固建议 | 逐条判断 AI 建议与 JavaEE8 + Tomcat 9 是否兼容：采纳配置外置、健康检查、冒烟脚本；拒绝引入 Spring Boot Actuator 等换技术栈的建议；在本机 8097 实例实测 `DB_PASSWORD` 环境变量覆盖、`/health` 返回 200/503 以及冒烟脚本退出码 |
| 2026-11-28 | 豆包 / CodeBuddy | 实验 8 GitHub 最终提交与课程总结：七项检查清单、20 次提交、AI 使用总结 | 给出章节骨架和 AI 使用总结的写作提纲 | 按自己仓库的实际情况（26 个 Java 源文件、6 个 JSP、20 次 commit、tag v1.0.0）核对填写；把 AI 初稿中残留的 Tomcat 10 命名空间改回 `javax` 后才提交 |
| 2026-12-28 | 豆包 | 按老师要求把原选题仓库迁移为课程设计仓库 `javaee-cd-2026-24031951005-tanpeng`，补写课程设计文档 | 给出 `需求文档.md`、`架构与数据库文档.md`、`AI_LOG.md` 初稿和 README 补充说明 | 对照 `src` 源码和 `sql/init.sql` 逐条核对类名、方法名、URL 和表字段，把文档里与代码不一致的地方改掉后再提交 |
| 2026-12-28 | 豆包 | 按老师第一轮评语修改文档：补全非功能需求、补全工程目录文件说明、修正 README 目录结构、补充实验报告与代码对应关系、补充实验 7~8 的 AI 使用记录 | 给出 NFR-05 ~ NFR-10 的文字、工程文件清单、README 目录树和实验报告对应表草稿 | 对照仓库实际文件逐项核对：`src/main/webapp/teacher/edit.jsp` 在仓库中确实存在、`Score.studentName` 为联表查询字段、`DBUtil` 的密码配置与本机一致；在仓库中按 `docs(需求文档)`、`docs(架构文档)`、`docs(README)`、`docs(AI_LOG)` 分条提交 |
| 2026-12-30 | 豆包 | 按第二轮评语修改仓库：补充 JSP / JSTL 依赖版本号、补充 web.xml 配置说明与 TeacherServlet / StudentServlet 职责划分、扩充边界测试数据、补充 JSTL / EL 修改细节、补充实验报告的提交记录 | 给出各文档的补全文字、15 条测试数据、web.xml 配置说明和控制器职责说明的草稿 | 对照实际代码核对：web.xml 确实只有欢迎页、Servlet 映射全部用 `@WebServlet` 注解、编码在 `doPost()` 中用 `setCharacterEncoding("UTF-8")` 设置；核算 15 条数据的平均分 71.73、及格率 73.33%；更新 `sql/init.sql`，并按 `docs(需求文档)`、`docs(架构文档)`、`feat(sql)`、`docs(AI_LOG)`、`docs(实验报告)`、`docs(README)` 规范格式提交 |
| 2026-12-30 | 豆包 | 答辩演示前扩充系统功能：教师端成绩筛选（按学生、及格状态）、等级列、总记录数与及格 / 不及格数统计；学生端已修科目数和及格科目数 | 给出 `ScoreDAO.search` / `countAll` / `countPass`、`TeacherServlet.showList` 筛选参数处理和 JSP 筛选表单 / 统计卡片的改法 | 没有直接照搬 AI 代码：筛选 SQL 的学生 ID 先用 `Integer.parseInt` 校验再走 `PreparedStatement` 占位符绑定，及格条件用固定片段 `score >= 60` / `score < 60`；班级统计仍走 `AVG`、`SUM`、`COUNT(*)` 聚合 SQL，不受筛选影响；改完重新编译并在 Tomcat 10 + MySQL 8.0 中用 teacher 实测筛选、重置、增删改，2024001 登录核对个人统计 |
| 2026-12-30 | 豆包 | 答辩前加固登录异常处理与登录页输出：数据库连接失败时友好提示并保留已填账号，登录页错误提示和账号回显做转义 | 给出 `UserDAO.login` 向上抛出 `SQLException`、`LoginServlet.doPost` 分别捕获“账号或密码错误 / 数据库连接失败”、`login.jsp` 用 `<c:out>` 输出错误并用 `fn:escapeXml` 回填账号的改法 | 没有把异常继续吞成 null：修改 `UserDAO.login` 声明 `throws SQLException`，`LoginServlet` 捕获后设置固定提示 `数据库连接失败，请稍后再试` 并 `forward` 回登录页；`username` 放到 request 中回填、密码不回填；用 MySQL `max_connections=3` 占满连接的方式实测登录页出现数据库失败提示且账号保留，并测了带引号/尖括号的账号被转义为 `&#034;`、`&lt;` |

## 关键代码修改细节（2026-11-03 界面美化）

AI 给出的美化方案是通用模板（示例里用 `list`、`item`、`status` 等占位变量），把它落到本项目时，逐页对照自己的 EL 变量和 JSTL 语法改了以下地方：

1. **教师工作台 `teacher/list.jsp`**
   - 统计卡片：把模板里的 `${stats.avg}` / `${stats.rate}` 改为 Controller 放进 request 的 `${avg}`、`${passRate}`，用 `<fmt:formatNumber value="${avg}" maxFractionDigits="2"/>` 格式化，并在及格率后直接补 `%`。
   - 成绩表格：用 `<c:forEach items="${list}" var="s">` 遍历 `Score` 对象，列依次取 `${s.id}`、`${s.studentName}`、`${s.subject}`、`${s.score}`；及格判断改为 `<c:choose><c:when test="${s.score >= 60}">及格</c:when><c:otherwise>不及格</c:otherwise></c:choose>`（模板用单个 `c:if`，改成 `c:choose` 让不及格也有分支）。
   - 空列表提示：增加 `<c:if test="${empty list}">暂无成绩数据</c:if>`。
   - 学生下拉框：`<c:forEach items="${students}" var="st"><option value="${st.id}">${st.username}</option></c:forEach>`。
   - 所有链接和表单 action 前统一加 `${pageContext.request.contextPath}`（应用部署在 `/score` 上下文下，不能写死 `/teacher/list`）；删除链接的 `onclick` 加 `return confirm('确认删除这条成绩？')`。
   - 页面右上角登录用户名改为 `${sessionScope.loginUser.username}`，退出链接用 `${pageContext.request.contextPath}/logout`。

2. **修改成绩页 `teacher/edit.jsp`**
   - 学生下拉框用 `<c:forEach items="${students}" var="st">`，并在 `<option>` 里用 `<c:if test="${st.id == score.studentId}">selected</c:if>` 回显当前学生；
   - 科目、分数分别回填 `${score.subject}`、`${score.score}`，分数输入框保留 `type="number" step="0.5" min="0" max="100"`；
   - 用 `<input type="hidden" name="id" value="${score.id}">` 把成绩 ID 带进 POST 表单，保证能定位到要改的记录。

3. **学生页 `student/my.jsp`**
   - 个人平均分用 `${myAvg}` 配合 `<fmt:formatNumber maxFractionDigits="2"/>` 显示；成绩列表用 `<c:forEach items="${myList}" var="s">`，及格判断同样用 `<c:choose>` + `${s.score >= 60}`；空列表用 `<c:if test="${empty myList}">老师还没给你录成绩</c:if>`。

4. **登录页 `login.jsp`**
   - AI 给的登录页模板只管样式，实际落地时补了 JSTL 标签库 `jakarta.tags.core` 和 `jakarta.tags.functions`：错误提示由原来的 JSP 表达式 `<%= request.getAttribute("error") %>` 改为 `<c:out value="${error}"/>`，账号输入框用 `value="${fn:escapeXml(username)}"` 回填；密码框保持 `type="password"` 且不回填，表单 `method="post"`、action 写成 `${pageContext.request.contextPath}/login`。这样登录失败或数据库异常时既能保留已填账号，又不会把账号里的引号、尖括号原样拼进 HTML。

> 说明：AI 示例里还有 `<c:forEach begin="0" end="4">` 之类的演示代码，实际页面不需要，已删除。以上改完后再在 Tomcat 10 + MySQL 8.0 里用 teacher 和 2024001 两个账号逐页点过，确认统计、列表、回显和及格判断都正常。

## 数据库连接配置核对（2026-12-28）

- 文件：`src/main/java/com/example/score/util/DBUtil.java`
- `DB_USER = "root"`，`DB_PASSWORD = "root"`；URL：`jdbc:mysql://localhost:3306/score_system?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8`
- 本机 MySQL 8.0 的 root 账号密码同样为 `root`，与代码中的配置一致；`sql/init.sql` 已在本机执行，`score_system` 库中建好了 `user`、`score` 两张表。
- 如果换到密码不同的机器，只需按 `DBUtil.java` 的注释修改 `DB_PASSWORD`，其它代码不用动。

## 说明

1. 代码中的核心业务逻辑（登录分流、教师端成绩增删改查、平均分与及格率统计、学生端个人成绩查询）都由我实际部署到 Tomcat 10 + MySQL 8.0 运行验证过。
2. AI 生成的内容只作为初稿和排错参考，最终提交的代码与文档以仓库中的版本为准。
3. 后续每一轮按老师评语修改仓库时，会继续在本文件中补充对应的 AI 使用记录。
