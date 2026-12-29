# 数据库系统 · 学习通作业归档

> 超星学习通「数据库系统」（哈尔滨理工大学）课程作业的整理归档。题干只认平台原图，逐题挂章节回链，答案默认折叠（点击展开）。
> **课程归属**：courseId=266652771（学习通课程列表中的「数据库系统」，抓取前用 verify_course.py 回验 PASS）。课程链接与账号信息不入库。

## 一、作业清单

| 序号 | 文件 | 平台作业名 | 题量 | 满分 | 状态（抓取时） | 答案口径 |
|---|---|---|---|---|---|---|
| 01 | [01_作业1_9.8_关系代数.md](01_作业1_9.8_关系代数.md) | 作业1-9.8 | 1（含 a/b/c 三小问） | 100 | 待批阅 | 平台参考答案已公布，逐题对照 |
| 02 | [02_作业2_9.17_SQL查询与更新.md](02_作业2_9.17_SQL查询与更新.md) | 作业2-9.17 | 1（含 1.a–1.d、2.a–2.f 十小问） | 100 | 待批阅 | 平台参考答案（SQL 文本），逐条一致 |
| 03 | [03_作业3_10.13_关系代数与关系演算.md](03_作业3_10.13_关系代数与关系演算.md) | 作业3-10.13 | 2（含 5 小问） | 100 | 待批阅 | 平台参考答案（公式图已转写为纯文本） |
| 04 | [04_作业4_12.01_综合练习.md](04_作业4_12.01_综合练习.md) | 作业4-12.01 | 23 | 100 | 未交（已记为作答中） | 教材推导，存疑处逐题标注 |

> 该课程平台共有 4 次作业，本目录已全部归档：作业1-9.8、作业2-9.17、作业3-10.13（均待批阅，参考答案已公布）与作业4-12.01（未交）。

### 本批新增（2026-12-13）

- 新增 01、02、03 三份，与已有 04 合并为完整 4 份。
- 三份题干均为平台原图（assets/ch01_q01.png、ch02_q01.png、ch03_q01.png、ch03_q02.png），截取时隐藏了答案区、富文本工具栏与浮动顶栏。
- 章节链接升级为 **文件 + 小节锚点**：形如 `../第2章_关系数据库/知识点复习详细版.md#ch2-relalg`，点击直接落到对应小节，不必从头翻。04 原有的 34 处章节链接本次同步升级（30 处补锚点，其余为其自身即单主题文件）。
- 反哺：第2章、第3章、第5章笔记各新增「作业印证」小节（只增不删）；第3章另补一小节「常用字符串函数与条件查询」，补上原笔记缺失而作业考到的考点。

## 二、答案速查

### 01 · 作业1-9.8（关系代数）

| 小问 | 查询 | 答案 |
|---|---|---|
| a | 居住在 Miami 的员工姓名 | π<sub>person-name</sub>(σ<sub>city='Miami'</sub>(employee)) |
| b | 工资 > 100000 的员工姓名 | π<sub>person-name</sub>(σ<sub>salary&gt;100000</sub>(works)) |
| c | 住在 Miami 且工资 > 100000 | π<sub>person-name</sub>(σ<sub>city='Miami' ∧ salary&gt;100000</sub>(employee ⋈ works)) |

> c 另有等价解（选择下推）：π<sub>person-name</sub>(σ<sub>city='Miami'</sub>(employee) ⋈ σ<sub>salary&gt;100000</sub>(works))，本人作答即此写法。

### 02 · 作业2-9.17（SQL 查询与更新）

