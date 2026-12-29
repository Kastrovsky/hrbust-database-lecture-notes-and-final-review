# 第 3 章 关系数据库标准语言 SQL · 试卷题目精析

> **【大二资料整理-备考】** 本文依托 `原始资料（未随仓库分发）` 内四份哈理工期末试卷整理，题目、表结构、数据、参考答案全部取自原卷。
>
> **本章题源分布**：4-1 卷 8 题 · 4-2 卷 8 题 · 4-3 卷 6 题 · 4-4 卷 7 题 · 共 29 题
>
> **本章是全书分值最高的章节**：四份卷子中 SQL 题合计约 30–40 分，且必考"建表 + 查询 + 更新 + 视图"四件套。

---

## 一、本章题目速览

### 1.1 单选题（4-3 卷）

| 序号 | 原题号 | 题目要点 | 答案 |
|---|---|---|---|
| 3-1 | 一、10 | 实现数据检索的语句 | A SELECT |
| 3-2 | 一、11 | SQL 语言的三大功能 | B 定义/操纵/控制 |
| 3-3 | 一、14 | 修改表结构的语句 | A ALTER |
| 3-4 | 一、15 | SQL 是哪种数据库的语言 | C 关系数据库 |

### 1.2 4-1 卷第三大题（8 小题，各 5 分，共 40 分）

统一题面数据（原卷给出）：

```sql
STUDENT ( SNO, SNAME, SEX, BDATE, HEIGHT )   学号，姓名，性别，出生年月，身高
COURSE  ( CNO, DEPT, LHOUR, CREDIT, SEMESTER )  课程号，开课院系，学时，学分，开课学期
SC      ( SNO, CNO, GREADE )                 学号，课程号，成绩
```

**STUDENT 表**

| SNO | SNAME | SEX | BDATE | HEIGHT |
|---|---|---|---|---|
| 9309203 | 张美林 | 女 | 1995-6-3 | 1.62 |
| 9208123 | 王义平 | 男 | 1994-8-20 | 1.71 |
| 9104421 | 周远行 | 男 | 1993-7-16 | 1.83 |
| 9309119 | 李维 | 女 | 1996-8-10 | 1.68 |
| 9209120 | 王力 | 男 | 1993-10-20 | 1.75 |

**COURSE 表**

| CNO | DEPT | LHOUR | CREDIT | SEMESTER |
|---|---|---|---|---|
| CS-110 | 计算机 | 60 | 3 | 秋 |
| CS-201 | 计算机 | 80 | 4 | 春 |
| CS-221 | 计算机 | 40 | 2 | 秋 |
| EE-122 | 电机 | 106 | 5 | 秋 |
| EE-201 | 电机 | 45 | 2 | 春 |

**SC 表**

| SNO | CNO | GRADE |
|---|---|---|
| 9309203 | CS-110 | 82.5 |
| 9309203 | CS-201 | 80 |
| 9309203 | EE-201 | 75 |
| 9208123 | EE-122 | 91 |
| 9208123 | EE-201 | 83 |
| 9104421 | EE-201 | 100 |
| 9104421 | CS-110 | 91 |
| 9309119 | CS-110 | 72 |
| 9309119 | CS-201 | 65 |
| 9209120 | CS-221 | （空） |

### 1.3 4-2 卷第五大题（8 小题，各 3 分）

题面关系：`Student(Sno, Sname, Sage, Ssex, Sdept)`、`Course(Cno, Cname, Ccredit, Cpno)`、`SC(Sno, Cno, Grade)`

### 1.4 4-4 卷第四大题（6 小题，各 5 分）+ 填空 5

题面关系：`S(sno, sname, city)`、`P(pno, pname, color, weight)`、`SP(sno, pno, qty)`

---

## 二、单选题精析

<a id="ex-3-1"></a>

### 【题 3-1 ~ 3-4】4-3 卷一、10 / 11 / 14 / 15

| 题号 | 题目 | 答案 | 关键理由 |
|---|---|---|---|
| 3-1 | SQL 中实现**数据检索**的语句 | **A. SELECT** | INSERT/UPDATE/DELETE 是更新类，只有 SELECT 是检索（查询） |
| 3-2 | SQL 语言具有（　）的功能 | **B. 数据定义、数据操纵、数据控制** | 教材三分类。A/C/D 都塞进了"关系规范化"，规范化是**设计理论**不是 SQL 功能 |
| 3-3 | 下列 SQL 语句中，**修改表结构**的是 | **A. ALTER** | CREATE 是新建，UPDATE 改的是**数据行**不是表结构，INSERT 是插入 |
| 3-4 | SQL 语言是（　）语言 | **C. 关系数据库** | SQL 是关系数据库的标准语言，层次/网状数据库不用 SQL |

**易错点汇总**

- 3-2 的干扰项都含"关系规范化"，凡是把"规范化"当成 SQL 功能的选项一律排除。
- 3-3 的 UPDATE 与 ALTER 是历年最容易混的一对：**ALTER 改结构（加列、改类型），UPDATE 改数据（改值）**。

**知识点拓展——SQL 的四类子语言**

| 类别 | 全称 | 语句 | 作用对象 |
|---|---|---|---|
| DDL | 数据定义语言 | CREATE / ALTER / DROP / TRUNCATE | 表、视图、索引、模式 |
| DML | 数据操纵语言 | SELECT / INSERT / UPDATE / DELETE | 数据行 |
| DCL | 数据控制语言 | GRANT / REVOKE | 权限 |
| TCL | 事务控制语言 | COMMIT / ROLLBACK / SAVEPOINT | 事务 |

> **SQL 的五大特点**（4-3 卷简答题也考了）：综合统一、高度非过程化、面向集合的操作方式、以同一种语法结构提供两种使用方式（自含式 + 嵌入式）、语言简洁易学易用。

---

## 三、4-1 卷第三大题（8 小题）精析

<a id="ex-3-5"></a>

<a id="nb-01"></a>

### 【题 3-5】三(1) 查询计算机系秋季学期课程的课程号与学分

**题目**

查询计算机系秋季学期所开课程的课程号和学分数，并写出查询结果。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
SELECT CNO, CREDIT
FROM   COURSE
WHERE  DEPT = '计算机' AND SEMESTER = '秋';
```

**查询结果（原卷给出）**

| CNO | CREDIT |
|---|---|
| CS-110 | 3 |
| CS-221 | 2 |

**解析**

- **思路**：单表两条件（院系 + 学期），直接 WHERE 用 AND 串联，最后投影两列。
- **步骤**：FROM COURSE → WHERE DEPT='计算机' AND SEMESTER='秋' → SELECT CNO, CREDIT。
- **易错点**：
  - 只写一个条件（漏 `SEMESTER='秋'`），会把 CS-201（春）也查出来。
  - 字符串常量必须用**单引号**；`李'` 与 `"` 混用在标准 SQL 里会报错。
  - 题目要求"写出查询结果"，**必须把结果表画出来**，只写 SQL 要扣一半分。

