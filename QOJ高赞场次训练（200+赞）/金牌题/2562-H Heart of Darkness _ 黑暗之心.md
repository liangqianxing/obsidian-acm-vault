---
contest: "4th UCup Extra 1: Xi'an (+721)"
qoj_id: "2562-H"
tier: "gold"
topic: "计数/生成函数/拉格朗日反演/斯特林数"
url: "https://qoj.ac/contest/2562"
status: "todo"
---

# 2562-H. Heart of Darkness / 黑暗之心

- **来源**：4th UCup Extra 1: Xi'an (+721)（[QOJ 原题场次](https://qoj.ac/contest/2562)）
- **分级**：🥇 金牌题
- **核心考点**：计数/生成函数/拉格朗日反演/斯特林数

---

- **时间限制**：3 秒
- **内存限制**：512 MB

### 题意

对于一棵树 $T$，定义 $v(T)$ 为将 $T$ 的顶点染成黑色或白色的方案数，且染色方案需满足以下两个条件：

- 对于树 $T$ 中任意两个黑色顶点 $u, v$，从 $u$ 到 $v$ 的简单路径上的所有顶点都是黑色的；
- 至少存在 $k$ 条无向边 $(u, v)$ 满足 $u$ 和 $v$ 的颜色不同。

请你计算所有 $n$ 个顶点的有标号无根树 $T$ 的 $v(T)$ 之和，结果对 $998244353$ 取模。

### 输入格式

仅一行，包含两个正整数 $n, k$（$1 \le n \le 10^7$，$1 \le k \le 5000$）。

### 输出格式

输出一个整数，表示答案对 $998244353$ 取模后的结果。

### 样例

#### 输入 1
```text
3 1
```

#### 输出 1
```text
15
```

#### 输入 2
```text
6 2
```

#### 输出 2
```text
17286
```

#### 输入 3
```text
30 9
```

#### 输出 3
```text
434031055
```

#### 输入 4
```text
114514 2520
```

#### 输出 4
```text
136362204
```

### 样例解释

对于第一个样例，只有 $3$ 棵不同的 $3$ 个顶点的有标号无根树，它们都是链，因此具有相同的 $v(T)$。用 $0$ 表示黑色、$1$ 表示白色，共有 $5$ 种合法方案：$(0, 0, 1), (1, 0, 0), (1, 1, 0), (0, 1, 1), (1, 0, 1)$。注意 $(1, 1, 1)$ 和 $(0, 0, 0)$ 不满足第二个条件，而 $(0, 1, 0)$ 不满足第一个条件。

因此答案为 $3 \times 5 = 15$。

---

## 题解

### 核心思路

题目要求：所有黑色顶点构成树上的一个**连通块**（且至少存在 $k$ 条黑白异色边）。
直接正难则反：用“所有合法的黑白染色树方案数（不限制异色边数，但黑点连通且非空/非全黑）”减去“异色边数严格小于 $k$ 的方案数”。

#### 1. 建立生成函数
设 $T(y) = \sum_{m \ge 1} \frac{m^{m-1}}{m!} y^m$ 为有标号有根树的 EGF，满足 $T(y) = y e^{T(y)}$。
考虑异色边数**恰好为 $j$** 的方案数：
- 枚举黑点个数 $i$（$1 \le i \le n$），这 $i$ 个黑点构成一棵有标号无根树，方案数为 $i^{i-2}$；
- 剩余 $n - i$ 个白点构成一个有标号有根树森林，每棵白树通过一条异色边连向某个黑点（有 $i$ 种选择），共 $j$ 条异色边，对应的 EGF 为 $\frac{(i T(y))^j}{j!}$。

因此，异色边数严格小于 $k$ 的总方案数为
$$S_k = n![y^n] \sum_{j=0}^{k-1} \frac{T(y)^j}{j!} \sum_{i=1}^{\infty} \frac{i^{i-2+j}}{i!} y^i$$
特别地，不限制异色边数（$k \to \infty$）时，总方案数为
$$S_\infty = n![y^n] \sum_{i=1}^{\infty} \frac{i^{i-2}}{i!} \big(y e^{T(y)}\big)^i = n![y^n] \sum_{i=1}^{\infty} \frac{i^{i-2}}{i!} T(y)^i$$
而最终答案即为 $S_\infty - S_k$（注意全白方案有 $0$ 条异色边，若在 $S_\infty$ 与 $S_k$ 中均不计 $i = 0$ 则相互抵消）。

