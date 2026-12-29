# 老师期末题库 · SQL 语句题 48 题（5 组）· 逐题解析

> **来源**：《数据库系统期末复习题库》2026-12-14 老师下发（第 26–31 页），五组独立业务模式；答案对照《数据库系统期末复习参考答案》（第 19–30 页）逐条核对。
> **口径**：参考答案采用 **MySQL 8.4** 语法；满足题目指定方法且结果等价的写法同样得分，等价写法在「解析」里给出。
> **每题四件**：答案 → 解析 → 知识点总结 → 对应章节（锚点直达）。
> **卷面**：SQL 语句题这一档共 48 问，是全卷**分值最高**的一档（通常 30–40 分）。五组骨架高度同构：**两张实体表 + 一张 M:N 联系表**，所以"连接 + 分组 + 子查询"三板斧能覆盖 40 题以上。

## 〇、五组模式一览

| 组 | 业务 | 关系模式 | 题号 | 主考什么 |
|---|---|---|---|---|
| 第一组 | 图书销售 | Book(book_id 图书编号（主码）, title 图书名称, category 图书类别, price 图书单价, stock 库存数量) | 1–10 | 单表查询、排序、聚集、增删改（10 题最基础，必拿分） |
| 第二组 | 校园食堂消费 | Student(sid 学生编号（主码）, sname 学生姓名, dept 所属学院)、Dish(did 菜品编号（主码）, dname 菜品名称, price 菜品当前单价)、Purchase(sid, did, qty 累计购买数量；主码 (sid, did)) | 11–20 | 多表连接、GROUP BY / HAVING、左外连接 |
| 第三组 | 实验室设备借用 | Users(uid 用户编号（主码）, uname 用户姓名, dept 所属学院)、Device(did 设备编号（主码）, dname 设备名称, category 设备类别, price 设备单价)、Borrow(uid, did, days 借用时长（天）；主码 (uid, did)) | 21–30 | **子查询专项**（IN / NOT IN / 比较 / 极值） |
| 第四组 | 企业员工培训 | Employee(eid 员工编号（主码）, ename 员工姓名, dept 所属部门)、Course(cid 课程编号（主码）, cname 课程名称, hours 课程学时)、Training(eid, cid, score 培训成绩 0~100；主码 (eid, cid)) | 31–40 | DDL、视图、授权、增删改、分组、相关子查询 |
| 第五组 | 权限/索引/匹配/触发器/过程/函数 | 各题自带模式，字段含义见本组开头「各题字段含义」表 | 41–48 | 角色、视图授权、索引、LIKE 定位、触发器、存储过程、函数 |

## 一、按考点分布

| 考点 | 题号 | 题数 | 一句话判据 |
|---|---|---|---|
| 单表查询（`SELECT … WHERE`） | 1–7、11–12 | 9 | 条件与输出列全在一张表，**绝不连接** |
| 排序 / 去重 | 2、5、19 | 3 | `DISTINCT` 去重、`ORDER BY … DESC` 降序 |
| 模式匹配 `LIKE` | 4、44、45 | 3 | `%` 任意长、`_` 恰好一个字符，**定长要用定个数下划线** |
| 聚集 + 分组 | 6、7、16–19、39 | 7 | `GROUP BY` 后只有分组列与聚集函数可直接出现 |
| 分组后再筛 `HAVING` | 17 | 1 | 筛"组"用 HAVING，筛"行"用 WHERE |
| 多表连接 | 13–15、19、20 | 5 | M:N 联系表把两张实体表串起来 |
| 左外连接 | 20 | 1 | "包括没有…的"→ `LEFT JOIN` + `COUNT(从表列)` |
| 子查询（IN / NOT IN / 比较 / 极值） | 13、21–30、40 | 12 | "没有/从未"→ `NOT IN`；"高于平均"→ 比较子查询 |
| 数据更新（INSERT/UPDATE/DELETE） | 8–10、36–38 | 6 | 改/删必须带 WHERE，除非题目要求全表 |
| 数据定义（CREATE/ALTER） | 31、32、43 | 3 | 建表写全列定义 + 三类约束 |
| 视图 | 33、42 | 2 | `CREATE VIEW 名 AS SELECT …` |
| 权限与角色 | 34、35、41、42 | 4 | GRANT/REVOKE、`CREATE ROLE` 三步 |
| 触发器 / 存储过程 / 函数 | 46、47、48 | 3 | `AFTER INSERT … FOR EACH ROW`、`IN 参数`、`RETURNS` |

## 二、第一组：图书销售管理系统（1–10）


**本组字段含义**（对照题库原文 p26）

| 关系 | 字段 | 含义 |
|---|---|---|
| Book | book_id | 图书编号（主码） |
| Book | title | 图书名称 |
| Book | category | 图书类别 |
| Book | price | 图书单价 |
| Book | stock | 库存数量 |


> 模式：`Book(book_id, title, category, price, stock)`，`book_id` 为主码。**这一组是送分题**：10 题只用到 3 个语法块（查询 / 更新 / 聚集），必须全对。

<a id="sql-01"></a>

### 第 1 题（第3章 SQL）

**题干**：查询所有图书的全部信息。

<details>
<summary>展开答案与解析</summary>

**考点**：查询全部图书信息

**答案**：

```sql
SELECT * FROM Book;
```

**解析**：`*` 表示"所有列"，`SELECT *` 不写列名，顺序即建表时的顺序。"全部信息"＝不加 WHERE、不加 GROUP BY，一行都不能少。

**知识点总结**：`SELECT * FROM 表;` 是全表查询的最短形式；`*` 在生产中不推荐（列顺序随表结构变），但考试写它最稳。

**对应章节**：[第3章 SQL · 数据查询 SELECT](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-select)

</details>

<a id="sql-02"></a>

### 第 2 题（第3章 SQL）

**题干**：查询所有图书中不同的图书类别。

<details>
<summary>展开答案与解析</summary>

**考点**：所有不同的图书类别

**答案**：

```sql
SELECT DISTINCT category FROM Book;
```

**解析**："不同"是关键词，对应 `DISTINCT`。SQL 的查询结果默认是**包（bag）**语义、允许重复；要集合语义必须显式写 `DISTINCT`。漏写会返回每本书的类别（重复一堆"计算机"），是最常见扣分点。注意 `DISTINCT` 作用于**整个选择列表**，写成 `SELECT DISTINCT category, price` 就是"类别+单价"的组合去重，语义已变。

**知识点总结**：SQL 默认不去重，`DISTINCT` 才去重；它与关系代数的 π 不同——π 天然去重，SQL 的 SELECT 不天然去重。

**对应章节**：[第3章 SQL · 数据查询 SELECT](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-select)

</details>

<a id="sql-03"></a>

### 第 3 题（第3章 SQL）

**题干**：查询单价在 50 元至 100 元之间（包含 50 元和 100 元）的图书名称和单价。

<details>
<summary>展开答案与解析</summary>

**考点**：单价 50～100 元（含端点）的图书名称与单价

**答案**：

```sql
SELECT title, price FROM Book WHERE price BETWEEN 50 AND 100;
```

等价写法：

```sql
SELECT title, price FROM Book WHERE price >= 50 AND price <= 100;
```

**解析**：`BETWEEN a AND b` 在 SQL 中是**闭区间** `[a,b]`，含两端，正好对上"包含 50 元和 100 元"。若题目写"50 元以上、100 元以下"（不含端点）就必须改写成 `> 50 AND < 100`。两种写法执行计划相同，考试任选，但 `BETWEEN` 更短、更不易漏等号。

**知识点总结**：`BETWEEN a AND b` ⇔ `>= a AND <= b`（闭区间）；"以上/以下"含端点、"超过/不足"不含端点。

**对应章节**：[第3章 SQL · 数据查询 SELECT](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-select)

</details>

<a id="sql-04"></a>

### 第 4 题（第3章 SQL）

**题干**：查询图书名称中包含"数据库"三个字的所有图书信息。

<details>
<summary>展开答案与解析</summary>

**考点**：书名含"数据库"的图书

**答案**：

```sql
SELECT * FROM Book WHERE title LIKE '%数据库%';
```

**解析**："包含"＝出现在任意位置，因此前后都要加通配符 `%`（`%` 匹配任意长度字符串，含 0 个字符）。只写 `'数据库%'` 就变成"以数据库开头"，只写 `'%数据库'` 变成"以数据库结尾"，都会漏行。中文在 MySQL 8 默认 utf8mb4 下按字符匹配，不会因字节数出错。