</details>

**知识点拓展——书写顺序 vs 执行顺序**

```sql
-- 书写顺序
SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ...
-- 实际执行顺序
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```

正因为 `SELECT` 在 `WHERE` 之后执行，`WHERE` 中**不能**使用 SELECT 里定义的列别名，而 `ORDER BY` 可以。这是历年判断题的高频考点。

---

<a id="ex-3-6"></a>

<a id="nb-02"></a>

### 【题 3-6】三(2) 至少选修一门电机系课程的女生姓名

**题目**

查询至少选修一门电机系课程的学生的姓名，并写出查询结果。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
SELECT SNAME
FROM   STUDENT
WHERE  SEX = '女'
  AND  SNO IN ( SELECT SNO
                FROM   SC
                WHERE  CNO IN ( SELECT CNO FROM COURSE WHERE DEPT = '电机' ) );
```

也可写成连接形式（等价，效率通常更好）：

```sql
SELECT DISTINCT S.SNAME
FROM   STUDENT S, SC, COURSE C
WHERE  S.SNO = SC.SNO AND C.CNO = SC.CNO
  AND  S.SEX = '女' AND C.DEPT = '电机';
```

**查询结果（原卷给出）**

| SNAME |
|---|
| 张美林 |

**解析**

- **思路**："至少选修一门"是典型的**存在量词**，用 `IN` / `EXISTS` 一层嵌套即可，不需要计数。
- **步骤**：
  1. 内层：`SELECT CNO FROM COURSE WHERE DEPT='电机'` → `{EE-122, EE-201}`。
  2. 中层：`SELECT SNO FROM SC WHERE CNO IN (...)` → 选修过任一电机课的学生 `{9309203, 9208123, 9104421}`。
  3. 外层：在 STUDENT 中筛 `SEX='女'` 且 SNO 在上面的集合里 → 只有 `9309203 张美林`（李维 9309119 只选了 CS 课，被排除）。
- **易错点（重要）**：
  - 用 `DISTINCT`：一个学生可能选修多门电机课，不 DISTINCT 会出现重复姓名（本例恰好没重复，但考场上要写）。
  - **"至少一门"绝不能用 `HAVING COUNT(*) >= 1` 之外的错位写法**，更不要用 `COUNT(*) = 1`。
  - 内层别把 `DEPT='电机'` 直接写在 SC 上——SC 里没有 DEPT 列，必须回到 COURSE。
  - 原卷参考答案写作 `where SEX='女' and SNO exists( select SNO from SC , COURSE C ...)`，其中 `SNO exists` 是**语法错误**（`EXISTS` 前不能带列名），应为 `EXISTS (SELECT * FROM SC, COURSE C WHERE ...)`。

</details>

**知识点拓展——IN / EXISTS / 连接 三种写法的取舍**

| 写法 | 适用场景 | 注意 |
|---|---|---|
| `IN (子查询)` | 子查询返回**单列少量**值 | 子查询含 NULL 时结果异常 |
| `EXISTS (子查询)` | 只需判断"存在"，不关心具体值 | 相关子查询，一般效率高，抗 NULL |
| 连接 | 需要同时输出多表属性 | 需配 `DISTINCT` 去重 |

> **经验**：题干出现"至少一个""存在"，优先 `EXISTS`；出现"没有""不含"，优先 `NOT EXISTS`；出现"全部""所有"，用双重 `NOT EXISTS` 或 `COUNT` 比较。

---

<a id="ex-3-7"></a>

<a id="nb-03"></a>

### 【题 3-7】三(3) 计算机系秋季课程的男生选课明细

**题目**

查询选修计算机系秋季学期所开课程的男生的姓名、课程号、学分和成绩，并写出查询结果。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
SELECT S.SNAME, SC.CNO, C.CREDIT, SC.GRADE
FROM   STUDENT S, SC, COURSE C
WHERE  S.SNO = SC.SNO AND C.CNO = SC.CNO
  AND  C.DEPT = '计算机' AND C.SEMESTER = '秋'
  AND  S.SEX = '男';
```

**查询结果**

| SNAME | CNO | CREDIT | GRADE |
|---|---|---|---|
| 周远行 | CS-110 | 3 | 91 |
| 王力 | CS-221 | 2 | （空） |

**解析**

- **思路**：四列跨三表 → 必须三表连接；条件分两类（表间等值连接条件 + 行筛选条件），全部写进 WHERE，用 AND 串起来。
- **步骤**：计算机系秋季课程 = `{CS-110, CS-221}`；男生 = `{王义平, 周远行, 王力}`；交集看 SC：周远行→CS-110(91)，王力→CS-221(NULL)，王义平只选了电机课 → 排除。
- **易错点**：
  - 漏写 `S.SEX='男'`：原卷有同学把张美林（女）也列入结果，这是典型错误。
  - 三表连接必须写**两个**等值条件，漏一个就变成笛卡尔积。
  - 结果里的空成绩要写"（空）"或 NULL，不能跳过该行——**该行依然满足条件**。

</details>

**知识点拓展——多表连接的三条铁律**

1. **n 张表需要 n−1 个连接条件**（否则产生笛卡尔积）。
2. 连接条件与筛选条件可以混写在一个 WHERE 里（隐式连接），也可用 `JOIN ... ON`（显式连接）。
3. 出现**同名列**时必须加表名前缀（本例 `SC.CNO` 与 `C.CNO`），否则报"列名歧义"。

---

<a id="ex-3-8"></a>

<a id="nb-04"></a>

### 【题 3-8】三(4) 秋季学期两门以上课程成绩高于 90 分的学生的姓名

**题目**

查询秋季学期有两门以上课程成绩高于 90 分的学生的姓名。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
SELECT S.SNAME
FROM   STUDENT S, SC, COURSE C
WHERE  S.SNO = SC.SNO AND C.CNO = SC.CNO
  AND  C.SEMESTER = '秋' AND SC.GRADE > 90