| 小问 | 要点 | 答案骨架 |
|---|---|---|
| 1.a | 至少一门 CS 课的学生姓名 | `SELECT DISTINCT student.name FROM student, takes, course WHERE student.ID=takes.ID AND takes.course_id=course.course_id AND course.dept_name='Comp. Sci.'` |
| 1.b | 2009 年前没选过任何课 | `SELECT ID,name FROM student WHERE NOT EXISTS (SELECT * FROM takes WHERE takes.ID=student.ID AND year &lt; 2009)` |
| 1.c | 每系最高工资 | `SELECT dept_name, MAX(salary) FROM instructor GROUP BY dept_name` |
| 1.d | 各系最高工资中的最低值 | `SELECT MIN(max_salary) FROM (SELECT dept_name, MAX(salary) AS max_salary FROM instructor GROUP BY dept_name) dept_max` |
| 2.a | 建课程 CS-001 | `INSERT INTO course VALUES ('CS-001','Weekly Seminar','Comp. Sci.',0)` |
| 2.b | 建 2009 秋课程段 sec_id=1 | `INSERT INTO section VALUES ('CS-001','1','Fall',2009,NULL,NULL,NULL)` |
| 2.c | CS 系学生全选修该段 | `INSERT INTO takes SELECT ID,'CS-001','1','Fall',2009,NULL FROM student WHERE dept_name='Comp. Sci.'` |
| 2.d | 删 Chavez 的该段选课 | `DELETE FROM takes WHERE course_id='CS-001' AND sec_id='1' AND semester='Fall' AND year=2009 AND ID IN (SELECT ID FROM student WHERE name='Chavez')` |
| 2.e | 删课程 CS-001 | 先 `DELETE FROM section WHERE course_id='CS-001'`，再 `DELETE FROM course WHERE course_id='CS-001'`；不先删课程段则按外码动作：RESTRICT 拒绝 / CASCADE 级联 / SET NULL 不可行（主码列） |
| 2.f | 删课程名含 database 的全部选课 | `DELETE FROM takes WHERE course_id IN (SELECT course_id FROM course WHERE LOWER(title) LIKE '%database%')` |

### 03 · 作业3-10.13（关系代数与关系演算）

| 小问 | 查询 | 答案 |
|---|---|---|
| Q1-a | 至少选了一门 CS 课的学生 | π<sub>ID,name</sub>(student ⋈ takes ⋈ σ<sub>dept_name='Comp. Sci.'</sub>(course)) |
| Q1-b | 2009 春前没选课的学生 ID+姓名 | A = π<sub>ID</sub>(σ<sub>year&lt;2009</sub>(takes))；B = π<sub>ID</sub>(student) − A；π<sub>ID,name</sub>(student ⋈ B) |
| Q1-c | 每系教师最高工资 | dept_name 𝒢 max(salary) (instructor) |
| Q2-a | First Bank 员工姓名（元组/域演算） | { t \| ∃w(w∈works ∧ w(company_name)="First Bank Corporation" ∧ t(employee_name)=w(employee_name)) }；{ ⟨n⟩ \| ∃c,s(⟨n,c,s⟩∈works ∧ c="First Bank Corporation") } |
| Q2-b | 上述员工姓名 + 居住城市 | { t \| ∃e∃w(e∈employee ∧ w∈works ∧ e(employee_name)=w(employee_name) ∧ w(company_name)="First Bank Corporation" ∧ t(employee_name)=e(employee_name) ∧ t(city)=e(city)) }；{ ⟨n,city⟩ \| ∃st,co,s(⟨n,st,city⟩∈employee ∧ ⟨n,co,s⟩∈works ∧ co="First Bank Corporation") } |

### 04 · 作业4-12.01（综合练习，23 题）

| 题 | 答案摘要 |
|---|---|
| 1 | 参照完整性；原子性 |
| 2 | 候选码 (A, C) |
| 3 | JDBC |
| 4 | 严格两阶段封锁（Strict 2PL） |
| 5 | CREATE INDEX … ON |
| 6–10 | ABC / ABD / ABC / ABC / ABC |
| 11–23 | 触发器、函数依赖与候选码、存储过程、脏读调度、三表连接、NOT EXISTS、建表与双外码、字符串函数、分组聚合、插入与调价、NOT EXISTS 删除、视图 CS_Borrow、E-R 转关系模式（详见题解折叠区） |

## 三、跨卷高频易错点

| 易错点 | 记法 |
|---|---|
| 外码 vs 主码的完整性 | 主码管实体完整性，外码管参照完整性；**主码列不能 SET NULL** |
| 关系代数 π 与 SQL SELECT 的去重差异 | π 自动去重（集合语义），SQL 要 DISTINCT |
| 差运算两侧属性集不一致 | 先各投影到公共属性，再做差 |
| 元组演算漏写等值连接条件 | 两个量词不给连接条件 = 笛卡尔积 |
| 域演算跨表用不同变量名 | 两表表示同一属性必须同名，同名即连接 |
| 分组聚集 𝒢 左下标为空 | 左下标空 = 全表一个值，不是每组一个值 |
| 聚集函数嵌套 | `MIN(MAX(...))` 非法，必须派生表或 CTE 两步 |
| 派生表忘写别名 | MySQL 直接报 "Every derived table must have its own alias" |
| NOT IN 遇上 NULL | 整体变 UNKNOWN，一行都查不出，优先 NOT EXISTS |
| 复合主码 DELETE 少写列 | takes 五列主码，少一列就误删别的课程段 |
| 插入顺序颠倒 | 有外码的表必须先插父表再插子表 |
| 删除父表不考虑外码动作 | 默认 RESTRICT 报错；CASCADE 连带删；SET NULL 若在外码上位于主码内则不可行 |
| 把「数据冗余」当并发问题 | 冗余是设计缺陷，脏读/丢失修改/不可重复读才是并发问题 |
| 跨表查询漏中间表 | Reader 与 Book 只能经 Borrow 相连；student 与 course 只能经 takes 相连 |

