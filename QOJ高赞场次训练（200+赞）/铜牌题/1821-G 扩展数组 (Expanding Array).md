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

## 题解

### 核心思路

由于每次操作只能在两个相邻元素之间插入新元素，原数组中任意一对相邻元素 $(a_i, a_{i+1})$ 之间产生的新元素，永远无法越过 $a_i$ 或 $a_{i+1}$ 去与另一侧的元素进行运算。因此，整个数组能产生的不同值集合，就是每一对初始相邻元素 $(a_i, a_{i+1})$ 各自能产生的值集合的并集。

考虑任意一对相邻元素 $(x, y)$。将二进制的每一位按 $(x, y)$ 的取值分为 4 类：
- $A = x \mathbin{\&} y$（均为 $1$ 的位）
- $B = x \mathbin{\&} (\sim y)$（仅 $x$ 为 $1$ 的位）
- $C = (\sim x) \mathbin{\&} y$（仅 $y$ 为 $1$ 的位）
- 均为 $0$ 的位（永远保持为 $0$）

由于按位与、按位或、按位异或都是按位独立进行的，且上述 4 类位内部完全同步，因此 $(x, y)$ 之间能生成的任何数都必然是 $A, B, C$ 这 3 个掩码的某个子集的按位或，最多只有 $2^3 = 8$ 种值：
$$\{0,\ A,\ B,\ C,\ A|B,\ A|C,\ B|C,\ A|B|C\}$$

进一步可以验证这 $8$ 个值**全部都能生成**：
1. 初始有 $x = A|B$ 和 $y = A|C$。
2. 在 $x, y$ 之间插入 $x \oplus y = B|C$，此时得到相邻序列 $x,\ B|C,\ y$。
3. 在 $x$ 和 $B|C$ 之间插入 $x \mathbin{\&} (B|C) = B$；在 $B|C$ 和 $y$ 之间插入 $(B|C) \mathbin{\&} y = C$；在 $x$ 和 $B|C$ 之间也可插入 $x \mid (B|C) = A|B|C$。
4. 此时 $x$ 与 $B$ 相邻，在它们之间插入 $x \oplus B = A$，则 $A$ 与 $B$ 相邻；再在 $A$ 与 $B$ 之间插入 $A \mathbin{\&} B = 0$。

因此，枚举所有 $1 \le i < n$，将 $(a_i, a_{i+1})$ 对应的上述 $8$ 个值全部加入集合去重，集合大小即为答案。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，每对相邻元素产生至多 $8$ 个值，排序去重即可。
- **空间复杂度**：$O(n)$，用于存储所有可能的值。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> a(n);
    for (int i = 0; i < n; ++i) cin >> a[i];

    vector<int> vals;
    vals.reserve(8 * n);
    for (int i = 0; i + 1 < n; ++i) {
        int x = a[i], y = a[i + 1];
        int A = x & y;
        int B = x & (~y);
        int C = (~x) & y;
        vals.push_back(0);
        vals.push_back(A);
        vals.push_back(B);
        vals.push_back(C);
        vals.push_back(A | B);
        vals.push_back(A | C);
        vals.push_back(B | C);
        vals.push_back(A | B | C);
    }

    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    cout << vals.size() << '\n';
    return 0;
}
```