GROUP  BY S.SNO, S.SNAME
HAVING COUNT(*) >= 2;
```

（若把"两门以上"严格理解为"超过两门"，改 `HAVING COUNT(*) > 2`，本例结果同样为空。）

**查询结果**

**空集**（无学生满足）。原卷数据中秋季学期成绩 > 90 的只有：王义平（EE-122, 91）、周远行（CS-110, 91），各仅 1 门。

**解析**

- **思路**："几门以上"是**分组计数**，必然出现 `GROUP BY` + `HAVING`。这是判断该不该分组的唯一标准。
- **步骤**：
  1. 先筛出"秋季 + 成绩>90"的记录（4 条可能，实际 2 条）。
  2. 按学生分组，数条数。
  3. HAVING 过滤条数 ≥ 2。
- **易错点（本卷参考答案有严重错误，务必注意）**：
  - 原卷参考答案写作：
    ```sql
    select SNAME from S,SC
    group by S
    where S.SNO=SC.SNO and GRADE>90
    having count(CNO)>2
    ```
    这里有 **3 处错误**：① `GROUP BY` 写在 `WHERE` 之前（子句顺序错误）；② `GROUP BY S` 是表名不是列，且未包含 SNAME；③ 漏掉"秋季学期"条件（需连接 COURSE）。
  - **WHERE 与 HAVING 的分工**：WHERE 过滤**行**（分组前），HAVING 过滤**组**（分组后）。`GRADE>90` 属于行条件，必须在 WHERE。
  - SELECT 中的非聚合列**必须出现在 GROUP BY 中**（本例 SNAME）。

</details>

**知识点拓展——分组查询的标准骨架**

```sql
SELECT   分组列, 聚合函数
FROM     表
WHERE    行条件            -- 分组前过滤
GROUP BY 分组列
HAVING   组条件            -- 分组后过滤，可用聚合函数
ORDER BY 排序
```

| 对比 | WHERE | HAVING |
|---|---|---|
| 执行时机 | 分组**前** | 分组**后** |
| 能否用聚合函数 | 不能 | 能 |
| 作用对象 | 行 | 组 |
| 必须配 GROUP BY | 否 | 是（通常） |

> **口诀**：**"行筛用 WHERE，组筛用 HAVING；聚合函数只能进 HAVING 和 SELECT。"**

---

<a id="ex-3-9"></a>

<a id="nb-05"></a>

### 【题 3-9】三(5) 创建视图：学生姓名 / 已选门数 / 平均成绩

**题目**

创建一个视图，显示出每个学生的姓名、已选课程的门数和该学生的平均成绩。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
CREATE VIEW V_STU_STAT (SNAME, CNUM, AVG_G) AS
SELECT   S.SNAME, COUNT(SC.CNO), AVG(SC.GRADE)
FROM     STUDENT S, SC
WHERE    S.SNO = SC.SNO
GROUP BY S.SNO, S.SNAME;
```

若要求"**每个**学生"（含一门未选的，门数为 0），必须用外连接：

```sql
CREATE VIEW V_STU_STAT (SNAME, CNUM, AVG_G) AS
SELECT   S.SNAME, COUNT(SC.CNO), AVG(SC.GRADE)
FROM     STUDENT S LEFT JOIN SC ON S.SNO = SC.SNO
GROUP BY S.SNO, S.SNAME;
```

**查询结果**

内连接写法（只含选过课的学生）：

| SNAME | CNUM | AVG_G |
|---|---|---|
| 张美林 | 3 | 79.17 |
| 王义平 | 2 | 87.00 |
| 周远行 | 2 | 95.50 |
| 李维 | 2 | 68.50 |
| 王力 | 1 | （空） |

外连接写法会把 5 人全部列出（本例 5 人都有选课记录，两种写法结果相同）。

**解析**

- **思路**：视图 = 给一条 SELECT 起个名字，语法是 `CREATE VIEW 视图名(列名列表) AS 子查询`。这里子查询一定是分组统计。
- **步骤**：连接 STUDENT 与 SC → 按学生分组 → 算 COUNT 与 AVG → 起视图名并给三个列起别名。
- **易错点（本卷参考答案存在子句顺序错误）**：
  - 原卷答案把 `group by SNO` 写在 `where` 之前，**标准 SQL 中 WHERE 必须先于 GROUP BY**，这段代码无法执行。
  - 视图的列名列表可以省略，但**省略后列名取子查询的列名**，聚合列会变成 `COUNT(CNO)` 这种不可直接引用的名字，所以**建议显式写列名**。
  - `AVG` 会**自动忽略 NULL**：王力的成绩为空，`AVG` 返回 NULL，而不是 0。若想让空成绩按 0 计，需 `AVG(COALESCE(GRADE,0))`。
  - `COUNT(*)` 与 `COUNT(列)` 不同：`COUNT(*)` 数行（含空值行），`COUNT(CNO)` 不数 NULL。本例两者都是 1，但通用写法建议 `COUNT(SC.CNO)` 表示"选了几门课"。

</details>

**知识点拓展——视图的三个层次理解**

| 角度 | 内容 |
|---|---|
| **定义** | 从一个或多个基本表（或视图）导出的**虚表**，数据库只存定义不存数据 |
| **作用** | ① 简化查询 ② 提供逻辑独立性 ③ 实现数据安全性（只授权视图）④ 多角度看待同一数据 |
| **可更新性** | 行列子集视图一般可更新；含**聚集、DISTINCT、GROUP BY、多表连接**的视图通常**不可更新** |

> 本例含 GROUP BY 与聚合函数，属于**不可更新视图**——这也是历年"视图能否更新"判断题的标准考法。

---

<a id="ex-3-10"></a>

<a id="nb-06"></a>

### 【题 3-10】三(6) 插入记录 + 修改学分与学时

**题目**

向 COURSE 关系中添加一条记录，记录为 `<CS-119, 计算机, 60, 3, 春>`。将课程号为 CS-221 的课程学分增加为 3，课时数增加为 60。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
-- ① 插入
INSERT INTO COURSE (CNO, DEPT, LHOUR, CREDIT, SEMESTER)
VALUES ('CS-119', '计算机', 60, 3, '春');

-- ② 修改
UPDATE COURSE
SET    CREDIT = 3, LHOUR = 60
WHERE  CNO = 'CS-221';
```

**解析**

- **思路**：插入用 INSERT + VALUES；修改用 UPDATE + SET + WHERE。"增加为"是**赋值**语义，不是"增加"语义。
- **步骤**：
  1. INSERT：注意 VALUES 的顺序必须与列名列表顺序一致。
  2. UPDATE：`SET CREDIT=3, LHOUR=60`，两个赋值之间用**逗号**。
- **易错点（本卷参考答案有语法错误）**：
  - 原卷答案写作 `set CREDIT=CREDIT+3 and LHOUR=LHOUR+60`，这里 **① `and` 应为逗号**；**② 数学意义错了**——题干是"增加**为** 3/60"（改成分 3、60），不是"增加 3/60"。若按原答案执行，CS-221 的学分变成 5、学时变成 100，完全偏离题意。
  - **漏写 WHERE 会更新全表**，这是最致命的错误，也是考试最常扣分处。
  - INSERT 时若省略列名列表，则必须**按建表时的列顺序**给出全部列值。

</details>

**知识点拓展——"增加为"与"增加了"是两种语义**

| 题干表述 | SQL 写法 |
|---|---|
| 学分**增加为** 3 | `SET CREDIT = 3` |
| 学分**增加** 3（即 +3） | `SET CREDIT = CREDIT + 3` |
| 学分**提高 10%** | `SET CREDIT = CREDIT * 1.1` |

> 4-2 卷第五大题 5「将所有不及格的成绩增加 10%」用的是**相对**语义：`SET Grade = Grade * 1.1`。两道题放在一起对比记，考场上就不会再错。

---

<a id="ex-3-11"></a>

<a id="nb-07"></a>

### 【题 3-11】三(7) 统计选课人数（超过十人才统计）并排序

**题目**

统计每门课程的选修人数（超过十人的课程才统计）。要求显示课程号和人数，查询结果按人数降序排列，若人数相同，按课程号升序排列。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
SELECT   CNO, COUNT(*) AS CNUM
FROM     SC
GROUP BY CNO
HAVING   COUNT(*) > 10
ORDER BY CNUM DESC, CNO ASC;
```