**知识点总结**：`%` 任意长（可 0 个）、`_` 恰好一个字符；"包含"必须两端都有 `%`。含 `%`/`_` 字面量时用 `ESCAPE` 转义。

**对应章节**：[第3章 SQL · 字符串与条件查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-str)

</details>

<a id="sql-05"></a>

### 第 5 题（第3章 SQL）

**题干**：查询所有图书的名称、单价和库存数量，并按照单价从高到低排序。

<details>
<summary>展开答案与解析</summary>

**考点**：按单价从高到低显示名称、单价、库存

**答案**：

```sql
SELECT title, price, stock FROM Book ORDER BY price DESC;
```

**解析**：`ORDER BY` 是**最后执行**的子句（逻辑顺序：FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY），所以它可以引用 SELECT 里的列或别名。`DESC` 降序、"从高到低"必须是 `DESC`；`ASC` 是默认值，省略即升序——写成 `ORDER BY price` 就是从小到大，方向反了直接判错。

**知识点总结**：`ORDER BY 列 [ASC|DESC]`，默认 ASC；"从高到低/降序/最新在前"一律 DESC；多列排序写成 `ORDER BY a DESC, b ASC`。

**对应章节**：[第3章 SQL · 查询基本结构与附加运算](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-order)

</details>

<a id="sql-06"></a>

### 第 6 题（第3章 SQL）

**题干**：统计 Book 表中的记录总数。

<details>
<summary>展开答案与解析</summary>

**考点**：统计记录总数

**答案**：

```sql
SELECT COUNT(*) FROM Book;
```

**解析**：`COUNT(*)` 统计**行数**（含含空值的行），`COUNT(列名)` 统计该列**非空值个数**，两者在有 NULL 时结果不同。本题要"记录总数"，用 `COUNT(*)` 最稳。没有 GROUP BY 时整个表就是一组，聚集函数返回一行。

**知识点总结**：`COUNT(*)` 数行、`COUNT(列)` 数非空、`COUNT(DISTINCT 列)` 数不重复非空值；聚集函数忽略 NULL。

**对应章节**：[第3章 SQL · 聚集与分组](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-agg)

</details>

<a id="sql-07"></a>

### 第 7 题（第3章 SQL）

**题干**：查询"计算机"类别图书的平均单价。

<details>
<summary>展开答案与解析</summary>

**考点**："计算机"类图书的平均单价

**答案**：

```sql
SELECT AVG(price) FROM Book WHERE category = '计算机';
```

**解析**：先 WHERE 把范围缩到"计算机"类，再对该组的 price 求平均。注意执行顺序：WHERE 在聚集之前，所以它筛的是"行"，合法；若写成 `HAVING category='计算机'` 则必须先 GROUP BY，多此一举且易错。AVG 自动跳过 NULL，若某本书 price 为 NULL 不计入分母。

**知识点总结**：聚集 + 条件的标准式 `SELECT 聚集函数 FROM 表 WHERE 行条件`；AVG/SUM 忽略 NULL，分母是非空值个数。

**对应章节**：[第3章 SQL · 聚集与分组](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-agg)

</details>

<a id="sql-08"></a>

### 第 8 题（第3章 SQL）

**题干**：向图书表中插入一条新记录：图书编号 B101，图书名称"Python 程序设计"，类别"计算机"，单价 59 元，库存 100。

<details>
<summary>展开答案与解析</summary>

**考点**：插入一条新图书记录

**答案**：

```sql
INSERT INTO Book (book_id, title, category, price, stock)
VALUES ('B101', 'Python 程序设计', '计算机', 59, 100);
```

**解析**：`INSERT INTO 表(列清单) VALUES(值清单)` 要求**列与值一一对应、个数相同、类型兼容**。字符/日期要加单引号，数值不加。列清单写全可避免"表结构后来加列导致错位"。也可以省略列清单直接 `VALUES('B101','Python 程序设计','计算机',59,100)`，但那样必须**按建表顺序给全部列**，一旦有人加了列就报错。

**知识点总结**：`INSERT` 三要素——表名、列清单、值清单一一对应；字符串单引号；未列出的列取默认值或 NULL（非空列会报错）。

**对应章节**：[第3章 SQL · 数据更新](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dml)

</details>

<a id="sql-09"></a>

### 第 9 题（第3章 SQL）

**题干**：假设编号为 B101 的图书已存在，将其单价修改为 69 元。

<details>
<summary>展开答案与解析</summary>

**考点**：把 B101 的单价改为 69 元

**答案**：

```sql
UPDATE Book SET price = 69 WHERE book_id = 'B101';
```

**解析**：`UPDATE 表 SET 列=值 [,…] WHERE 条件`。**WHERE 绝不能漏**：漏了就是全表改价（数据库课最经典的"事故题"，也常被出成判断题）。`book_id` 是字符型主码，值要写单引号 `'B101'`；写成 `B101` 会被当成列名而报错。

**知识点总结**：`UPDATE` 必须带 WHERE 限定行；字符型主码加引号；一次改多列写成 `SET a=1, b=2`。

**对应章节**：[第3章 SQL · 数据更新](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dml)

</details>

<a id="sql-10"></a>

### 第 10 题（第3章 SQL）

**题干**：删除库存数量为 0 的所有图书记录。

<details>
<summary>展开答案与解析</summary>

**考点**：删除库存为 0 的图书记录

**答案**：

```sql
DELETE FROM Book WHERE stock = 0;
```

**解析**：`DELETE FROM 表 WHERE 条件` 删的是**行（元组）**，表结构仍在；这与 `DROP TABLE`（删表结构和数据）、`TRUNCATE TABLE`（清空全部行、不可回退、不触发触发器）是三件不同的事。同样，漏 WHERE 就是清空全表。

**知识点总结**：DELETE 删行、DROP 删表、TRUNCATE 清空；DELETE 可带 WHERE 且可回退（有日志时）。

**对应章节**：[第3章 SQL · 数据更新](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dml)

</details>

## 三、第二组：校园食堂消费管理系统（11–20）


**本组字段含义**（对照题库原文 p27；Purchase 主码为 (sid, did)）

| 关系 | 字段 | 含义 |
|---|---|---|
| Student | sid | 学生编号（主码） |
| Student | sname | 学生姓名 |
| Student | dept | 所属学院 |
| Dish | did | 菜品编号（主码） |
| Dish | dname | 菜品名称 |
| Dish | price | 菜品当前单价 |
| Purchase | sid | 学生编号（主码之一，引用 Student） |
| Purchase | did | 菜品编号（主码之一，引用 Dish） |
| Purchase | qty | 累计购买数量 |


> 模式：`Student(sid, sname, dept)`、`Dish(did, dname, price)`、`Purchase(sid, did, qty)`，`Purchase` 主码为 `(sid, did)`，外码分别引用 Student、Dish。**这一组考"连接 + 分组"**：凡是问"学生姓名 + 菜品名称"就必须三表连接。

<a id="sql-11"></a>

### 第 11 题（第3章 SQL）

**题干**：查询"计算机学院"所有学生的编号和姓名。

<details>
<summary>展开答案与解析</summary>

**考点**：计算机学院学生的编号和姓名

**答案**：

```sql
SELECT sid, sname FROM Student WHERE dept = '计算机学院';
```

**解析**：条件（dept）与输出列（sid、sname）全在 Student 一张表内，**不需要连接**。这是判断"要不要连表"的第一原则：看用到的属性是否都在同一张表。多连 Purchase 不仅慢，还会把"没买过菜的学生"过滤掉（内连接丢无匹配行），结果变少。

**知识点总结**：属性同表→单表查询；无匹配行要不要保留→决定内连接还是外连接。

**对应章节**：[第3章 SQL · 数据查询 SELECT](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-select)

</details>

<a id="sql-12"></a>

### 第 12 题（第3章 SQL）

**题干**：查询单价低于 10 元的所有菜品名称及单价。

<details>
<summary>展开答案与解析</summary>

**考点**：单价低于 10 元的菜品名称与单价

**答案**：

```sql
SELECT dname, price FROM Dish WHERE price < 10;
```

**解析**："低于"是严格小于 `<`，不含 10 元；若题目说"不超过 10 元"则用 `<= 10`。输出两列的顺序按题目要求的先后（菜品名称在前、单价在后），列顺序不影响判分但照抄题目更稳。

**知识点总结**：比较符与中文表述对照——低于/不足 → `<`；不超过/不大于 → `<=`；高于/超过 → `>`；不少于/至少 → `>=`。

**对应章节**：[第3章 SQL · 数据查询 SELECT](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-select)

</details>

<a id="sql-13"></a>

