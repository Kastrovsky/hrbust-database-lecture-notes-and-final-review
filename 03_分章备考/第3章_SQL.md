# 【大二资料整理-备考】第 3 章 · 关系数据库标准语言 SQL

> **本章依据**：哈理工试卷中 SQL 大题（2021-2022 A 卷第(五)题 1-8、综合卷综合题 1/2/3、2024-2025 期末第(四)题 1-6、20 级扫描卷 SQL 片段）。
> **章节定位**：对应王珊《概论》第 3 章。本章是**分值最高的大题章**（建表 + 增删改查 + 视图 + 嵌套查询），几乎每套卷都有 30 分左右的 SQL。
> **统一表结构**（试卷常用）：`Student(Sno,Sname,Sage,Ssex,Sdept)`、`Course(Cno,Cname,Ccredit,Cpno)`、`SC(Sno,Cno,Grade)`；2024-2025 卷另用 `S(sno,sname,city)`、`P(pno,pname,color,weight)`、`SP(sno,pno,qty)`。

---

## 一、数据定义（DDL）

<a id="nb-01"></a>

### 题 3.1（SQL·建表）创建 SC 表并考虑完整性约束
**【题目】** 创建选课表 SC，包含字段 sno、cno、grade（学号、课程号、成绩）。其中学号和课程号为联合主键，学号参照学生表学号，课程号参照课程表课程号。
**【答案】**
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
**【解析】** 联合主键用 `PRIMARY KEY(Sno,Cno)`；外码用 `FOREIGN KEY ... REFERENCES`，满足**参照完整性**。
**【知识点拓展】** 主码约束（实体完整性）+ 外码约束（参照完整性）是建表第一要务。外码违约策略可加 `ON DELETE/UPDATE CASCADE|SET NULL`（见第 5 章）。`Grade` 一般允许 NULL（未考试无成绩）。

<a id="nb-02"></a>

### 题 3.2（SQL·改表）增加属性并设唯一约束
**【题目】** 在 Student 表中增加联系电话属性 Stel，要求取值唯一。
**【答案】**
```sql
ALTER TABLE Student ADD Stel CHAR(11) UNIQUE;
```
**【解析】** `ALTER TABLE ... ADD` 增加列；`UNIQUE` 保证取值唯一（允许一个 NULL）。
**【知识点拓展】** `UNIQUE` 与 `PRIMARY KEY` 区别：一张表只能一个主码，但可有多个 UNIQUE；主码列**不允许 NULL**，UNIQUE 允许一个 NULL（部分 DBMS 允许多个 NULL）。

<a id="nb-03"></a>

### 题 3.3（SQL·建表）创建供应商-零件供应表 SP（2024-2025 期末）
**【题目】** 创建供应关系 SP(sno,pno,qty)，给出必要的完整性约束（sno 参照 S，pno 参照 P）。
**【答案】**
```sql
CREATE TABLE SP (
    sno  CHAR(10) NOT NULL,
    pno  CHAR(10) NOT NULL,
    qty  INT NOT NULL,
    PRIMARY KEY (sno, pno),
    FOREIGN KEY (sno) REFERENCES S(sno),
    FOREIGN KEY (pno) REFERENCES P(pno)
);
```
**【解析】** 与题 3.1 同理；`NOT NULL` 体现实体完整性（码属性不可空）。

---

## 二、数据更新（DML）

<a id="nb-04"></a>

### 题 3.4（SQL·插入）插入记录
**【题目】** 学生表中插入记录：(2201040101，李明，男)。
**【答案】**
```sql
INSERT INTO Student(Sno, Sname, Ssex) VALUES ('2201040101', '李明', '男');
```
**【解析】** 列名与值一一对应；未列出的列取默认值或 NULL。
**【知识点拓展】** 若省略列名则必须按表定义顺序给全所有列的值。

<a id="nb-05"></a>