或（不依赖别名，标准写法）：

```sql
ORDER BY COUNT(*) DESC, CNO ASC;
```

**查询结果**

**空集**。原卷数据中各课程选课人数为：CS-110 三人、CS-201 两人、EE-201 三人、EE-122 一人、CS-221 一人，**均不超过 10 人**。

**解析**

- **思路**：三个关键词对应三个子句——"每门课程"→`GROUP BY CNO`；"超过十人才统计"→`HAVING COUNT(*)>10`；"降序/升序"→`ORDER BY ... DESC, ... ASC`。
- **步骤**：分组 → 组筛 → 排序（注意多列排序的方向要分别写）。
- **易错点**：
  - 把"超过十人"的条件写进 WHERE：`WHERE COUNT(*)>10` 是**非法**的，聚合函数不能出现在 WHERE。
  - 多列排序只写一个 DESC，第二列会默认升序，指令要求"人数相同按课程号升序"，写成 `ORDER BY CNUM DESC, CNO` 也正确（升序是默认）。
  - "超过十人"是 `>10` 而不是 `>=10`，中文"超过"不含本数。

</details>

**知识点拓展——ORDER BY 的细节**

| 写法 | 含义 |
|---|---|
| `ORDER BY A DESC` | 按 A 降序 |
| `ORDER BY A DESC, B ASC` | A 降序，A 相同则 B 升序 |
| `ORDER BY 2 DESC` | 按 SELECT 列表的**第 2 列**排序（不推荐，可读性差） |
| `ORDER BY CNUM DESC` | 可用列别名（因为 ORDER BY 在 SELECT 之后执行） |

> **NULL 的排序**：各 DBMS 规范不同，MySQL 中 NULL 在升序时排最前、降序时排最后；标准 SQL 未强制。考场上若涉及 NULL 排序，建议在答案中注明所用 DBMS。

---

<a id="ex-3-12"></a>

<a id="nb-08"></a>

### 【题 3-12】三(8) 检索选修 LI 老师所授课程的学生学号

**题目**

检索选修课程中包含 LI 老师所授课程的学生学号。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

原题面给出的三个关系（STUDENT / COURSE / SC）**不含教师信息**，因此必须先补充授课关系。标准解法：

```sql
-- 假定补充关系：TEACHES(TNAME, CNO)  教师名，课程号
SELECT DISTINCT SNO
FROM   SC
WHERE  CNO IN ( SELECT CNO FROM TEACHES WHERE TNAME = 'LI' );
```

**解析**

- **思路**：这是一道"**模式不完备**"的题，考的是能否发现缺表并合理补充，而不是硬凑 SQL。
- **步骤**：
  1. 目标属性：学生学号 → 在 SC 中。
  2. 桥梁：课程号 → 通过 CNO 关联到"谁教这门课"。
  3. 缺表：教师与课程的授课关系不在给定模式中，需补 `TEACHES(TNAME, CNO)`。
  4. 最终：`SC.CNO IN (SELECT CNO FROM TEACHES WHERE TNAME='LI')`，并 `DISTINCT` 去重。
- **易错点（本卷参考答案完全错误，必须点明）**：
  - 原卷参考答案写作 `select SNO from STUDENT where SNAME like '李%'`，这是把 "LI 老师" 误当成"姓李的**学生**"，**与题意毫无关系**。这类参考答案不能照抄。
  - 若考场坚持不补表，应在答卷上写明"题给模式缺少教师-授课关系，需补充 TEACHES(TNAME,CNO)"，这句话本身通常就给分。

</details>

**知识点拓展——"多对多 + 缺表"类题的通用判断法**

拿到题先做一次**属性溯源**：

| 题目中的名词 | 应落在哪张表 | 若不存在 |
|---|---|---|
| 学生、学号、姓名 | STUDENT | —— |
| 课程、课程号、学分 | COURSE | —— |
| 成绩、选课 | SC | —— |
| **教师、老师、讲授** | **TEACHES / 授课表** | **需补充** |

> 历年真题中"老师""职工""仓库管理员"等角色经常只在题干出现而不在模式中，**发现缺表并声明**比强行写错 SQL 得分高。

---

## 四、4-2 卷第五大题（8 小题）精析

<a id="ex-3-13"></a>

<a id="nb-09"></a>

### 【题 3-13】五(1) 创建 SC 表（考虑完整性约束）

**题目**