### 第 13 题（第3章 SQL）

**题干**：查询购买过编号为 D01 菜品的学生姓名。

<details>
<summary>展开答案与解析</summary>

**考点**：买过 D01 菜品的学生姓名

**答案**（连接写法）：

```sql
SELECT s.sname
FROM Student s JOIN Purchase p ON s.sid = p.sid
WHERE p.did = 'D01';
```

等价写法（子查询）：

```sql
SELECT sname FROM Student
WHERE sid IN (SELECT sid FROM Purchase WHERE did = 'D01');
```

**解析**：姓名在 Student、购买记录在 Purchase，必须跨两表。连接写法的关键是**连接条件 `s.sid = p.sid` 不能漏**——漏掉就退化成笛卡尔积（学生数 × 记录数），结果里会出现"张三买了李四买的菜"这类错配。子查询写法把"谁买过"先算出来，再回外层取姓名，语义更直观，且天然去重（IN 是集合判断）。

**知识点总结**：跨表 → 连接条件写在外码=主码上；"买过"类问题可用 `IN` 子查询替代连接；`JOIN` 漏 ON 条件 = 笛卡尔积。

**对应章节**：[第3章 SQL · 连接查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-join) ｜ [第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-14"></a>

### 第 14 题（第3章 SQL）

**题干**：查询学生购买的菜品名称及累计购买数量，要求显示学生姓名、菜品名称和购买数量。

<details>
<summary>展开答案与解析</summary>

**考点**：学生姓名、菜品名称、购买数量

**答案**：

```sql
SELECT s.sname, d.dname, p.qty
FROM Student s
JOIN Purchase p ON s.sid = p.sid
JOIN Dish d ON p.did = d.did;
```

**解析**：三张表两两相连：Student—Purchase 靠 `sid`，Purchase—Dish 靠 `did`，**Purchase 是桥梁**。姓名来自 Student、菜名来自 Dish，只连其中一条边都拿不到三列。别名（s/p/d）不是必须，但多表查询里能避免 `sid` 这类同名列的歧义报错（`Column 'sid' in field list is ambiguous`）。

**知识点总结**：M:N 联系表连接三表的标准链 `实体A ⋈ 联系表 ⋈ 实体B`；同名列必须用 `表名.列名` 或别名限定。

**对应章节**：[第3章 SQL · 连接查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-join)

</details>

<a id="sql-15"></a>

### 第 15 题（第3章 SQL）

**题干**：查询"计算机学院"学生购买过的所有不同的菜品名称。

<details>
<summary>展开答案与解析</summary>

**考点**：计算机学院学生买过的不同菜品名称

**答案**：

```sql
SELECT DISTINCT d.dname
FROM Student s
JOIN Purchase p ON s.sid = p.sid
JOIN Dish d ON p.did = d.did
WHERE s.dept = '计算机学院';
```

**解析**：两个坑：① 必须 `DISTINCT`——同一道菜被同院多个学生买过会产生多条重复菜名（区别于第 2 题，此处的重复来自**连接后的行**，不是原表重复）；② 过滤条件 `dept` 属于 Student，但要在**连接后**筛（或先筛 Student 再连，等价且更快）。

**知识点总结**：连接 + 投影几乎总要配 DISTINCT；选择可下推到连接之前（等价且中间结果更小）。

**对应章节**：[第3章 SQL · 连接查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-join)

</details>

<a id="sql-16"></a>

### 第 16 题（第3章 SQL）

**题干**：统计每个学院的学生人数，显示学院名称和学生人数。

<details>
<summary>展开答案与解析</summary>

**考点**：每个学院的学生人数

**答案**：

```sql
SELECT dept, COUNT(*) AS student_count
FROM Student
GROUP BY dept;
```

**解析**：`GROUP BY dept` 把同学院的行聚成一组，每组输出一行；`COUNT(*)` 数组内行数。规则铁律：SELECT 列表里**只能出现分组列和聚集函数**，写 `SELECT dept, sname, COUNT(*) … GROUP BY dept` 在 MySQL 关闭 ONLY_FULL_GROUP_BY 时能跑，但语义错误（sname 该取哪一行？），严格模式下直接报错。`AS` 起别名让结果列名可读，"学生人数"这种中文题意用 `student_count` 承接。

**知识点总结**：`GROUP BY 列` + 聚集函数 = 分组统计；SELECT 只能放分组列与聚集函数；别名用 `AS`。

**对应章节**：[第3章 SQL · 聚集与分组](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-agg)

</details>

<a id="sql-17"></a>

### 第 17 题（第3章 SQL）

**题干**：查询学生人数超过 30 人的学院名称及学生人数。

<details>
<summary>展开答案与解析</summary>

**考点**：学生人数超过 30 的学院

**答案**：

```sql
SELECT dept, COUNT(*) AS student_count
FROM Student
GROUP BY dept
HAVING COUNT(*) > 30;
```

**解析**：条件作用在**聚集结果**上，只能用 `HAVING`，不能用 WHERE——WHERE 在分组前执行，此时"人数"还不存在（SQL 执行顺序：FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY）。也不能写 `HAVING student_count > 30` 之外的形式而不加聚合——别名在 HAVING 中标准 SQL 不支持，MySQL 允许，考试写 `HAVING COUNT(*) > 30` 最稳。

**知识点总结**：筛行 = WHERE（分组前），筛组 = HAVING（分组后）；HAVING 通常跟聚集函数。

**对应章节**：[第3章 SQL · 聚集与分组](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-agg)

</details>

<a id="sql-18"></a>

### 第 18 题（第3章 SQL）

**题干**：统计每种已销售菜品的累计销售数量，显示菜品编号和累计销售数量。

<details>
<summary>展开答案与解析</summary>

**考点**：每种已售菜品的累计销售数量

**答案**：

```sql
SELECT did, SUM(qty) AS total_qty
FROM Purchase
GROUP BY did;
```

**解析**：只查 Purchase 一张表即可——菜品编号和数量都在里面，"累计"＝按 did 分组求和。注意"已销售"的含义：Purchase 里出现过的 did 才算，GROUP BY 天然只输出出现过的组，所以不需要额外过滤。若还要显示菜名就必须连 Dish（见第 19 题）。

**知识点总结**：SUM 按组累加；"每种/各/累计"→ GROUP BY 分组列 + 聚集函数；未出现的分组不会出现在结果里。

**对应章节**：[第3章 SQL · 聚集与分组](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-agg)

</details>

<a id="sql-19"></a>

### 第 19 题（第3章 SQL）

**题干**：查询每种已销售菜品的名称及累计销售数量，并按照累计销售数量从高到低排序。

<details>
<summary>展开答案与解析</summary>

**考点**：菜品名称 + 累计销量，按销量降序

**答案**：

```sql
SELECT d.dname, SUM(p.qty) AS total_qty
FROM Dish d
JOIN Purchase p ON d.did = p.did
GROUP BY d.did, d.dname
ORDER BY total_qty DESC;
```

**解析**：菜名在 Dish，必须先连 Purchase 再分组。**分组列写 `d.did, d.dname` 而不是只写 `d.dname`**：两个不同编号的菜品可能同名（如"套餐A"），只按名称分组会把它们合并统计。`ORDER BY total_qty DESC` 用的是 SELECT 的别名——ORDER BY 最后执行，引用别名合法；写 `ORDER BY SUM(p.qty) DESC` 也对。

**知识点总结**：分组列应包含**能唯一标识组**的键（哪怕名称重复）；ORDER BY 可引用 SELECT 别名；"从高到低"= DESC。

**对应章节**：[第3章 SQL · 聚集与分组](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-agg) ｜ [第3章 SQL · 查询基本结构与附加运算](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-order)

</details>

<a id="sql-20"></a>

### 第 20 题（第3章 SQL）

**题干**：统计每名学生购买菜品的种类数量，要求包括没有购买记录的学生，显示学生编号、姓名和购买菜品种类数量。

<details>
<summary>展开答案与解析</summary>

**考点**：每名学生购买菜品种类数（含没买过的学生）

**答案**：

```sql
SELECT s.sid, s.sname, COUNT(p.did) AS dish_count
FROM Student s
LEFT JOIN Purchase p ON s.sid = p.sid
GROUP BY s.sid, s.sname;
```

**解析**：本题两个要害：
1. **必须 `LEFT JOIN`**（Student 在左）。内连接会丢掉"没有任何购买记录"的学生，而题目明确要求"包括"。
2. **必须 `COUNT(p.did)` 而不是 `COUNT(*)`**。左连接没匹配时，右表各列补 NULL，`COUNT(*)` 会数这一行（结果是 1，错），`COUNT(p.did)` 忽略 NULL（结果是 0，对）。

若题目改成"购买的菜品**总数量**"，则用 `COALESCE(SUM(p.qty),0)`——SUM 遇全 NULL 组返回 NULL，要补 0。

**知识点总结**：外连接保留无匹配行；左连接后统计从表用 `COUNT(从表列)` 才能得 0；SUM 需配 COALESCE 补 0。

**对应章节**：[第3章 SQL · 连接查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-join) ｜ [第3章 SQL · 空值 NULL](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-null)

</details>
## 四、第三组：实验室设备借用管理系统（21–30）


**本组字段含义**（对照题库原文 p28；Borrow 主码为 (uid, did)，同一用户对同一设备最多一条记录）

| 关系 | 字段 | 含义 |
|---|---|---|
| Users | uid | 用户编号（主码） |
| Users | uname | 用户姓名 |
| Users | dept | 所属学院 |
| Device | did | 设备编号（主码） |
| Device | dname | 设备名称 |
| Device | category | 设备类别 |
| Device | price | 设备单价 |
| Borrow | uid | 用户编号（主码之一，引用 Users） |
| Borrow | did | 设备编号（主码之一，引用 Device） |
| Borrow | days | 借用时长（天） |


> 模式：`Users(uid, uname, dept)`、`Device(did, dname, category, price)`、`Borrow(uid, did, days)`，`Borrow` 主码为 `(uid, did)`，同一用户对同一设备最多一条记录。
> **这一组是"子查询专项"**：题目里标了"使用子查询"就必须出现子查询（写成连接即使结果对也可能不给分）。四类子查询要在心里分清：**IN 子查询、比较子查询、极值子查询、NOT IN 子查询**。

<a id="sql-21"></a>

### 第 21 题（第3章 SQL）

**题干**：查询单价高于所有设备平均单价的设备名称及单价。

<details>
<summary>展开答案与解析</summary>

**考点**：单价高于全部设备平均单价的设备

**答案**：

```sql
SELECT dname, price FROM Device
WHERE price > (SELECT AVG(price) FROM Device);
```

**解析**：子查询返回**单个值**（平均单价），所以用比较符 `>` 而不是 `IN`。内层先算出全表平均，外层再逐个设备比。**不能写成 `WHERE price > AVG(price)`**——聚集函数不能直接出现在 WHERE 里（WHERE 执行时还没分组），这是最常见的语法失分点。题目"高于所有设备平均单价"就是"高于平均"，不是"高于每一台设备"；后者要用 `> ALL(SELECT price FROM Device)`。

**知识点总结**：`> (子查询)` 要求子查询返回单值；聚集函数不能直接进 WHERE；"高于平均"≠"高于所有"（后者是 `> ALL`）。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-22"></a>

### 第 22 题（第3章 SQL）

**题干**：使用子查询，查询借用过编号为 D01 设备的用户姓名。

<details>
<summary>展开答案与解析</summary>

**考点**：（子查询）借过 D01 设备的用户姓名

**答案**：

```sql
SELECT uname FROM Users
WHERE uid IN (SELECT uid FROM Borrow WHERE did = 'D01');
```

**解析**：子查询返回"借过 D01 的所有 uid"（一列多行），外层用 `IN` 做集合成员判断。这类"先查联系表得到主码，再回实体表取名字"是本组最标准的模板。`IN` 等价于 `= ANY`；若写成 `uid = (SELECT uid …)` 则在有多人借过时报"子查询返回多于一行"的错误。

**知识点总结**：子查询返回多行 → `IN`；返回单行 → `=`/比较符；`IN` ⇔ `= ANY`。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-23"></a>

### 第 23 题（第3章 SQL）

**题干**：使用子查询，查询借用过设备的"计算机学院"用户姓名。

<details>
<summary>展开答案与解析</summary>

**考点**：（子查询）借过设备的计算机学院用户

**答案**：

```sql
SELECT uname FROM Users
WHERE dept = '计算机学院'
  AND uid IN (SELECT uid FROM Borrow);
```

**解析**：两个条件用 AND 连接：`dept` 是普通行条件，`uid IN (子查询)` 是集合条件。"借过设备"＝在 Borrow 里出现过，所以子查询**不需要 WHERE**（只取 `uid` 一列即可）。若题目改成"借过**某类**设备"，子查询里再加 `did IN (SELECT did FROM Device WHERE …)`，形成两层嵌套。

**知识点总结**：行条件与集合条件用 AND 组合；子查询只需投影被比较的那一列；"借过（任意设备）"= 在主表中存在记录。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-24"></a>

### 第 24 题（第3章 SQL）

**题干**：查询没有借用过任何设备的用户编号和姓名。

<details>
<summary>展开答案与解析</summary>

**考点**：没借过任何设备的用户

**答案**：

```sql
SELECT uid, uname FROM Users
WHERE uid NOT IN (SELECT uid FROM Borrow);
```

等价写法（相关子查询 / 外连接）：

```sql
SELECT u.uid, u.uname FROM Users u
WHERE NOT EXISTS (SELECT 1 FROM Borrow b WHERE b.uid = u.uid);
```

**解析**："没有…过"是否定存在，标准解法是 `NOT IN`（或 `NOT EXISTS`），最直观。"全集 − 有记录的集合"正是关系代数里的差运算，与作业里 `π(Users) − π(uid)(Borrow)` 一一对应。再给一条可用但易错的写法：`LEFT JOIN … WHERE b.uid IS NULL`——靠"右表补 NULL"判断无匹配，能用，但要求连接列非空，理由不如 NOT IN 直白。

**知识点总结**："没有/从未/未被"= `NOT IN` 或 `NOT EXISTS`；对应关系代数的差运算；NOT EXISTS 对 NULL 更安全。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq) ｜ [第2章 关系数据库 · 关系代数](../../01_讲义/第2章_关系数据库/知识点复习详细版.md#ch2-relalg)

</details>

<a id="sql-25"></a>

### 第 25 题（第3章 SQL）

**题干**：查询从未被任何用户借用过的设备编号和设备名称。

<details>
<summary>展开答案与解析</summary>

**考点**：从未被借用的设备编号与名称

**答案**：

```sql
SELECT did, dname FROM Device
WHERE did NOT IN (SELECT did FROM Borrow);
```

**解析**：与第 24 题同构，只是"全集"换成 Device、"证据表"仍是 Borrow。**注意子查询只投影 `did`**：若误写成 `SELECT * FROM Borrow`，`NOT IN` 会拿 Device.did 与多列元组比较，直接报"操作数应包含 1 列"。这一类题考试几乎必出，记住模板 `SELECT 目标列 FROM 全集表 WHERE 主码 NOT IN (SELECT 外码 FROM 联系表)`。

**知识点总结**：差运算的 SQL 模板；`IN/NOT IN` 左侧一个值，子查询必须只返回一列；`NOT IN` 遇子查询含 NULL 时整体判 false（数据里外码一般非空，但要知道这个坑）。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-26"></a>

### 第 26 题（第3章 SQL）

**题干**：查询单价最高的设备名称及单价。

<details>
<summary>展开答案与解析</summary>

**考点**：单价最高的设备名称与单价

**答案**：

```sql
SELECT dname, price FROM Device
WHERE price = (SELECT MAX(price) FROM Device);
```

**解析**：**不要用 `ORDER BY price DESC LIMIT 1`** 作为唯一答案：它能过本题，但若有多台设备同价并列最高，只会返回一台，与"查询单价最高的设备"（可能多台）语义不符。用 `= (SELECT MAX(...))` 可以全部返回。也不能写成 `WHERE price = MAX(price)`——聚集函数不能进 WHERE。

**知识点总结**："最高/最低"用 `= (SELECT MAX/MIN(...))` 可返回并列全部；`LIMIT 1` 只返回一行，语义不等价。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-27"></a>

### 第 27 题（第3章 SQL）

**题干**：使用子查询，查询借用过"摄影设备"类设备的用户编号。

<details>
<summary>展开答案与解析</summary>

**考点**：（子查询）借过"摄影设备"类设备的用户编号

**答案**：

```sql
SELECT DISTINCT uid FROM Borrow
WHERE did IN (SELECT did FROM Device WHERE category = '摄影设备');
```

**解析**：外层查 Borrow 就能拿到 uid，不必回 Users。内层把"摄影设备"的编号集合算出来，外层用 `IN` 判断。**必须有 DISTINCT**：一个用户可能借过多台摄影设备，不去重会重复输出同一 uid。

**知识点总结**：两层子查询"属性 → 编号集合 → 联系表"；跨表条件用 `IN (SELECT 主码 … WHERE 条件)`；连接后取单列要 DISTINCT。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-28"></a>

### 第 28 题（第3章 SQL）

**题干**：查询既借用过编号为 D01 的设备，又借用过编号为 D02 的设备的用户编号。

<details>
<summary>展开答案与解析</summary>

**考点**：既借过 D01 又借过 D02 的用户编号

**答案**：

```sql
SELECT DISTINCT uid FROM Borrow
WHERE did = 'D01'
  AND uid IN (SELECT uid FROM Borrow WHERE did = 'D02');
```

等价写法（两个 IN 相交）：

```sql
SELECT uid FROM Users
WHERE uid IN (SELECT uid FROM Borrow WHERE did = 'D01')
  AND uid IN (SELECT uid FROM Borrow WHERE did = 'D02');
```

**解析**："既…又…"是**交运算**，SQL 里没有 `AND` 直接连两个行条件可用——`WHERE did='D01' AND did='D02'` 在同一行内永远为假（一条记录只有一个 did），这是本组最大的陷阱。正确思路是"两个集合分别算出来再取交"：`IN` + `IN`（AND 连接两个集合条件），或 `INTERSECT`。

**知识点总结**："既 A 又 B"= 交集（`IN` AND `IN` / `INTERSECT`）；绝不能把两个互斥的同一列取值写在同一个 WHERE 行条件里。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq) ｜ [第3章 SQL · 集合查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-set)