#### 2. 另类拉格朗日反演与第二类斯特林数
因为 $T(y) = y e^{T(y)}$，令 $x = T(y)$，则 $y = x e^{-x}$。利用另类拉格朗日反演：
$$[y^n] G(T(y)) = [x^n] e^{nx}(1 - x) G(x)$$
将其应用于 $S_k$，得
$$S_k = n![x^n] e^{nx}(1 - x) \underbrace{\sum_{j=0}^{k-1} \frac{x^j}{j!} \sum_{i=1}^{\infty} \frac{i^{i-2+j}}{i!} (x e^{-x})^i}_{A(x)}$$
设 $A(x) = \sum_{m \ge 1} a_m x^m$。
- 当 $1 \le m \le k$ 时，对 $x^m$ 贡献的 $j$ 覆盖了所有 $0 \le j \le m - 1$，恰好还原为 $a_m = \frac{m^{m-2}}{m!}$；
- 当 $m > k$ 时，展开 $[x^{m-j}](x e^{-x})^i = \frac{(-1)^{m-j-i}}{(m-j-i)!}$，可得
$$a_m = \sum_{j=0}^{k-1} \frac{1}{j!} \sum_{i=1}^{m-j} \frac{i^{m-2}}{i!} \frac{(-1)^{m-j-i}}{(m-j-i)!} = \sum_{j=0}^{k-1} \frac{1}{j!} \begin{Bmatrix} m - 2 \\ m - j \end{Bmatrix}$$

#### 3. 有理分式化简与 $O(n)$ 整式递推
由第二类斯特林数对角线的多项式性质，$\begin{Bmatrix} m - 2 \\ m - j \end{Bmatrix}$ 是关于 $m$ 的不超过 $2(j - 2)$ 次多项式（$j \ge 2$）。因此当 $m > k$ 时，$a_m$ 是关于 $m$ 的不超过 $2k - 2$ 次的多项式！
这意味着幂级数 $A(x)$ 是一个分母为 $(1 - x)^{2k - 1}$ 的有理分式：
$$A(x) = \frac{P(x)}{(1 - x)^{2k - 1}}$$
其中 $\deg P \le 2k$。我们只需在 $O(k^2)$ 时间内算出 $a_1, a_2, \dots, a_{2k}$（用第二类斯特林数递推即可），再将 $A(x) \bmod x^{2k+1}$ 与 $(1 - x)^{2k - 1}$ 做一次 $O(k^2)$ 乘法（或 NTT），即可求出多项式 $P(x)$，并令 $Q(x) = (1 - x) P(x)$。

最后计算
$$S_k = n![x^n] \frac{e^{nx}}{(1 - x)^{2k - 1}} Q(x)$$
设 $F(x) = \frac{e^{nx}}{(1 - x)^d} = \sum_{t \ge 0} f_t x^t$（其中 $d = 2k - 1$）。对 $F(x)$ 求导得
$$(1 - x) F'(x) = \big(n(1 - x) + d\big) F(x)$$
提取 $[x^t]$ 系数即可得到 $O(1)$ 转移的整式递推：
$$(t + 1) f_{t+1} = (t + n + d) f_t - n f_{t-1}$$
由此可在 $O(n)$ 时间内求出 $f_0, f_1, \dots, f_n$，再与 $Q(x)$ 对应项相乘求和即得 $S_k$。对于 $S_\infty$，由 $S_\infty = n![x^n] e^{nx}(1 - x) \sum_{i \ge 1} \frac{i^{i-2}}{i!} x^i$，也可直接在 $O(n)$ 时间内求出（事实上 $S_\infty$ 也可化简为 $\sum_{i=1}^n \binom{n}{i} i^{i-2} n^{n-i-1} \cdot i$ 的经典形式，或直接按展开式线性计算）。

### 复杂度分析
- **时间复杂度**：$O(n + k^2)$，预处理斯特林数与 $P(x)$ 为 $O(k^2)$，整式递推求 $[x^n]$ 为 $O(n)$。
- **空间复杂度**：$O(n + k)$（滚动数组计算斯特林数与整式递推）。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;