创建 SC 表，注意考虑完整性约束。数据类型自行设定，保证合理即可。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
CREATE TABLE SC (
    Sno   CHAR(9)  NOT NULL,
    Cno   CHAR(4)  NOT NULL,
    Grade SMALLINT,
    PRIMARY KEY (Sno, Cno),
    FOREIGN KEY (Sno) REFERENCES Student(Sno),
    FOREIGN KEY (Cno) REFERENCES Course(Cno)
);
```

**解析**

- **思路**：完整性约束要答全三类——**实体完整性**（主码）、**参照完整性**（外码）、**用户定义完整性**（NOT NULL / CHECK / 取值范围）。
- **步骤**：
  1. 主码：`(Sno, Cno)` 联合主码，因为同一学生可修多门课、同一课程可被多人修。
  2. 外码：`Sno` 参照 `Student(Sno)`，`Cno` 参照 `Course(Cno)`。
  3. 用户定义：`Sno`、`Cno` 设 NOT NULL（主码属性本就不能为空，显式写更规范）；成绩可空（未考试）。
  4. 可选加强：`CHECK (Grade BETWEEN 0 AND 100)`。
- **易错点（本卷原答案有拼写错误）**：
  - 原答案把 `SMALLINT` 写成 `SNALLINT`，属于笔误，考试写错类型名会扣分。
  - 联合主码写成 `PRIMARY KEY (Sno), PRIMARY KEY (Cno)` 是两个主码，语法错误。
  - 只写主码不写外码，丢参照完整性分。

</details>

**知识点拓展——完整性约束清单**

| 约束 | 关键字 | 作用 |
|---|---|---|
| 主码 | `PRIMARY KEY` | 唯一 + 非空，实体完整性 |
| 外码 | `FOREIGN KEY ... REFERENCES` | 参照完整性，可加 `ON DELETE CASCADE` |
| 唯一 | `UNIQUE` | 允许一个 NULL，其余不重复 |
| 非空 | `NOT NULL` | 用户定义完整性 |
| 检查 | `CHECK (条件)` | 用户定义完整性 |
| 默认 | `DEFAULT 值` | 用户定义完整性 |

**外码的三种违约处理**（常考）：

| 策略 | 关键字 | 行为 |
|---|---|---|
| 拒绝 | `NO ACTION` / `RESTRICT`（默认） | 有引用则不允许删除/修改 |
| 级联 | `CASCADE` | 被参照行删除时，引用行一起删 |
| 置空 | `SET NULL` | 引用行的外码置空 |

---

<a id="ex-3-14"></a>

<a id="nb-10"></a>

### 【题 3-14】五(2) 增加联系电话属性并要求取值唯一

**题目**

在 Student 表中增加联系电话属性 Stel，要求取值唯一。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
ALTER TABLE Student ADD Stel CHAR(11) UNIQUE;
```

**解析**

- **思路**：增加列用 `ALTER TABLE ... ADD`；"取值唯一"用 `UNIQUE` 约束（不是 `PRIMARY KEY`，因为一个表只能有一个主码）。
- **步骤**：ALTER TABLE 表名 ADD 列名 类型 约束。
- **易错点**：
  - 用 `PRIMARY KEY` 来实现唯一 → 错，Student 已有 Sno 作主码。
  - 忘记写 `UNIQUE`，只加列不满足"取值唯一"要求。
  - 若表中已有数据，新增的非空列需要给默认值或允许 NULL。

</details>

**知识点拓展——`UNIQUE` 与 `PRIMARY KEY` 的区别**

| 对比项 | PRIMARY KEY | UNIQUE |
|---|---|---|
| 数量 | 一个表只能 1 个 | 可以有多个 |
| 是否允许 NULL | 不允许 | **允许一个 NULL**（多数 DBMS） |
| 是否自动建索引 | 是（聚簇） | 是（非聚簇） |
| 定义位置 | 表级或列级 | 表级或列级 |

---

<a id="ex-3-15"></a>

<a id="nb-11"></a>

### 【题 3-15】五(3) 插入一条学生记录

**题目**

学生表中插入记录：2201040101，李明，男。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
INSERT INTO Student (Sno, Sname, Ssex)
VALUES ('2201040101', '李明', '男');
```

**解析**

- **思路**：题目只给三个属性，其余（Sage、Sdept）未给 → 必须**显式列出列名**，其余列自动取 NULL（或 DEFAULT）。
- **步骤**：INSERT INTO 表(列1,列2,列3) VALUES(值1,值2,值3)。
- **易错点**：
  - 不写列名列表直接 `VALUES('2201040101','李明','男')` → 会报"列数不匹配"。
  - 学号若为 CHAR 类型，值必须加单引号——**字符型不能省引号**。

</details>

**知识点拓展——INSERT 的三种形式**

```sql
-- ① 插入单行（指定列）
INSERT INTO T (a,b) VALUES (1,2);
-- ② 插入单行（全列，顺序必须与表结构一致）
INSERT INTO T VALUES (1,2,3);
-- ③ 插入查询结果（批量）
INSERT INTO T (a,b) SELECT x,y FROM T2 WHERE ...;
```

---

<a id="ex-3-16"></a>

<a id="nb-12"></a>

### 【题 3-16】五(4) 三表连接 + 双列排序

**题目**

查询计算机系选修"高等数学"课程的学生学号、姓名及成绩，结果按照成绩由高到低排序，成绩相同的按照学号由低到高排序。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
SELECT   S.Sno, S.Sname, SC.Grade
FROM     Student S, SC, Course C
WHERE    S.Sno = SC.Sno AND C.Cno = SC.Cno
  AND    S.Sdept = '计算机' AND C.Cname = '高等数学'
ORDER BY SC.Grade DESC, S.Sno ASC;
```

**解析**

- **思路**：要姓名（Student）、成绩（SC）、课程名条件（Course）→ 三表。
- **步骤**：先写两个连接条件，再写两个筛选条件，最后双列排序。
- **易错点**：
  - `ORDER BY Grade DESC, Sno` 中第二列默认升序，符合题意，但写上 `ASC` 更明确。
  - "成绩相同"的比较基于排序结果，不需要额外写 `WHERE` 条件。

</details>

**知识点拓展——排序与 NULL**

若存在空成绩，`ORDER BY Grade DESC` 时 NULL 的位置各 DBMS 不同。可在答案中注明：MySQL 降序时 NULL 排最后。

---

<a id="ex-3-17"></a>

<a id="nb-13"></a>

### 【题 3-17】五(5) 不及格成绩增加 10%

**题目**

将所有不及格的成绩增加 10%。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
UPDATE SC
SET    Grade = Grade * 1.1
WHERE  Grade < 60;
```

**解析**

- **思路**："增加 10%"是**相对**变化 → `Grade * 1.1`；"不及格"是行条件 → `WHERE Grade < 60`。
- **步骤**：UPDATE 表 SET 列=表达式 WHERE 条件。
- **易错点**：
  - 写成 `Grade = Grade + 10` —— 那是"加 10 分"不是"加 10%"。
  - 漏 WHERE → **全表所有成绩都乘 1.1**，包括 90 分的。
  - "不及格"的界限：通常 `<60`；若教材用 `<=59` 等价，但写 `<60` 更通用。

</details>

**知识点拓展——UPDATE 的表达式更新**

`SET` 右侧是**表达式**，可以引用本行其他列，也可以引用聚合以外的标量函数：

```sql
SET Grade = Grade * 1.1              -- 相对增加
SET Grade = CASE WHEN Grade<60 THEN 60 ELSE Grade END   -- 保底处理
SET Stel  = CONCAT('0451-', Stel)    -- 字符串拼接
```

> **安全提示**：执行 UPDATE/DELETE 前先用同条件的 SELECT 验证影响行数，这是工程习惯，也是考试"写对 WHERE"的自觉。

---

<a id="ex-3-18"></a>

<a id="nb-14"></a>

### 【题 3-18】五(6) 计算机系没选修 1 号课的学生姓名

**题目**

查询计算机系没有选修 1 号课的学生姓名。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
SELECT Sname
FROM   Student
WHERE  Sdept = '计算机'
  AND  Sno NOT IN ( SELECT Sno FROM SC WHERE Cno = '1' );
```