</details>

<a id="sql-29"></a>

### 第 29 题（第3章 SQL）

**题干**：查询借用时长超过全部借用记录平均借用时长的用户编号、设备编号及借用时长。

<details>
<summary>展开答案与解析</summary>

**考点**：借用时长超过全部记录平均时长的记录

**答案**：

```sql
SELECT uid, did, days FROM Borrow
WHERE days > (SELECT AVG(days) FROM Borrow);
```

**解析**：子查询算全表平均，外层逐行比较；输出三列都来自 Borrow，不需要连接。与第 21 题完全同构（只是把 Device 换成 Borrow）。注意这是**非相关子查询**：内层不引用外层列，只算一次，效率高。

**知识点总结**：`> (SELECT AVG(…))` 是"高于平均"的标准式；非相关子查询只求值一次，相关子查询每行求值一次。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

<a id="sql-30"></a>

### 第 30 题（第3章 SQL）

**题干**：查询借用过编号为 D01 的设备，但没有借用过编号为 D02 的设备的用户编号。

<details>
<summary>展开答案与解析</summary>

**考点**：借过 D01 但没借过 D02 的用户编号

**答案**：

```sql
SELECT DISTINCT uid FROM Borrow
WHERE did = 'D01'
  AND uid NOT IN (SELECT uid FROM Borrow WHERE did = 'D02');
```

