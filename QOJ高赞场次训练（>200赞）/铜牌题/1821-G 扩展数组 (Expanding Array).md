---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-G"
tier: "bronze"
topic: "位运算/结论"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-G. 扩展数组 (Expanding Array)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥉 铜牌题
- **核心考点**：位运算/结论

---

- **时间限制**：2 seconds
- **内存限制**：1024 megabytes

### 题目描述

给定一个长度为 $n$ 的整数数组 $a_1, a_2, \dots, a_n$，你可以对该数组执行任意次操作。

在每次操作中，你可以选择两个相邻的元素 $a_i$ 和 $a_{i+1}$（$1 \le i < n$，其中 $n$ 为当前数组长度），并在它们之间插入以下三个值之一：$a_i \mathbin{\mathrm{and}} a_{i+1}$、$a_i \mathbin{\mathrm{or}} a_{i+1}$ 或 $a_i \oplus a_{i+1}$。你的任务是求出在执行任意次操作后，数组中最多能包含多少个不同的值。

注：$x \mathbin{\mathrm{and}} y$ 表示 $x$ 和 $y$ 的按位与，$x \mathbin{\mathrm{or}} y$ 表示 $x$ 和 $y$ 的按位或，$x \oplus y$ 表示 $x$ 和 $y$ 的按位异或。

### 输入格式

第一行包含一个整数 $n$（$2 \le n \le 10^5$），表示数组的长度。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$0 \le a_i \le 10^9$），表示数组中的元素。

### 输出格式

输出一个整数，表示执行任意次操作后数组中最多能得到的不同值的数量。

### 样例

**输入 1**
```
2
2 3
```

**输出 1**
```
4
```

**输入 2**
```
2
3 4
```

**输出 2**
```
4
```

---