更安全（抗 NULL）的写法：

```sql
SELECT S.Sname
FROM   Student S
WHERE  S.Sdept = '计算机'
  AND  NOT EXISTS ( SELECT * FROM SC WHERE SC.Sno = S.Sno AND SC.Cno = '1' );
```

**解析**

- **思路**："没有选"= 存在性判断取反 → `NOT IN` 或 `NOT EXISTS`。
- **步骤**：先确定"选了 1 号课的人"集合，再从计算机系学生中剔除。
- **易错点**：
  - `NOT IN` 的子查询若返回 NULL，结果会整体为空 → 用 `NOT EXISTS` 更稳（见题 2-5 拓展）。
  - 漏写 `Sdept='计算机'` → 变成"全校没选 1 号课的学生"。
  - 把条件写成 `WHERE Cno <> '1'`（在连接里）→ 语义变成"选了非 1 号课"，完全错。

</details>

**知识点拓展——"没有"类题目的四种写法对比**

| 写法 | SQL | 特点 |
|---|---|---|
| NOT IN | `Sno NOT IN (SELECT ...)` | 简洁，怕 NULL |
| NOT EXISTS | `NOT EXISTS (SELECT * ... WHERE 相关)` | 抗 NULL，推荐 |
| 差运算 | `π(全体) − π(选了的)` | 关系代数写法 |
| LEFT JOIN + IS NULL | `LEFT JOIN SC ON ... WHERE SC.Sno IS NULL` | 性能常优 |

---

<a id="ex-3-19"></a>

<a id="nb-15"></a>

### 【题 3-19】五(7) 删除没有成绩的选课记录

**题目**

删除所有没有成绩的选课记录。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
DELETE FROM SC WHERE Grade IS NULL;
```

**解析**

- **思路**："没有成绩"= 空值 → 必须用 `IS NULL`，不能用 `= NULL`。
- **步骤**：DELETE FROM 表 WHERE 条件。
- **易错点（最高频）**：
  - `WHERE Grade = NULL` **永远不成立**（NULL 参与比较结果为 UNKNOWN），删除 0 行。这是 SQL 最经典的坑。
  - 同理 `Grade <> NULL` 也不成立。
  - 若"没有成绩"被理解为"成绩为 0"，那要写 `Grade = 0`，但题干"没有成绩"标准语义是 NULL。
  - 漏 WHERE → 清空整张表。

</details>

**知识点拓展——NULL 的三值逻辑**

| 表达式 | 结果 |
|---|---|
| `NULL = NULL` | UNKNOWN |
| `NULL <> NULL` | UNKNOWN |
| `NULL + 5` | NULL |
| `NULL IS NULL` | TRUE |
| `COUNT(*)` 含 NULL 行 | 计入 |
| `COUNT(列)` | 不计 NULL |
| `AVG/SUM/MAX/MIN` | 忽略 NULL |
| `WHERE 条件` 为 UNKNOWN | 该行**不返回** |

> **背诵**：**判断空值只能用 `IS NULL` / `IS NOT NULL`；聚合函数一律跳过 NULL；`COUNT(*)` 例外。**

---

<a id="ex-3-20"></a>

<a id="nb-16"></a>

### 【题 3-20】五(8) 创建视图 v_cj

**题目**

创建成绩视图 v_cj，其中记录所有学生的学号，姓名，所修课程门数，所修总学分，平均分，最高分，最低分。

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
CREATE VIEW v_cj (Sno, Sname, Cnt, SumCredit, AvgG, MaxG, MinG) AS
SELECT   S.Sno, S.Sname,
         COUNT(SC.Cno), SUM(C.Ccredit), AVG(SC.Grade),
         MAX(SC.Grade), MIN(SC.Grade)
FROM     Student S
         LEFT JOIN SC     ON S.Sno  = SC.Sno
         LEFT JOIN Course C ON C.Cno = SC.Cno
GROUP BY S.Sno, S.Sname;
```

**解析**

- **思路**：六个统计列 → 三表 + 分组 + 五个聚合函数。
- **步骤**：
  1. 连接 Student—SC—Course（成绩在 SC，学分在 Course）。
  2. 按学生分组（`GROUP BY S.Sno, S.Sname`，Sname 不是聚合列必须进 GROUP BY）。
  3. 依次算 COUNT / SUM / AVG / MAX / MIN。
- **易错点（极易丢分）**：
  - **总学分必须 `SUM(C.Ccredit)`，不能 `SUM(SC.Cno)`** —— 学分来自 Course 表，不在 SC 中。
  - `COUNT(*)` 与 `COUNT(SC.Cno)` 在**外连接**下不同：前者把"没选课"的行也数成 1，后者数成 0。题目说"所有学生"，应该用 `COUNT(SC.Cno)`。
  - 用内连接会**丢掉没选课的学生**，与"所有学生"矛盾 → 用 `LEFT JOIN`。
  - 漏 `GROUP BY S.Sname` → 报"列不在 GROUP BY 中"。

</details>

**知识点拓展——聚合函数一览**

| 函数 | 作用 | 是否忽略 NULL | 能否用于字符型 |
|---|---|---|---|
| COUNT(*) | 行数 | 不忽略 | 是 |
| COUNT(列) | 非空值个数 | 忽略 | 是 |
| SUM | 求和 | 忽略 | 否 |
| AVG | 平均 | 忽略 | 否 |
| MAX / MIN | 最大/最小 | 忽略 | **是**（按字典序） |

> **易错**：`AVG(Grade)` ≠ `SUM(Grade)/COUNT(*)`，因为前者分母不含 NULL 行。这是历年计算题的经典陷阱。

---

## 五、4-3 卷综合题 SQL 部分精析

<a id="ex-3-21"></a>

<a id="nb-17"></a>

### 【题 3-21】综合 1(1) 创建 SC 表（简化版）

**题目**

创建学生选课表 SC，包括字段 sno, cno, grade，分别代表学号、课程号、成绩。其中学号和课程号为联合主键，学号参照学生表学号，课程号参照课程表课程号。

<details>
<summary>点击展开答案与解析</summary>

**标准答案（原卷答案，已修正拼写）**

```sql
CREATE TABLE SC (
    Sno   CHAR(9),
    Cno   CHAR(4),
    Grade SMALLINT,
    PRIMARY KEY (Sno, Cno),
    FOREIGN KEY (Sno) REFERENCES Student(Sno),
    FOREIGN KEY (Cno) REFERENCES Course(Cno)
);
```

> 原卷答案把 `SMALLINT` 误拼为 `SNALLINT`，其余正确。