**解析**："又…但没有…"是**差运算**：先把"借过 D01 的人"当全集，再减去"借过 D02 的人"。两个子句一个正向 IN、一个反向 NOT IN，加入同一个用户在不同行上的判断互相独立，所以这里可以写在一个 WHERE 里（用 `uid NOT IN` 而不是 `did <> 'D02'`——后者会在同一行内判断 did，逻辑错）。若数据库支持集合运算，也可写 `(πuid σdid='D01') EXCEPT (πuid σdid='D02')`。

**知识点总结**："有 A 但没有 B"= 差运算；否定一侧必须作用在**同一主体（uid）**上，不能写成 `did <> 'B'`。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq) ｜ [第3章 SQL · 集合查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-set)

</details>

## 五、第四组：企业员工培训管理系统（31–40）


**本组字段含义**（对照题库原文 p29；Training 主码为 (eid, cid)）

| 关系 | 字段 | 含义 |
|---|---|---|
| Employee | eid | 员工编号（主码） |
| Employee | ename | 员工姓名 |
| Employee | dept | 所属部门 |
| Course | cid | 课程编号（主码） |
| Course | cname | 课程名称 |
| Course | hours | 课程学时 |
| Training | eid | 员工编号（主码之一，引用 Employee） |
| Training | cid | 课程编号（主码之一，引用 Course） |
| Training | score | 培训成绩（0~100 分） |


> 模式：`Employee(eid, ename, dept)`、`Course(cid, cname, hours)`、`Training(eid, cid, score)`，`Training` 主码 `(eid, cid)`，score 为 0–100 整数。
> **这一组杂而全**：建表约束（31）、改表（32）、视图（33）、授权/收权（34–35）、增删改（36–38）、分组（39）、子查询（40）。**31 题是本节唯一的高分定义题，务必背全三类约束**。

<a id="sql-31"></a>

### 第 31 题（第3章 SQL）

**题干**：已建好 Employee 和 Course 表，主码均为 VARCHAR(10) 类型。按下列要求创建 Training 表：（1）eid、cid 均为 VARCHAR(10)；（2）score 为整数，不能为空，取值范围 0–100；（3）设置主码约束及相应外码约束。

<details>
<summary>展开答案与解析</summary>

**考点**：创建 Training 表（主码 + 外码 + 检查约束）

**答案**：

```sql
CREATE TABLE Training (
  eid   VARCHAR(10),
  cid   VARCHAR(10),
  score INT NOT NULL CHECK (score BETWEEN 0 AND 100),
  PRIMARY KEY (eid, cid),
  FOREIGN KEY (eid) REFERENCES Employee(eid),
  FOREIGN KEY (cid) REFERENCES Course(cid)
);
```

**解析**：逐条对齐要求——(1) 两个 VARCHAR(10)；(2) `INT` + `NOT NULL` + `CHECK (score BETWEEN 0 AND 100)`，**三个都要写**，只写 CHECK 不写 NOT NULL 会漏"不能为空"；(3) `PRIMARY KEY (eid, cid)` 是**表级**主码（两列组合），不能写成两个列级 PRIMARY KEY（一表只能一个主码）；两个外码各写一行 `FOREIGN KEY … REFERENCES`。注意外码列的类型必须与被引用主码**完全一致**（这里都是 VARCHAR(10)）。

**知识点总结**：建表五件套——列名 类型 默认值 列级约束、表级主码、外码、CHECK；组合主码只能写表级；外码类型须与主码一致；`CHECK` 只约束单行取值，跨表约束靠外码。