## 四、章节回链表

| 作业 | 覆盖章节 | 回写位置 |
|---|---|---|
| 01_作业1_9.8 | 第2章 关系数据库 | 第2章「作业印证（第1、3次作业 9.8 / 10.13）」 |
| 02_作业2_9.17 | 第3章 SQL、第5章 完整性 | 第3章「作业印证（第2次作业 9.17）」、第5章「作业印证（第2次作业 9.17）」 |
| 03_作业3_10.13 | 第2章 关系数据库 | 第2章「作业印证（第1、3次作业 9.8 / 10.13）」 |
| 04_作业4_12.01 | 第1–8、10、11、14 章 | 第3章 SQL、第5章 完整性、第6章 关系数据理论、第11章 并发控制、第14章 事务 |

### 锚点约定

作业题解里的 `**对应章节**` 一律写成 `../第N章_xxx/知识点复习详细版.md#锚点名`。锚点用 ASCII 短名，定义在目标文件中（形如 `<a id="ch2-relalg"></a>`，紧跟小节标题），保证任何 Markdown 渲染器都能精确跳转。

四份作业全部 65 处章节链接均已带锚点（04 原有的 34 处链接本次一并升级；仅"6.3 函数依赖""6.7 属性闭包"两处因其本身就是单主题文件、文件级链接已足够精确而保持原样）：

| 锚点 | 指向 |
|---|---|
| ch2-model / ch2-relalg / ch2-relalg-ext | 第2章 关系数据结构／关系代数（核心）／附加运算与扩展运算 |
| ch2-trc / ch2-drc / ch2-four | 第2章 元组关系演算／域关系演算／同一查询的四种写法 |
| ch3-dd / ch3-select / ch3-join / ch3-subq | 第3章 DDL（含索引）／SELECT／连接／嵌套查询 |
| ch3-set / ch3-agg / ch3-str / ch3-dml / ch3-view | 第3章 集合与派生表／聚集分组／字符串函数／数据修改／视图 |
| ch4-role / ch4-view | 第4章 角色 Role／视图 + 授权 |
| ch5-kinds / ch5-ref / ch5-ref2 / ch5-trigger | 第5章 三类完整性／外码违约三策略／参照完整性与违约处理／触发器 |
| ch6-fd | 第6章 函数依赖 FD |
| ch7-er | 第7章 逻辑设计：E-R 图 → 关系模式 |
| ch8-sp / ch8-trigger / ch8-jdbc | 第8章 存储过程／触发器／JDBC |
| ch10-log | 第10章 恢复实现技术（日志 Redo/Undo） |
| ch11-prob / ch11-proto / ch11-2pl | 第11章 并发三问题／三级封锁协议／两段锁协议 |
| ch14-acid / ch14-iso / ch14-sched | 第14章 ACID／隔离性／冲突可串行化 |
| ch2-hw / ch3-hw / ch5-hw | 各章「作业印证」小节 |

## 五、目录约定

- 题解：`NN_作业名.md`，每题一个 `### 第 N 题` 块，块内依次是折叠的答案与解析、拓展、知识总结、对应章节；平台整卷只有一个题目容器时用整卷模式（文件头 `<!-- cx-archive: v2 stem=whole-paper -->`），题干原图在「二、原题」节统一展示。
- 原图：`assets/chNN_qMM.png`（chNN 表示第 NN 次作业，qMM 表示该卷第 MM 个题目容器）。
- 校验：`check_md.py` 与 `check_links.py` 必须双 0 FAIL；章节锚点另用锚点校验脚本逐个比对目标文件里的 `<a id=…>`。