**解析**

- **思路**：与题 3-13 完全同型，属"同一考点在不同卷重复出现"，说明**建表带完整性约束是必考项**。
- **易错点**：见题 3-13。

</details>

**知识点拓展**：见题 3-13 的完整性约束清单与外码违约处理。**建议把这道题的答案当成模板背下来**，四份卷子里出现了 3 次。

---

<a id="ex-3-22"></a>

<a id="nb-18"></a>

### 【题 3-22】综合 1(2) 姓"欧阳"且全名为三个汉字

**题目**

查询姓"欧阳"且全名为三个汉字的学生的姓名。

<details>
<summary>点击展开答案与解析</summary>

**标准答案（原卷答案）**

```sql
SELECT Sname
FROM   Student
WHERE  Sname LIKE '欧阳_';
```

**解析**

- **思路**：LIKE 中 `_` 匹配**任意单个字符**，`%` 匹配**任意长度（含 0）字符串**。"三个汉字"= "欧阳"两字 + 1 字 → `欧阳_`。
- **步骤**：确定前缀两个字符固定 → 后面恰好一个字符 → `'欧阳_'`。
- **易错点**：
  - 写成 `'欧阳%'` → 会把"欧阳娜娜"（四字）也算进来。
  - 写成 `'欧阳__'` → 变成四个字。
  - 忘记 `_` 是单字符通配符，误以为是"任意"。

</details>

**知识点拓展——LIKE 通配符与转义**

| 通配符 | 含义 | 示例 | 匹配 |
|---|---|---|---|
| `%` | 任意个（≥0）字符 | `'刘%'` | 刘、刘邦、刘德华 |
| `_` | 恰好一个字符 | `'刘_'` | 刘邦、刘三（不含"刘"和"刘德华"） |
| `[abc]` | 集合中任一（SQL Server） | `'[张王]%'` | 张…、王… |
| `ESCAPE` | 转义符 | `LIKE '50\%' ESCAPE '\'` | 含"50%"的字符串 |

**"姓+名字长度"类题的通用解法**

| 要求 | 写法 |
|---|---|
| 姓刘 | `LIKE '刘%'` |
| 姓刘且名为 2 字（共 3 字） | `LIKE '刘__'` |
| 姓欧阳且共 3 字 | `LIKE '欧阳_'` |
| 名字第二个字是"小" | `LIKE '_小%'` |

---

<a id="ex-3-23"></a>

<a id="nb-19"></a>

### 【题 3-23】综合 2 创建学生表 + 查询姓刘学生

**题目**

2(1) 创建一个学生表 student，字段为 sno, sname, ssex, sage, sdept，分别代表学号、姓名、性别、年龄、系别，学号为主键。
2(3) 查询所有姓刘学生的姓名、学号和性别。

<details>
<summary>点击展开答案与解析</summary>

**标准答案（原卷答案）**

```sql
-- 2(1)
CREATE TABLE Student (
    Sno   CHAR(9) PRIMARY KEY,
    Sname CHAR(20),
    Ssex  CHAR(2),
    Sage  SMALLINT,
    Sdept CHAR(20)
);

-- 2(3)
SELECT Sname, Sno, Ssex
FROM   Student
WHERE  Sname LIKE '刘%';
```

**解析**

- **思路**：主键用列级约束 `PRIMARY KEY` 直接跟在列定义后；查询用 `%` 通配。
- **易错点**：
  - 列级 `PRIMARY KEY` 只能用于单列主码；联合主码必须用表级 `PRIMARY KEY (A,B)`。
  - `Ssex CHAR(2)` 才能存"男/女"（注意中文在部分 DBMS 中一个汉字占 2 字节），写 `CHAR(1)` 会截断。

</details>

**知识点拓展**——原卷此处题号跳号（1→3，缺 2(2)），属原卷排版问题。可推测 2(2) 为"插入记录"类，与 4-2 卷五(3) 同型，解题方法参见题 3-15。

---

## 六、4-4 卷第四大题（6 小题）精析

> 题面关系：`S(sno, sname, city)`、`P(pno, pname, color, weight)`、`SP(sno, pno, qty)`
> 以下答案均与原卷参考答案一致，已在解析中指出可改进处。

<a id="ex-3-24"></a>

<a id="nb-20"></a>

### 【题 3-24】四(1) 创建供应关系 SP

**题目**

创建供应关系 SP，要给出必要的完整性约束。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案（原卷答案）**

```sql
CREATE TABLE SP (
    sno  CHAR(10) NOT NULL,
    pno  CHAR(10) NOT NULL,
    qty  INT      NOT NULL,
    PRIMARY KEY (sno, pno),
    FOREIGN KEY (sno) REFERENCES S(sno),
    FOREIGN KEY (pno) REFERENCES P(pno)
);
```

**解析**

- **思路**：供应关系是典型的"联系集转关系"，主码是两个外码的组合，且两个外码分别参照两张实体表。
- **易错点**：
  - `qty` 加 NOT NULL 是对的（供应量不能为空），但若要允许"暂未确定数量"，可去掉。原卷答案保留 NOT NULL 更严格。
  - 联合主码顺序 `(sno, pno)` 与 `(pno, sno)` 等价，但写清楚更规范。

</details>

**知识点拓展——联系集转关系模式的规则**

| 联系类型 | 转换方法 |
|---|---|
| 1:1 | 可并入任一端，外码加在**不常变动**的一端 |
| 1:n | 并入 n 端，n 端加 1 端的主码作外码 |
| m:n | **独立成一表**，主码 = 两端主码的组合，并附联系属性 |

本例 SP 属 m:n（一个供应商供多种零件，一种零件由多家供应），所以必须独立成表。

---

<a id="ex-3-25"></a>

### 【题 3-25 ~ 3-28】四(2) ~ 四(5) 增删改查四连

**题目与标准答案（原卷答案）**

**四(2) 插入 + 查询**

```sql
INSERT INTO S (sno, sname, city)
VALUES ('007', '滨江', '哈尔滨');

SELECT * FROM S WHERE city = '哈尔滨';
```

**四(3) 三表连接 + 排序**

```sql
SELECT S.sname, P.pname, SP.qty
FROM   S, P, SP
WHERE  S.sno = SP.sno AND P.pno = SP.pno
  AND  S.city = '哈尔滨'
ORDER BY SP.qty DESC;
```

**四(4) 批量修改颜色**

```sql
UPDATE P
SET    color = 'blue'
WHERE  color = 'black';
```

**四(5) 创建统计视图**

```sql
CREATE VIEW nu AS
SELECT   pno, SUM(qty) AS total_qty
FROM     SP
GROUP BY pno;
```

**解析**

