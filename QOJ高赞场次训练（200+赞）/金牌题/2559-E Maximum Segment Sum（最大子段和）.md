---
contest: "4th UCup S3: Polar (+210)"
qoj_id: "2559-E"
tier: "gold"
topic: "反射容斥 / 组合计数"
url: "https://qoj.ac/contest/2559"
status: "todo"
---

# 2559-E. Maximum Segment Sum（最大子段和）

- **来源**：4th UCup S3: Polar (+210)（[QOJ 原题场次](https://qoj.ac/contest/2559)）
- **分级**：🥇 金牌题
- **核心考点**：反射容斥 / 组合计数

---

- **时间限制**：1.5 秒
- **内存限制**：1024 MiB

### 题意

计算长度为 $n$、仅由 $-1$ 和 $1$ 组成的序列中，最大子段和恰好为 $k$ 的序列个数。你需要对所有 $k = 0, 1, \dots, n$ 求解，并将答案对 $998\,244\,353$ 取模。注意，空子段（和为 $0$）也计入考虑。

### 输入格式

输入仅包含一个整数 $n$（$1 \le n \le 5 \cdot 10^5$）。

### 输出格式

输出 $n + 1$ 个整数（对 $998\,244\,353$ 取模），依次表示 $k = 0, 1, \dots, n$ 对应的答案。

### 样例

#### 样例输入 1
```text
1
```

#### 样例输出 1
```text
1 1
```

#### 样例输入 2
```text
2
```

#### 样例输出 2
```text
1 2 1
```

#### 样例输入 3
```text
3
```

#### 样例输出 3
```text
1 4 2 1
```

#### 样例输入 4
```text
7
```

#### 样例输出 4
```text
1 33 41 28 14 8 2 1
```

### 样例解释

在第三个样例 $n = 3$ 中，各序列的最大子段和分别为：
- $(-1, -1, -1)$ 的最大子段和为 $0$；
- $(1, -1, -1)$、$(-1, 1, -1)$、$(-1, -1, 1)$ 和 $(1, -1, 1)$ 的最大子段和为 $1$；
- $(1, 1, -1)$ 和 $(-1, 1, 1)$ 的最大子段和为 $2$；
- $(1, 1, 1)$ 的最大子段和为 $3$。

---

## 题解

### 核心思路

将“最大子段和恰好为 $k$”转化为前缀差分：设 $F(k)$ 为最大子段和**不超过 $k$** 的序列个数，则答案为 $ans_k = F(k) - F(k-1)$（约定 $F(-1) = 0$）。

用 Kadane 算法维护以当前位置结尾的最大子段和 $p$（初始 $p = 0$）：
- 遇到 $+1$ 时，$p \leftarrow p + 1$；
- 遇到 $-1$ 时，$p \leftarrow \max(p - 1, 0)$。

最大子段和不超过 $k$ 等价于整个过程中始终满足 $0 \le p \le k$。

直接处理 $\max(p - 1, 0)$ 比较困难，我们通过**对称双射**消除取 $\max$ 操作：
考虑数轴上的整数状态 $x \in [-k-1, k]$，为其赋予映射值：
$$v(x) = \begin{cases} x & (x \ge 0) \\ -x - 1 & (x < 0) \end{cases}$$
从左到右排列，$v(x)$ 依次为 $k, \dots, 2, 1, 0, 0, 1, 2, \dots, k$。
考虑一条从 $x = 0$ 出发、走 $n$ 步（每步 $+1$ 或 $-1$）、且始终满足 $-k-1 \le x \le k$ 的普通随机游走路径：
- 当 $x \ge 0$ 时，走 $+1$ 对应原序列的 $+1$（$v(x)$ 加 $1$）；走 $-1$ 对应原序列的 $-1$（若 $x > 0$ 则 $v(x)$ 减 $1$；若 $x = 0$ 则 $x$ 变为 $-1$，$v(-1) = 0 = \max(0-1, 0)$）。
- 当 $x < 0$ 时，由于对称性，走 $-1$ 对应原序列的 $+1$（$v(x)$ 加 $1$）；走 $+1$ 对应原序列的 $-1$（若 $x < -1$ 则 $v(x)$ 减 $1$；若 $x = -1$ 则 $x$ 变为 $0$，$v(0) = 0 = \max(0-1, 0)$）。

由此建立了严格的一一对应：$F(k)$ 恰好等于从 $0$ 出发、走 $n$ 步、始终不触碰下界 $L = -(k+2)$ 与上界 $R = k+1$ 的格路总数。

设区间宽度 $D = R - L = 2k + 3$。根据经典的双边界反射容斥，从 $0$ 到终点 $y \in [L+1, R-1]$（满足 $y \equiv n \pmod 2$）的合法路径数为：
$$\sum_{j \in \mathbb{Z}} \left( \binom{n}{\frac{n + y + 2jD}{2}} - \binom{n}{\frac{n + 2R - y + 2jD}{2}} \right)$$
对所有 $y \in [L+1, R-1]$ 求和：
- 正项 $z = y + 2jD$ 遍历区间 $[-(k+1) + 2jD,\ k + 2jD]$；
- 负项 $z' = 2R - y + 2jD$ 遍历区间 $[k+2 + 2jD,\ 3k+4 + 2jD]$。

对于任意区间 $[a, b]$，其中满足 $z \equiv n \pmod 2$ 的点对应的组合数下标 $t = \frac{n+z}{2}$ 恰好构成连续整数区间 $\left[\left\lceil \frac{n+a}{2} \right\rceil, \left\lfloor \frac{n+b}{2} \right\rfloor\right]$。预处理 $\binom{n}{t}$ 的前缀和数组，即可 $O(1)$ 计算每个 $j$ 的贡献。对于固定的 $k$，有效 $j$ 的个数为 $O\left(\frac{n}{2k+3}\right)$，由调和级数可知总时间复杂度为 $O(n \log n)$。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$，预处理组合数前缀和为 $O(n)$，对所有 $k = 0 \dots n$ 枚举 $j$ 的总次数为 $\sum_{k=0}^{n} O\left(\frac{n}{2k+3}\right) = O(n \log n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;

long long qpow(long long a, long long b) {
    long long res = 1;
    while (b) {
        if (b & 1) res = res * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }
    return res;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;

    vector<long long> fac(n + 1), invf(n + 1);
    fac[0] = 1;
    for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % MOD;
    invf[n] = qpow(fac[n], MOD - 2);
    for (int i = n; i >= 1; i--) invf[i - 1] = invf[i] * i % MOD;

    // pre[t] = sum_{i=0}^{t} C(n, i)
    vector<long long> pre(n + 1);
    for (int i = 0; i <= n; i++) {
        long long c = fac[n] * invf[i] % MOD * invf[n - i] % MOD;
        pre[i] = ((i ? pre[i - 1] : 0) + c) % MOD;
    }

    auto sum_range = [&](long long a, long long b) -> long long {
        // 计算 z in [a, b] 且 z === n (mod 2) 对应的 t = (n + z) / 2 的 C(n, t) 之和
        long long L = (n + a >= 0) ? (n + a + 1) / 2 : (n + a) / 2;
        long long R = (n + b >= 0) ? (n + b) / 2 : (n + b - 1) / 2;
        L = max(L, 0LL);
        R = min(R, (long long)n);
        if (L > R) return 0;
        long long res = pre[R] - (L > 0 ? pre[L - 1] : 0);
        if (res < 0) res += MOD;
        return res;
    };

    vector<long long> F(n + 1, 0);
    for (int k = 0; k <= n; k++) {
        long long D = 2LL * k + 3;
        long long cur = 0;
        // 正向 j >= 0
        for (long long j = 0; ; j++) {
            long long shift = 2 * j * D;
            long long pL = -(k + 1) + shift, pR = k + shift;
            long long nL = (k + 2) + shift, nR = (3LL * k + 4) + shift;
            if (pL > n) break;
            cur = (cur + sum_range(pL, pR)) % MOD;
            if (nL <= n) cur = (cur - sum_range(nL, nR) + MOD) % MOD;
        }
        // 负向 j < 0
        for (long long j = -1; ; j--) {
            long long shift = 2 * j * D;
            long long pL = -(k + 1) + shift, pR = k + shift;
            long long nL = (k + 2) + shift, nR = (3LL * k + 4) + shift;
            if (nR < -n) break;
            if (pR >= -n) cur = (cur + sum_range(pL, pR)) % MOD;
            cur = (cur - sum_range(nL, nR) + MOD) % MOD;
        }
        F[k] = cur;
    }

    for (int k = 0; k <= n; k++) {
        long long ans = (F[k] - (k ? F[k - 1] : 0) + MOD) % MOD;
        cout << ans << (k == n ? '\n' : ' ');
    }
    return 0;
}
```
