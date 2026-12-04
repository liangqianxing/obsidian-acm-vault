---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-A"
tier: "silver"
topic: "线段树/数学计数"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-A. Average of Averages（平均值的平均值）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥈 银牌题
- **核心考点**：线段树/数学计数

---

**时间限制**：1s

### 题意

平均值的平均值并不总是等于平均值。

VegiCat 刚刚学习了线段树，想用它来练习。对于一个正整数 $n$，他考虑序列 $a_i = i$（$1 \le i \le n$）。他决定建一棵线段树来回答该序列上的区间平均值查询。

在 VegiCat 的线段树中，每个节点对应一个区间 $[l, r]$，并存储一个值 $v_{l, r}$，VegiCat 希望它代表该区间的平均值。根节点对应整个区间 $[1, n]$。

然而，VegiCat 错误地认为，父区间的平均值总是等于其两个子节点中存储值的平均值。因此，他将两个子节点中存储的值相加再除以 $2$。

VegiCat 首先调用 $\text{Build}(1, n)$ 构造线段树。线段树建好后，他通过调用 $\text{Query}(1, n, L, R)$ 来回答区间 $[L, R]$ 的查询。这两个递归过程如算法 1 所示：

```text
Algorithm 1 Build and Query
1: procedure Build(l, r)
2:     if l = r then
3:         v_{l,l} <- a_l
4:         return
5:     end if
6:     m <- floor((l + r) / 2)
7:     Build(l, m)
8:     Build(m + 1, r)
9:     v_{l,r} <- (v_{l,m} + v_{m+1,r}) / 2
10: end procedure

11: procedure Query(l, r, L, R)
12:     if L <= l and r <= R then
13:         return v_{l,r}
14:     end if
15:     m <- floor((l + r) / 2)
16:     if R <= m then
17:         return Query(l, m, L, R)
18:     else if L > m then
19:         return Query(m + 1, r, L, R)
20:     end if
21:     x <- Query(l, m, L, R)
22:     y <- Query(m + 1, r, L, R)
23:     return (x + y) / 2
24: end procedure
```

尽管 VegiCat 的算法在一般情况下是错误的，但对于某些区间，它仍能返回正确的平均值。请你统计这样的区间数量。

对于一个区间 $[L, R]$，其真实的平均值为
$$\frac{\sum_{i=L}^{R} a_i}{R - L + 1}$$

更准确地说，请你统计满足 $1 \le L \le R \le n$ 且
$$\text{Query}(1, n, L, R) = \frac{\sum_{i=L}^{R} a_i}{R - L + 1}$$
的数对 $(L, R)$ 的个数。

所有平均值均按精确有理数计算，不进行舍入或截断。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

接下来的 $T$ 行，每行包含一个整数 $n$（$1 \le n \le 10^6$），表示序列的长度。

保证所有测试用例中 $n$ 的总和不超过 $2 \cdot 10^6$。

### 输出格式

对于每个测试用例，输出一个整数——VegiCat 的查询过程能精确返回真实平均值的区间 $[L, R]$ 的数量。

### 样例

**Sample Input 1**
```
3
1
5
14
```

**Sample Output 1**
```
1
10
35
```

### 样例解释

对于第二个测试用例，$n = 5$，共有 $10$ 个合法区间：
$$[1, 1], [1, 2], [2, 2], [2, 3], [2, 5], [3, 3], [3, 4], [4, 4], [4, 5], [5, 5]$$

例如，查询 $[2, 5]$ 返回
$$\frac{\frac{2+3}{2} + \frac{4+5}{2}}{2} = \frac{7}{2}$$
这恰好等于 $2, 3, 4, 5$ 的真实平均值，因此 $[2, 5]$ 被计入。

相反，查询 $[1, 5]$ 返回
$$\frac{\frac{\frac{1+2}{2} + 3}{2} + \frac{4+5}{2}}{2} = \frac{27}{8}$$
而其真实平均值为 $3$，因此 $[1, 5]$ 不被计入。

---