- **思路**：四道题分别是 INSERT、连接查询、UPDATE、视图，覆盖 SQL 的四大基本动作，是最标准的"送分题"。
- **易错点**：
  - 四(2) 题面说"再查询出所有位于哈尔滨的供应商信息"，用 `SELECT *` 即可；若要求指定列要按题面改。
  - 四(3) 中 `qty` 在 SP，`sname` 在 S，`pname` 在 P → 三表缺一不可。
  - 四(5) 题干要求视图名 **nu**，原卷参考答案写成 `mu`，属笔误；**考试按题面写 nu**。
  - 四(5) 的 `SUM(qty)` 会忽略 NULL，若需把 NULL 当 0 用 `SUM(COALESCE(qty,0))`。

**知识点拓展——"统计类视图"的三个坑**

1. **别名必须给**：`SUM(qty) AS total_qty`，否则列名叫 `SUM(qty)`，无法引用。
2. **GROUP BY 必须与 SELECT 的非聚合列一致**。
3. 含聚合的视图**不可更新**（不能对它执行 INSERT/UPDATE/DELETE）。

---

<a id="ex-3-29"></a>

<a id="nb-21"></a>

### 【题 3-29】四(6) 删除没有供应过零件的供应商

**题目**

删除没有供应过零件的供应商。（5 分）

<details>
<summary>点击展开答案与解析</summary>

**标准答案（原卷答案）**

```sql
DELETE FROM S
WHERE  sno NOT IN ( SELECT sno FROM SP );
```

**解析**

- **思路**："没有供应过"= 不在 SP 中出现 → `NOT IN` 子查询。
- **易错点（重要）**：
  - 若 `SP.sno` 存在 NULL，`NOT IN` 会导致**一行都删不掉**。更稳的写法：
    ```sql
    DELETE FROM S
    WHERE NOT EXISTS (SELECT * FROM SP WHERE SP.sno = S.sno);
    ```
  - 若 S 与 SP 之间建了外码且策略为 RESTRICT，删除会因参照完整性被拒绝——**考试时可注明"需先删除或置空引用记录"**。
  - 漏 WHERE = 清空供应商表（灾难性错误）。

</details>

**知识点拓展——DELETE 与 TRUNCATE 与 DROP 的区别**

| 语句 | 类型 | 删除对象 | 能否回滚 | 是否记日志（逐行） |
|---|---|---|---|---|
| `DELETE FROM T WHERE ...` | DML | 满足条件的**行** | 可（事务内） | 是 |
| `TRUNCATE TABLE T` | DDL | **全部行** | 一般不可 | 否（快） |
| `DROP TABLE T` | DDL | **表结构 + 数据** | 不可 | —— |

---

<a id="ex-3-30"></a>

<a id="nb-22"></a>

### 【题 3-30】4-4 卷一、5 —— CREATE INDEX 填空

**题目**

在 Instructor 关系上定义以 dept_name 为搜索码的、名为 dept_11 的索引，请补充完整该语句：
`（　）dept_11（　）instructor (dept_name);`

<details>
<summary>点击展开答案与解析</summary>

**标准答案**

```sql
CREATE INDEX dept_11 ON instructor (dept_name);
```

即第一个空 **CREATE INDEX**，第二个空 **ON**。

**解析**

- **思路**：索引语句的固定骨架是 `CREATE [UNIQUE] INDEX 索引名 ON 表名(列名 [ASC|DESC])`。
- **易错点**：
  - 混淆 `CREATE INDEX`（建索引）与 `CREATE TABLE`（建表）。
  - 索引名与表名位置颠倒：**先索引名，后 ON 表名**。

</details>

**知识点拓展——索引要点**

| 项目 | 说明 |
|---|---|
| 作用 | 加快**查询**（尤其等值、范围、排序），代价是降低**更新**速度、占空间 |
| 类型 | 聚簇索引（决定物理顺序，一表一个）、非聚簇索引（可多个）、唯一索引 |
| 搜索码 | 建索引所用的属性（本例 dept_name） |
| 不适用 | 区分度极低的列（如性别）、很少作为查询条件的列 |

> 这与第 11 章"索引"内容和第 9 章"查询优化"直接相关，属于跨章连环考点。

---

## 七、本章必背清单

1. **SQL 四类子语言**：DDL / DML / DCL / TCL。
2. **子句顺序**：SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY（书写），执行时 FROM 最先、SELECT 靠后。
3. **建表四件套**：列定义、PRIMARY KEY、FOREIGN KEY、CHECK/NOT NULL。
4. **联合主码必须表级定义**。
5. **ALTER 改结构、UPDATE 改数据、ALTER 加列用 ADD**。
6. **LIKE**：`%` 任意长，`_` 单字符。
7. **NULL 判断只能用 IS NULL**。
8. **WHERE 筛行、HAVING 筛组**，聚合函数不能进 WHERE。
9. **AVG/SUM/MAX/MIN 忽略 NULL，COUNT(*) 不忽略**。
10. **IN ≡ =ANY，NOT IN ≡ <>ALL**，"没有"优先 `NOT EXISTS`。
11. **视图只存定义**，含聚合/GROUP BY/多表连接的视图不可更新。
12. **外连接**用于"包含未匹配记录"（如"所有学生"）。

## 八、本章易错点汇总

| 易错点 | 正确做法 |
|---|---|
| GROUP BY 写在 WHERE 前 | **WHERE 必须先于 GROUP BY** |
| `SET a=1 and b=2` | 多个赋值用**逗号** |
| `WHERE Grade = NULL` | 用 `IS NULL` |
| `LIKE '欧阳%'` 当三字 | 三字用 `LIKE '欧阳_'` |
| 漏写 WHERE 就 UPDATE/DELETE | 必然全表操作，先 SELECT 验证 |
| 三表连接只写一个连接条件 | n 表需 **n−1** 个连接条件 |
| `COUNT(*)` 当"选课门数"（外连接下） | 用 `COUNT(SC.Cno)` |
| 总学分用 `SUM(SC.Cno)` | 用 `SUM(C.Ccredit)` |
| "增加为 3" 写成 `CREDIT=CREDIT+3` | "增加为"是赋值，"增加"才是累加 |
| 视图名不按题面写（nu 写成 mu） | 严格照抄题目给定的名称 |
| 用 PRIMARY KEY 实现"取值唯一" | 用 `UNIQUE` |
| 题干缺教师表还硬写 SQL | 声明"需补充 TEACHES(TNAME,CNO)" |

---

*本文档全部题目、表结构与数据均溯源至 `原始资料（未随仓库分发）` 中的 4-1、4-2、4-3、4-4 四份试卷；参考答案注明"原卷答案"者为原卷所给，其余为按标准 SQL 校正后的写法，差异已在解析中逐条说明。*
