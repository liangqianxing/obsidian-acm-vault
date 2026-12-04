---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-C"
tier: "bronze"
topic: "笛卡尔树/数据结构"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-C. Roman Numerals（罗马数字）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥉 铜牌题
- **核心考点**：笛卡尔树/数据结构

---

- **时间限制**：2 秒
- **内存限制**：1024 MiB

### 题意

考虑如下对罗马数字的推广。共有 $m$ 种数字（原文此处笔误写为 $n$），每种数字都有各自的优先级和数值。在本题中，我们用由大小写英文字母组成的字符串来表示这些数字。记第 $i$ 种罗马数字的优先级、数值和字符串表示分别为 $p_i, v_i, d_i$。

一个罗马数字表示的数是由若干罗马数字组成的序列。序列 $d_1 \dots d_k$ 的数值按如下方式递归计算：首先，选择一个具有最高优先级的数字所在的位置 $i$；如果有多个数字同为最高优先级，则选择其中位置 $i$ **最小**的那一个。然后：
$$\text{value}(d_1 \dots d_k) = v_i - \text{value}(d_1 \dots d_{i-1}) + \text{value}(d_{i+1} \dots d_k)$$
其中 $v_i$ 是 $d_i$ 的数值。约定空序列的数值为 $0$。

例如，考虑三元组 $(p_i, v_i, d_i)$：$(1, 1, \texttt{I})$、$(2, 5, \texttt{V})$、$(3, 10, \texttt{X})$。它们给常见的罗马数字赋予了常规的数值，例如 $\text{value}(\texttt{II}) = 2$，$\text{value}(\texttt{IX}) = 9$，$\text{value}(\texttt{XIV}) = 14$。不过，这种表示法不再唯一：$\text{value}(\texttt{IXI}) = \text{value}(\texttt{IIIIIXV}) = \text{value}(\texttt{X}) = 10$。

给定一个长度为 $n$ 的罗马数字序列 $s_1 \dots s_n$，以及 $q$ 个独立的询问 $(\ell, r)$。对于每个询问，计算子数组 $s_\ell \dots s_r$ 的数值。

### 输入格式

第一行包含三个整数 $m, n, q$（$1 \le m \le 10^5$，$1 \le n, q \le 3 \cdot 10^5$），分别表示罗马数字的种类数、给定序列的长度和询问次数。

接下来 $m$ 行，第 $i$ 行包含两个整数 $p_i, v_i$（$1 \le p_i \le m$，$1 \le v_i \le 10^9$），后跟一个由大小写英文字母组成的字符串 $d_i$（$1 \le |d_i| \le 7$），分别表示第 $i$ 种罗马数字的优先级、数值和字符串表示。保证所有 $d_i$ 互不相同。

接下来一行包含 $n$ 个由空格分隔的罗马数字字符串 $s_1 \dots s_n$。

接下来 $q$ 行，每行包含两个整数 $\ell, r$（$1 \le \ell \le r \le n$）。

### 输出格式

对于每个询问，输出一行一个整数，表示子数组 $s_\ell \dots s_r$ 的数值。

### 样例

#### 样例输入 1
```text
3 5 3
1 1 I
2 5 V
3 10 X
I X I V X
1 2
1 3
3 5
```

#### 样例输出 1
```text
9
10
6
```

#### 样例输入 2
```text
3 6 1
1 6 six
1 16 sixteen
1 60 sixty
six sixty six sixteen six sixteen
1 6
```

#### 样例输出 2
```text
110
```

---