long long qpow(long long a, long long b) {
    long long r = 1;
    a %= MOD;
    while (b > 0) {
        if (b & 1) r = r * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }
    return r;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, k;
    cin >> n >> k;
    if (k >= n) {
        cout << 0 << '\n';
        return 0;
    }

    int N = max(n, 2 * k + 5);
    vector<int> fac(N + 1), inv(N + 1);
    fac[0] = 1;
    for (int i = 1; i <= N; i++) fac[i] = 1LL * fac[i - 1] * i % MOD;
    inv[N] = qpow(fac[N], MOD - 2);
    for (int i = N; i >= 1; i--) inv[i - 1] = 1LL * inv[i] * i % MOD;

    auto C = [&](int a, int b) -> long long {
        if (b < 0 || b > a) return 0;
        return 1LL * fac[a] * inv[b] % MOD * inv[a - b] % MOD;
    };

    // 1. Compute S_inf = n! [x^n] e^{nx} (1 - x) \sum_{i>=1} i^{i-2}/i! x^i
    // Note: [x^{n-i}] e^{nx}(1-x) = n^{n-i}/(n-i)! - n^{n-i-1}/(n-i-1)!
    long long S_inf = 0;
    long long pw_n = 1; // n^t
    for (int i = n; i >= 1; i--) {
        int t = n - i;
        long long coef = pw_n * inv[t] % MOD;
        if (t >= 1) {
            long long prev_pw = pw_n * qpow(n, MOD - 2) % MOD;
            coef = (coef - prev_pw * inv[t - 1] % MOD + MOD) % MOD;
        }
        long long term = (i == 1 ? 1 : qpow(i, i - 2)) * inv[i] % MOD;
        S_inf = (S_inf + term * coef) % MOD;
        pw_n = pw_n * n % MOD;
    }
    S_inf = S_inf * fac[n] % MOD;

    // 2. Compute a[1..2k]
    int M = 2 * k;
    vector<int> a(M + 1, 0);
    for (int m = 1; m <= min(k, M); m++) {
        long long p = (m == 1 ? 1 : qpow(m, m - 2));
        a[m] = p * inv[m] % MOD;
    }
    // Stirling numbers of the second kind: S(r, c) for r - c < k
    // Let dp[r][d] = S(r, r - d), 0 <= d < k
    if (M > k) {
        vector<int> dp(k, 0), ndp(k, 0);
        dp[0] = 1; // r = 0: S(0, 0) = 1
        for (int r = 1; r <= M - 2; r++) {
            ndp[0] = 1; // S(r, r) = 1
            for (int d = 1; d < k; d++) {
                // S(r, r-d) = (r-d) * S(r-1, r-d) + S(r-1, r-d-1)
                //           = (r-d) * dp[d-1] + dp[d]
                long long val = dp[d];
                if (r - d >= 0) val = (val + 1LL * (r - d) * dp[d - 1]) % MOD;
                ndp[d] = val;
            }
            dp.swap(ndp);
            int m = r + 2;
            if (m > k && m <= M) {
                long long sum = 0;
                // a[m] = sum_{j=2}^{k-1} 1/j! * S(m-2, m-j)
                // Let d = j - 2 => S(r, r - d) = dp[d]
                for (int j = 2; j < k; j++) {
                    sum = (sum + 1LL * inv[j] * dp[j - 2]) % MOD;
                }
                a[m] = sum;
            }
        }
    }

    // 3. Q(x) = (1 - x) * P(x) = A(x) * (1 - x)^{2k - 2} mod x^{2k + 1}
    // Actually S_k = n! [x^n] e^{nx} / (1 - x)^{2k - 2} * (A(x) * (1 - x)^{2k - 1})
    // Wait: (1 - x) * A(x) = P(x) / (1 - x)^{2k - 2}
    // Handle k = 1 separately: d = 2k - 2 = 0
    int deg = 2 * k - 1; // degree of (1-x)^{2k-1}
    vector<int> P(M + 1, 0);
    for (int i = 0; i <= M; i++) {
        long long s = 0;
        for (int j = 0; j <= min(i, deg); j++) {
            long long c = C(deg, j);
            if (j & 1) c = (MOD - c) % MOD;
            s = (s + c * a[i - j]) % MOD;
        }
        P[i] = s;
    }

    // F(x) = e^{nx} / (1 - x)^{2k - 2}
    int d = 2 * k - 2;
    vector<int> f(n + 1, 0);
    f[0] = 1;
    if (d == 0) {
        long long pwn = 1;
        for (int t = 1; t <= n; t++) {
            pwn = pwn * n % MOD;
            f[t] = pwn * inv[t] % MOD;
        }
    } else {
        // (t + 1) f[t + 1] = (t + n + d) f[t] - n f[t - 1]
        for (int t = 0; t < n; t++) {
            long long rhs = 1LL * (t + n + d) * f[t] % MOD;
            if (t > 0) rhs = (rhs - 1LL * n * f[t - 1] % MOD + MOD) % MOD;
            long long inv_t1 = 1LL * inv[t + 1] * fac[t] % MOD;
            f[t + 1] = rhs * inv_t1 % MOD;
        }
    }

    long long S_k = 0;
    for (int i = 0; i <= min(M, n); i++) {
        S_k = (S_k + 1LL * P[i] * f[n - i]) % MOD;
    }
    S_k = S_k * fac[n] % MOD;

    long long ans = (S_inf - S_k + MOD) % MOD;
    cout << ans << '\n';
    return 0;
}
```