### 题 3.5（SQL·更新）批量修改
**【题目】** 将所有不及格的成绩增加 10%。
**【答案】**
```sql
UPDATE SC SET Grade = Grade * 1.1 WHERE Grade < 60;
```
**【解析】** `SET` 中用表达式，`WHERE` 限定不及格（<60）。**注意**：更新后 Grade 可能仍 <60 或变 ≥60，本句一次性按原值计算，不会反复叠加（单条 UPDATE 基于更新前快照）。
**【知识点拓展】** ⚠️ 20 级扫描卷出现 `UPDATE COURSE SET CREDIT=CREDIT+3 and LHOUR=LHOUR+60 ...` —— **`and` 是错误写法**！多列更新必须用**逗号**分隔：`SET CREDIT=CREDIT+3, LHOUR=LHOUR+60`。这是高频语法坑。

<a id="nb-06"></a>

### 题 3.6（SQL·更新）按条件改色
**【题目】** 将所有黑色零件的颜色改为蓝色（2024-2025 期末）。
**【答案】**
```sql
UPDATE P SET color = 'blue' WHERE color = 'black';
```
**【解析】** 单表更新，条件为颜色等于'black'。

<a id="nb-07"></a>

### 题 3.7（SQL·删除）删除无成绩记录 / 删除未供应供应商
**【题目】** ① 删除所有没有成绩的选课记录。② 删除没有供应过零件的供应商（2024-2025 期末）。
**【答案】**
```sql
-- ① 无成绩 = Grade IS NULL
DELETE FROM SC WHERE Grade IS NULL;
-- ② 用子查询定位"未在 SP 中出现过的供应商"
DELETE FROM S WHERE sno NOT IN (SELECT sno FROM SP);
```
**【解析】** 判断空值必须用 `IS NULL`（不能用 `= NULL`）。`NOT IN` 子查询实现"不在供应列表中"的删除。
**【知识点拓展】** ⚠️ NULL 三值逻辑：`Grade = NULL` 永远为 unknown，永远删不掉，必须用 `IS NULL`。这是 SQL 最经典的坑。

---

## 三、数据查询（SELECT，本章核心）

<a id="nb-08"></a>

### 题 3.8（SQL·连接+排序）查询计算机系选修某课的学生
**【题目】** 查询计算机系选修"高等数学"课程的学生学号、姓名及成绩，结果按成绩从高到低排序，成绩相同的按学号从低到高排序。
**【答案】**
```sql
SELECT s.Sno, s.Sname, sc.Grade
FROM   Student s JOIN SC sc ON s.Sno = sc.Sno
       JOIN Course c ON sc.Cno = c.Cno
WHERE  s.Sdept = '计算机系' AND c.Cname = '高等数学'
ORDER BY sc.Grade DESC, s.Sno ASC;
```
**【解析】** 三表连接 + 双条件筛选 + 多列排序（`DESC`/`ASC` 分别指定）。
**【知识点拓展】** `ORDER BY` 多列：先按第一列，第一列相同才看第二列。默认 ASC。

<a id="nb-09"></a>

### 题 3.9（SQL·嵌套 NOT EXISTS）没选修 1 号课的学生
**【题目】** 查询计算机系没有选修 1 号课的学生姓名。
**【答案】**
```sql
SELECT Sname FROM Student s
WHERE s.Sdept = '计算机系'
  AND NOT EXISTS (
      SELECT 1 FROM SC WHERE SC.Sno = s.Sno AND SC.Cno = '1');
```
**【解析】** "没有选修" = 不存在相关记录 → `NOT EXISTS` 相关子查询，最标准写法。
**【知识点拓展】** 全称量词/否定统一用 `NOT EXISTS`。等价关系代数用**差运算**（见第 2 章题 2.8）。扫描卷曾出现 `WHERE SNO EXISTS(...)` 的**错误语法**，正确是 `NOT EXISTS` 且需关联外部 `s.Sno`。

<a id="nb-10"></a>

### 题 3.10（SQL·模糊查询 LIKE）
**【题目】** ① 查询姓"欧阳"且全名为三个汉字的学生姓名。② 查询所有姓刘学生的姓名、学号和性别。
**【答案】**
```sql
-- ① 欧阳 + 正好一个汉字：'欧阳_'（_ 匹配单个字符）
SELECT Sname FROM Student WHERE Sname LIKE '欧阳_';
-- ② 姓刘：'刘%'（% 匹配任意长度）
SELECT Sname, Sno, Ssex FROM Student WHERE Sname LIKE '刘%';
```
**【解析】** `_` 匹配**单个**任意字符，`%` 匹配**任意长度**任意字符。
**【知识点拓展】** ⚠️ 扫描卷出现 `SNAME LIKE '*%'` —— **`*` 不是 SQL 通配符**，必须用 `%`。另一个坑：前导通配符 `'%张'` 会导致索引失效，查询变慢（见第 9 章）。