**对应章节**：[第3章 SQL · 数据定义 DDL](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dd) ｜ [第5章 数据库完整性 · 三类完整性](../../01_讲义/第5章_数据库完整性/知识点复习详细版.md#ch5-kinds)

</details>

<a id="sql-32"></a>

### 第 32 题（第3章 SQL）

**题干**：在 Employee 表中增加一个联系电话字段 phone，数据类型为 VARCHAR(20)。

<details>
<summary>展开答案与解析</summary>

**考点**：Employee 表增加 phone 字段

**答案**：

```sql
ALTER TABLE Employee ADD phone VARCHAR(20);
```

**解析**：`ALTER TABLE 表 ADD [COLUMN] 列名 类型` 增加列。新列对已有行一律取 NULL（若有 `NOT NULL` 则必须给 `DEFAULT`，否则报错）。`COLUMN` 关键字可省。与之配套的还有 `ALTER TABLE … MODIFY`（改类型）、`… DROP COLUMN`（删列）、`… ADD CONSTRAINT`（补约束）。

**知识点总结**：`ALTER TABLE` 三常用动作：ADD / MODIFY / DROP；新列默认 NULL；给非空新列必须带 DEFAULT。

**对应章节**：[第3章 SQL · 数据定义 DDL](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dd)

</details>

<a id="sql-33"></a>

### 第 33 题（第3章 SQL）

**题干**：创建名为 TechEmployee 的普通视图，用于查询"技术部"员工的编号和姓名。

<details>
<summary>展开答案与解析</summary>

**考点**：创建 TechEmployee 视图

**答案**：

```sql
CREATE VIEW TechEmployee AS
SELECT eid, ename FROM Employee WHERE dept = '技术部';
```

**解析**：`CREATE VIEW 视图名 AS 子查询`。视图是**虚表**：数据库只保存这条 SELECT 的定义，不存数据；查询视图时把定义展开成对基本表的查询（视图消解）。这里 WHERE 把"技术部"写进定义，所以视图**只能看到技术部员工**——这正是第 42 题"用视图做访问控制"的原理。若列名有歧义或需要重命名，可在视图名后写 `(列1, 列2)`。

**知识点总结**：视图 = 存储的查询定义（虚表）；`CREATE VIEW 名 AS SELECT …`；视图可做行列两级安全边界；可更新视图要求定义中不含聚集、GROUP BY、DISTINCT 等。

**对应章节**：[第3章 SQL · 视图](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-view)

</details>

<a id="sql-34"></a>

### 第 34 题（第4章 数据库安全性）

**题干**：将 Employee 表的 SELECT 查询权限授予已存在的用户 user1。

<details>
<summary>展开答案与解析</summary>

**考点**：把 Employee 的查询权限授予 user1

**答案**：

```sql
GRANT SELECT ON Employee TO user1;
```

**解析**：`GRANT 权限 ON 对象 TO 用户 [WITH GRANT OPTION]`。权限粒度可以是表级（`ON Employee`）或列级（`ON Employee(eid, ename)`）；`WITH GRANT OPTION` 表示被授权者还能继续转授——题目没要求就别加，加了会扩大权限（安全性题会扣分）。MySQL 中还常写 `TO 'user1'@'localhost'`，考试写 `TO user1` 即可。

**知识点总结**：授权四要素——权限、对象、用户、可否转授；`WITH GRANT OPTION` 只在题目明确要求"可转授"时写。

**对应章节**：[第4章 数据库安全性 · 基本权限与 GRANT](../../01_讲义/第4章_数据库安全性/知识点复习详细版.md#ch4-grant)

</details>

<a id="sql-35"></a>

### 第 35 题（第4章 数据库安全性）

**题干**：收回直接授予用户 user1 的 Employee 表查询权限。

<details>
<summary>展开答案与解析</summary>

**考点**：收回 user1 的 Employee 查询权限

**答案**：

```sql
REVOKE SELECT ON Employee FROM user1;
```

**解析**：`REVOKE 权限 ON 对象 FROM 用户`，语法与 GRANT 对称（TO → FROM）。题目特意写"**直接授予**"，是因为 SQL 标准中 `REVOKE` 默认只回收直接授权；若权限来自角色或他人转授，需 `REVOKE … CASCADE` 级联回收（连同依赖它的转授一起收回）。这一句常与第 34 题成对出，考"授予—回收"闭环。

**知识点总结**：GRANT ↔ REVOKE（TO ↔ FROM）；默认只收直接授权，`CASCADE` 连转授一起收，`RESTRICT` 有依赖则拒绝。

**对应章节**：[第4章 数据库安全性 · 基本权限与 GRANT](../../01_讲义/第4章_数据库安全性/知识点复习详细版.md#ch4-grant)

</details>

<a id="sql-36"></a>

### 第 36 题（第3章 SQL）

**题干**：假设员工 E01 和课程 C01 均已存在，插入该员工参加该课程的记录，成绩为 85 分。

<details>
<summary>展开答案与解析</summary>

**考点**：插入 E01 参加 C01 的培训记录（85 分）

**答案**：

```sql
INSERT INTO Training (eid, cid, score) VALUES ('E01', 'C01', 85);
```

**解析**：三个值对应三列，字符加引号、分数不加。题目强调"E01 和 C01 均已存在"是在**给外码约束开绿灯**：若被引用行不存在，插入会被参照完整性拒绝（违约）。若表还有未列出的非空列，必须一并给值。

**知识点总结**：INSERT 列值一一对应；外码要求被引用行先存在（参照完整性）；插入顺序可打乱但列清单必须同步调整。

**对应章节**：[第3章 SQL · 数据更新](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dml) ｜ [第5章 数据库完整性 · 参照完整性](../../01_讲义/第5章_数据库完整性/知识点复习详细版.md#ch5-ref)

</details>

<a id="sql-37"></a>

### 第 37 题（第3章 SQL）

**题干**：假设相应的培训记录已存在，将员工 E01 在课程 C01 中的培训成绩修改为 90 分。

<details>
<summary>展开答案与解析</summary>

**考点**：把 E01 在 C01 的成绩改为 90

**答案**：

```sql
UPDATE Training SET score = 90 WHERE eid = 'E01' AND cid = 'C01';
```

**解析**：Training 的主码是**组合码 (eid, cid)**，所以 WHERE 必须两个条件同时给 —— 只写 `WHERE eid='E01'` 会把该员工所有课程的成绩都改成 90。这是"组合主码定位一行"的典型考法，也是"UPDATE 漏条件"的变体。

**知识点总结**：组合主码定位元组要写全所有主码列；改一个属性用 SET，定位用完整主码。

**对应章节**：[第3章 SQL · 数据更新](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dml)

</details>

<a id="sql-38"></a>

### 第 38 题（第3章 SQL）

**题干**：删除培训成绩低于 60 分的所有培训记录。

<details>
<summary>展开答案与解析</summary>

**考点**：删除成绩低于 60 分的培训记录

**答案**：

```sql
DELETE FROM Training WHERE score < 60;
```

**解析**："低于 60"严格小于；"不及格"若定义为 <60 就这一句。注意 NULL 陷阱：若 score 允许 NULL，`score < 60` 对 NULL 行结果为 UNKNOWN，不会被删除——本题 score 为 NOT NULL，所以无此问题（这也是第 31 题坚持写 NOT NULL 的实际意义）。

**知识点总结**：DELETE 删行带 WHERE；比较运算遇 NULL 得 UNKNOWN（不选中），三值逻辑要留意。

**对应章节**：[第3章 SQL · 数据更新](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dml) ｜ [第3章 SQL · 空值 NULL](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-null)

</details>

<a id="sql-39"></a>

### 第 39 题（第3章 SQL）

**题干**：查询每门已有培训记录的课程的平均成绩，显示课程编号及平均成绩。

<details>
<summary>展开答案与解析</summary>

**考点**：每门已有记录的课程平均成绩

**答案**：

```sql
SELECT cid, AVG(score) AS avg_score
FROM Training
GROUP BY cid;
```

**解析**：单表分组足够（课程编号和成绩都在 Training）。"已有培训记录的课程"＝在 Training 中出现的 cid，GROUP BY 只输出出现过的组，天然满足。"每门"= 按 cid 分组；若要连课程名称则需 `JOIN Course`。AVG 结果通常带多位小数，可加 `ROUND(AVG(score),2)` 美化。

**知识点总结**：分组统计单表即可完成；GROUP BY 自动排除从未出现的分组键；别名用 AS，保留小数可 ROUND。

**对应章节**：[第3章 SQL · 聚集与分组](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-agg)

</details>

<a id="sql-40"></a>

### 第 40 题（第3章 SQL）

**题干**：查询 C01 课程中成绩高于该课程平均分的员工编号和成绩。

<details>
<summary>展开答案与解析</summary>

**考点**：C01 课程中成绩高于该课程平均分的员工

**答案**（带条件子查询）：

```sql
SELECT eid, score FROM Training
WHERE cid = 'C01'
  AND score > (SELECT AVG(score) FROM Training WHERE cid = 'C01');
```

等价写法（相关子查询）：

```sql
SELECT t.eid, t.score FROM Training t
WHERE t.cid = 'C01'
  AND t.score > (SELECT AVG(x.score) FROM Training x WHERE x.cid = t.cid);
```

**解析**：两个要点：① 子查询里**必须也带 `WHERE cid='C01'`** ——平均值是"该课程"的，不是全表平均（漏了就变成"高于全体平均"，是本题最典型错误）；② 外层也要 `cid='C01'` 限定输出范围。第二种相关子查询写法把 `cid` 换成外层列 `t.cid`，可一次求出"每门课中高于本课平均的人"，通用性更强。

**知识点总结**：比较对象带范围的子查询要把范围写进子查询；相关子查询用外层列做条件（每行重算）；"高于本组平均"= 分组 + 子查询。

**对应章节**：[第3章 SQL · 嵌套查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-subq)

</details>

## 六、第五组：权限、索引、模式匹配、触发器、存储过程与函数（41–48）


**各题字段含义**（对照题库原文 p30–31；每题独立，各题自带关系模式）

| 题号 | 关系模式（字段＝含义） |
|---|---|
| 41 | Employee(eid 员工编号, ename 员工姓名, dept 所属部门, salary 工资) |
| 42 | Employee(eid 员工编号, ename 员工姓名, dept 所属部门, salary 工资) |
| 43 | Product(pid 商品编号, pname 商品名称, category 商品类别, price 单价, stock 库存数量) |
| 44 | Student(sno 学号（字符型）, sname 学生姓名, age 年龄, dept 所属学院) |
| 45 | Employee(eid 员工编号（仅大写字母与数字）, ename 员工姓名, dept 所属部门, salary 工资) |
| 46 | Product(pid 商品编号（主码）, pname 商品名称, stock 库存数量)、Sales(sid 销售编号, pid 商品编号, qty 销售数量) |
| 47 | Employee(eid 员工编号, ename 员工姓名, dept_id 部门编号, salary 工资) |
| 48 | Book(bid 图书编号, bname 图书名称, category 图书类别, price 非空图书单价 DECIMAL(10,2)) |


> 8 题各用各的模式，**互不相关**。这一组考"SQL 的工程面"：角色管理（41）、视图做安全边界（42）、索引（43）、LIKE 定位匹配（44–45）、触发器（46）、存储过程（47）、存储函数（48）。第 46–48 题可省略客户端 `DELIMITER` 命令。

<a id="sql-41"></a>

### 第 41 题（第4章 数据库安全性）

**题干**：`Employee(eid, ename, dept, salary)`。（1）创建名为 staff_reader 的角色；（2）将 Employee 表的 SELECT 权限授予该角色；（3）将该角色授予已存在的用户 user1。

<details>
<summary>展开答案与解析</summary>

**考点**：创建角色 staff_reader 并授予权限

**答案**：

```sql
CREATE ROLE staff_reader;
GRANT SELECT ON Employee TO staff_reader;
GRANT staff_reader TO user1;
```

**解析**：角色是"权限的集合"，解决"人多权限杂"的问题——先把权限打包成角色，再把角色发给用户，新增/撤销一类人只需改角色。三步顺序不能乱：先建角色 → 再给角色授权限 → 最后把角色授予用户。注意第 3 步 `GRANT 角色 TO 用户` 与第 2 步 `GRANT 权限 ON 对象 TO 角色` 语法形状相同但**对象不同**（一个是角色名，一个是权限+表），这是本组最易混的地方。MySQL 中角色授予后还需 `SET ROLE` 或 `SET DEFAULT ROLE` 激活才生效（笔试一般不要求）。

**知识点总结**：角色三步曲 CREATE ROLE → GRANT 权限 TO 角色 → GRANT 角色 TO 用户；角色是权限的集合，实现"按职责授权"。

**对应章节**：[第4章 数据库安全性 · 角色 Role](../../01_讲义/第4章_数据库安全性/知识点复习详细版.md#ch4-role)

</details>

<a id="sql-42"></a>

### 第 42 题（第4章 数据库安全性）

**题干**：`Employee(eid, ename, dept, salary)`。要求 user2 只能查询"销售部"员工的编号和姓名，不能通过该视图查询工资及其他部门员工。假设 user2 已存在且没有 Employee 基本表的直接或间接查询权限。（1）创建 SalesEmployee 视图；（2）把该视图的 SELECT 权限授予 user2。

<details>
<summary>展开答案与解析</summary>

**考点**：用视图实现行 + 列两级访问控制

**答案**：

```sql
CREATE VIEW SalesEmployee AS
SELECT eid, ename FROM Employee WHERE dept = '销售部';

GRANT SELECT ON SalesEmployee TO user2;
```

**解析**：这是一道"用视图做安全边界"的经典题，两个维度同时限制：
- **列级**：视图只投影 `eid, ename`，salary 根本不在视图里 → 查不到工资；
- **行级**：视图定义带 `WHERE dept='销售部'` → 查不到其他部门。

前提"user2 没有基本表权限"是关键：若 user2 能直接查 Employee，视图限制就被绕过（视图不是加密，只是换个入口）。所以授权必须**只授视图、不授基本表**。反过来，若还能授基本表权限，则整道题的安全设计失效。

**知识点总结**：视图 = 行列两级访问控制的手段；安全前提是用户无基本表权限；"不能查某列"用投影，"不能查某些行"用 WHERE。

**对应章节**：[第4章 数据库安全性 · 视图 + 授权](../../01_讲义/第4章_数据库安全性/知识点复习详细版.md#ch4-view) ｜ [第3章 SQL · 视图](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-view)

</details>

<a id="sql-43"></a>

### 第 43 题（第3章 SQL）

**题干**：`Product(pid, pname, category, price, stock)`，为提高按商品名称查询的效率，在 pname 属性上创建名为 idx_pname 的普通索引。

<details>
<summary>展开答案与解析</summary>

**考点**：在 pname 上建普通索引 idx_pname

**答案**：

```sql
CREATE INDEX idx_pname ON Product(pname);
```

**解析**：`CREATE INDEX 索引名 ON 表名(列名 [ASC|DESC])`，默认普通（非唯一）索引。索引本质是**B+ 树**（或散列）辅助结构，代价是占空间、拖慢增删改（每次修改要维护索引），收益是 `WHERE pname = …` / `LIKE '前缀%'` 能走索引。三种常考索引：普通 `INDEX`、唯一 `UNIQUE INDEX`、聚簇（InnoDB 主码即聚簇索引）。注意 `LIKE '%x%'` **用不上**普通索引（左模糊），这点常与第 4 题联动出判断。

**知识点总结**：`CREATE INDEX 名 ON 表(列)`；索引加速查询但拖慢更新；前模糊 `%x` 无法用索引；主码/UNIQUE 自动建索引。

**对应章节**：[第3章 SQL · 数据定义 DDL](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-dd)

</details>

<a id="sql-44"></a>

### 第 44 题（第3章 SQL）

**题干**：`Student(sno, sname, age, dept)`，sno 为字符类型。查询学号倒数第三位为数字 2 的学生学号和姓名。

<details>
<summary>展开答案与解析</summary>

**考点**：学号倒数第三位为 2 的学生

**答案**：

```sql
SELECT sno, sname FROM Student WHERE sno LIKE '%2__';
```

**解析**：这是"定长定位匹配"的核心考法，拆开看模式 `%2__`：
- `%` —— 任意长度前缀（0 到多个字符）；
- `2` —— 该位置必须是数字 2；
- `__` —— **恰好两个**任意单字符（不是"任意长度"）。

所以 2 后面只允许再有 2 个字符 → 2 位于倒数第三位。若误写成 `'%2%'`（2 前后都任意）就变成"包含 2"，范围被放大；写成 `'%2_'` 则 2 在倒数第二位。更严谨的写法可用 `SUBSTRING(sno, CHAR_LENGTH(sno)-2, 1) = '2'`，但考试要的就是 LIKE 版本。

**知识点总结**：`_` 一个字符、`%` 任意长度；"倒数第 n 位是 x" = `%x` 后跟 (n−1) 个下划线。

**对应章节**：[第3章 SQL · 字符串与条件查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-str)

</details>

<a id="sql-45"></a>

### 第 45 题（第3章 SQL）

**题干**：`Employee(eid, ename, dept, salary)`，eid 仅由大写字母和数字组成（字符类型）。查询 eid 以字符 E 开头且总长度恰好为 6 个字符的员工的全部信息。

<details>
<summary>展开答案与解析</summary>

**考点**：员工编号以 E 开头且恰为 6 个字符

**答案**：

```sql
SELECT * FROM Employee WHERE eid LIKE 'E_____';
```

**解析**：E 之后要恰好 5 个字符，总长 6。**下划线必须数准 5 个**——写 4 个就是"总长 5"、写 6 个就是"总长 7"，一个符号之差全错。这里**不能用 `%`**：`'E%'` 会把长度 1、2、10 的编号全收进来，与"恰好 6 个字符"矛盾。另一种等价写法 `WHERE eid LIKE 'E%' AND CHAR_LENGTH(eid) = 6`，可作为验算。

**知识点总结**：定长匹配只能数下划线；`%` 是变长，无法约束长度；可用 `CHAR_LENGTH` 做长度校验。

**对应章节**：[第3章 SQL · 字符串与条件查询](../../01_讲义/第3章_关系数据库标准语言SQL/知识点复习详细版.md#ch3-str)

</details>

<a id="sql-46"></a>

### 第 46 题（第5章 数据库完整性）

**题干**：`Product(pid, pname, stock)`、`Sales(sid, pid, qty)`。pid 为 Product 主码，库存充足，qty 为正，销售记录中的 pid 必能在 Product 中找到。创建名为 trg_sales 的触发器，当 Sales 表插入一条新销售记录后，自动将对应商品的库存减少相应的销售数量。

<details>
<summary>展开答案与解析</summary>

**考点**：创建触发器 trg_sales（销售后自动减库存）

**答案**：

```sql
CREATE TRIGGER trg_sales AFTER INSERT ON Sales
FOR EACH ROW
BEGIN
  UPDATE Product SET stock = stock - NEW.qty WHERE pid = NEW.pid;
END;
```

**解析**：逐段对照：
- `AFTER INSERT ON Sales` —— 触发**时机**（后触发）与**事件**（插入）；
- `FOR EACH ROW` —— **行级**触发器，每插一行执行一次（语句级 `FOR EACH STATEMENT` 只执行一次，拿不到具体行值）；
- `NEW.qty` / `NEW.pid` —— **NEW** 指新插入的整行，`OLD` 指被删除/更新前的行（INSERT 只有 NEW，DELETE 只有 OLD，UPDATE 两者都有）；
- 触发器体内是常规 `UPDATE`，用 `NEW.pid` 定位商品、`NEW.qty` 作为扣减量。

为什么用 `AFTER` 而不是 `BEFORE`：要保证销售记录已经成功落库（且通过外码检查）再扣库存；`BEFORE` 里改 Product 也可行，但题目语义"插入后自动减少"对应 AFTER。为什么能直接 `stock = stock - NEW.qty`：题目保证库存充足，不需要加 `CHECK (stock >= 0)` 兜底；工程上应加判断（`IF stock < NEW.qty THEN SIGNAL …`）。**注意触发器中不能对本表（Sales）做增删改**，否则可能无限递归。

**知识点总结**：`CREATE TRIGGER 名 时机(AFTER/BEFORE) 事件(INSERT/UPDATE/DELETE) ON 表 FOR EACH ROW BEGIN … END`；NEW/OLD 的适用范围；触发器 = 事件-条件-动作（ECA）规则；行级 vs 语句级。

**对应章节**：[第5章 数据库完整性 · 触发器](../../01_讲义/第5章_数据库完整性/知识点复习详细版.md#ch5-trigger) ｜ [第8章 数据库编程 · 触发器](../../01_讲义/第8章_数据库编程/知识点复习详细版.md#ch8-trigger)

</details>

<a id="sql-47"></a>

### 第 47 题（第8章 数据库编程）

**题干**：`Employee(eid, ename, dept_id, salary)`。创建名为 GetEmployees 的存储过程，接收一个 VARCHAR(10) 类型的部门编号作为输入参数，查询该部门所有员工的编号、姓名和工资。

<details>
<summary>展开答案与解析</summary>

**考点**：创建存储过程 GetEmployees

**答案**：

```sql
CREATE PROCEDURE GetEmployees(IN p_dept_id VARCHAR(10))
BEGIN
  SELECT eid, ename, salary FROM Employee WHERE dept_id = p_dept_id;
END;
```

调用示例：

```sql
CALL GetEmployees('D01');
```

**解析**：存储过程三要素——**参数模式**（`IN` 传入 / `OUT` 传出 / `INOUT` 双向）、参数类型、过程体。本题只要求"接收输入参数并查询"，所以用 `IN`；`BEGIN … END` 包住过程体；`CALL 过程名(实参)` 调用。**与函数的区别**：过程用 CALL、可不返回值、可返回结果集、可有 OUT 参数；函数必须 RETURN 一个值、能嵌在 SELECT 里用（见第 48 题）。笔试可省 `DELIMITER`，实际命令行执行时要先 `DELIMITER $$` 改分隔符，否则 `BEGIN … END` 内的分号会提前截断语句。

**知识点总结**：`CREATE PROCEDURE 名(IN 参数 类型) BEGIN … END`；IN/OUT/INOUT 三模式；CALL 调用；过程 vs 函数（返回值 / 调用方式 / 能否嵌入 SQL）。

**对应章节**：[第8章 数据库编程 · 存储过程](../../01_讲义/第8章_数据库编程/知识点复习详细版.md#ch8-sp)

</details>

<a id="sql-48"></a>

### 第 48 题（第8章 数据库编程）

**题干**：`Book(bid, bname, category, price)`，price 为非空 DECIMAL(10,2)。创建名为 GetMaxPrice 的数据库函数，接收 VARCHAR(30) 类型的图书类别作为输入参数，返回该类别图书的最高单价，返回类型 DECIMAL(10,2)；若该类别没有记录则返回 NULL。

<details>
<summary>展开答案与解析</summary>

**考点**：创建函数 GetMaxPrice

**答案**：

```sql
CREATE FUNCTION GetMaxPrice(p_category VARCHAR(30))
RETURNS DECIMAL(10,2)
READS SQL DATA
BEGIN
  DECLARE max_price DECIMAL(10,2);
  SELECT MAX(price) INTO max_price FROM Book WHERE category = p_category;
  RETURN max_price;
END;
```

调用示例：

```sql
SELECT GetMaxPrice('计算机');
```

**解析**：函数与过程的四处分界：① 用 `RETURNS 类型` 声明返回类型（过程没有）；② 必须 `RETURN 值`；③ 只能有 IN 参数；④ 能直接写在 SELECT 里当表达式。本体三段：`DECLARE` 声明局部变量 → `SELECT … INTO 变量` 把单值取进变量 → `RETURN`。**"没有记录返回 NULL"是自动满足的**：`MAX()` 在空集上返回 NULL，所以不需要写 IF 判断；这也是答案不写条件分支的原因（若题目要求返回 0 才需要 `IF max_price IS NULL THEN RETURN 0`）。`READS SQL DATA` 声明"只读数据、不修改"，MySQL 在开启 binlog 时创建函数要求给出这类特性声明，笔试写上更规范。

**知识点总结**：`CREATE FUNCTION 名(参数) RETURNS 类型 [特性] BEGIN DECLARE/SELECT INTO/RETURN END`；MAX/MIN 空集返回 NULL；函数可嵌入 SELECT，过程用 CALL。

**对应章节**：[第8章 数据库编程 · 存储函数](../../01_讲义/第8章_数据库编程/知识点复习详细版.md#ch8-func)

</details>

## 七、这 48 题的通用套路（背这一页就够）

| 问法 | 判定 | 模板 |
|---|---|---|
| "全部/所有信息" | 无条件全表 | `SELECT * FROM T;` |
| "不同的/去重" | 包→集合 | `SELECT DISTINCT 列 FROM T;` |
| "在 a 至 b 之间（含）" | 闭区间 | `WHERE 列 BETWEEN a AND b` |
| "包含/以…开头/倒数第 n 位" | 模式匹配 | `LIKE '%x%'` / `'x%'` / `'%x' + (n−1) 个 _` |
| "从高到低 / 最新在前" | 降序 | `ORDER BY 列 DESC` |
| "总数/平均/最大/累计" | 聚集 | `COUNT(*) / AVG / MAX / SUM` |
| "每个/各/每种" | 分组 | `GROUP BY 列` + 聚集 |
| "人数超过 N 的…" | 筛组 | `GROUP BY … HAVING COUNT(*) > N` |
| "包括没有记录的" | 外连接 | `A LEFT JOIN B` + `COUNT(B.列)` |
| "没有/从未/未被" | 差运算 | `WHERE 主码 NOT IN (SELECT 外码 FROM 联系表)` |
| "高于平均/最高" | 子查询比单值 | `> (SELECT AVG(...))` / `= (SELECT MAX(...))` |
| "既 A 又 B" | 交运算 | `IN (…A) AND IN (…B)` |
| "有 A 但没有 B" | 差运算 | `= 'A' AND 主码 NOT IN (…B)` |
| 改数据 | UPDATE | `UPDATE T SET 列=值 WHERE 完整主码` |
| 删数据 | DELETE | `DELETE FROM T WHERE 条件` |
| 建表 | DDL | 列定义 + `PRIMARY KEY` + `FOREIGN KEY` + `CHECK` |
| 权限 | DCL | `GRANT 权限 ON 对象 TO 用户` / `REVOKE … FROM` |
| 自动联动 | 触发器 | `AFTER INSERT ON T FOR EACH ROW BEGIN … END` |

### 六个必错点（每题写完自查一遍）

1. **`DISTINCT` 漏写**：只要结果可能重复（连接后取单列），就必须 `DISTINCT`。
2. **`HAVING` 与 `WHERE` 混用**：条件里出现聚集函数（`COUNT(*)>30`）→ 必须 HAVING；普通列条件 → WHERE。
3. **`ORDER BY` 方向反**："从高到低/降序"= `DESC`；不写默认升序。
4. **`LIKE` 通配符数错**：`_` 是"恰好一个字符"，定长题要一个个数；`%` 不能约束长度。
5. **外连接后用了 `COUNT(*)`**：应写 `COUNT(从表列)`，否则"没有记录"的组会算成 1。
6. **`UPDATE`/`DELETE` 条件不全**：组合主码（如 Training 的 `(eid, cid)`）必须两列都写，否则改/删一大片。