<a id="nb-11"></a>

### 题 3.11（SQL·分组+聚集）统计每门课的选课人数（2024-2025 期末）
**【题目】** 查询每门课的选课人数，只列出选课人数 >10 的课程号，按人数降序、课程号升序排列。
**【答案】**
```sql
SELECT   Cno, COUNT(Sno) AS cnt
FROM     SC
GROUP BY Cno
HAVING   COUNT(Sno) > 10
ORDER BY cnt DESC, Cno ASC;
```
**【解析】** `GROUP BY` 分组，`HAVING` 分组**后**筛组（可用聚集），`ORDER BY` 排序。`COUNT(Sno)` 统计人数。
**【知识点拓展】** **WHERE 与 HAVING 的区别**：WHERE 在分组前筛"行"，HAVING 在分组后筛"组"。"人数>10"必须用 HAVING，不能放 WHERE（WHERE 不能用聚集函数）。扫描卷原作答 `gPOUP by` / `a s` 为笔误，正式作答如上。

<a id="nb-12"></a>

### 题 3.12（SQL·多表统计）哈尔滨供应商的零件供应情况（2024-2025 期末）
**【题目】** 查询位于哈尔滨的供应商零件供应情况，结果包括供应商名、零件名、供应量，按供应量降序排列。
**【答案】**
```sql
SELECT s.sname, p.pname, sp.qty
FROM   S s, P p, SP sp
WHERE  s.sno = sp.sno AND p.pno = sp.pno
  AND  s.city = '哈尔滨'
ORDER BY sp.qty DESC;
```
**【解析】** 三表连接（也可用 JOIN 语法），定位哈尔滨供应商，按供应量降序。
**【知识点拓展】** 旧式逗号连接等价于 `INNER JOIN ... ON`；现代写法推荐显式 JOIN，可读性更好。

---

## 四、视图

<a id="nb-13"></a>

### 题 3.13（SQL·视图）创建成绩统计视图
**【题目】** 创建成绩视图 v_cj，记录所有学生的学号、姓名、所修课程门数、所修总学分、平均分、最高分、最低分（2021-2022 A 卷）。
**【答案】**
```sql
CREATE VIEW v_cj AS
SELECT   s.Sno, s.Sname,
         COUNT(sc.Cno)                    AS 门数,
         SUM(c.Ccredit)                   AS 总学分,
         AVG(sc.Grade)                    AS 平均分,
         MAX(sc.Grade)                    AS 最高分,
         MIN(sc.Grade)                    AS 最低分
FROM     Student s LEFT JOIN SC sc ON s.Sno = sc.Sno
         LEFT JOIN Course c ON sc.Cno = c.Cno
GROUP BY s.Sno, s.Sname;
```
**【解析】** 视图是"虚表"，只存定义（SELECT 语句），不存数据；此处用聚集 + 分组统计每个学生成绩。用 `LEFT JOIN` 可让"没选课的学生"也出现在视图中（门数=0）。
**【知识点拓展】** 视图更新限制：含 `GROUP BY` / 聚集 / 多表连接 / `DISTINCT` 的视图**不可更新**。对视图的更新必须能唯一映射回基本表。

<a id="nb-14"></a>

### 题 3.14（SQL·视图）统计各零件供应总数（2024-2025 期末）
**【题目】** 创建名为 mu 的视图，统计各种零件供应总数量，结果包括零件号、供应总数。
**【答案】**
```sql
CREATE VIEW mu AS
SELECT   pno, SUM(qty) AS total_qty
FROM     SP
GROUP BY pno;
```
**【解析】** 单表分组聚集视图，含 GROUP BY，因此**不可更新**（仅用于查询）。

---

## 五、本章关联考点速记
- SQL 分组 HAVING → 第 9 章优化（尽早 σ/投影）
- 外码/约束 → 第 5 章完整性
- NULL 处理 → 贯穿所有查询（尤其第 6、10、11 章的判分）
- 模糊查询前导通配符 → 第 9 章索引失效
