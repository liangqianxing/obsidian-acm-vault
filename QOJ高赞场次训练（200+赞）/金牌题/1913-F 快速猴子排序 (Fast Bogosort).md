---
contest: "3rd UCup S29: Metropolis (+208)"
qoj_id: "1913-F"
tier: "gold"
topic: "期望 DP / 生成函数 / 多项式求逆 / CDQ 分治 NTT"
url: "https://qoj.ac/contest/1913"
status: "todo"
---

# 1913-F. 快速猴子排序 (Fast Bogosort)

- **来源**：3rd UCup S29: Metropolis (+208)（[QOJ 原题场次](https://qoj.ac/contest/1913)）
- **分级**：🥇 金牌题
- **核心考点**：期望 DP / 生成函数 / 多项式求逆 / CDQ 分治 NTT

---

- **输入文件**：标准输入
- **输出文件**：标准输出
- **时间限制**：3 秒
- **内存限制**：1024 MB

### 题意

你听说过猴子排序（Bogosort）吗？Bogosort 是一种非常有趣的随机排序算法，它可以在最佳时间复杂度 $O(n)$ 内对一个包含 $n$ 个元素的数组进行排序。该算法描述如下：
- 等概率随机打乱整个数组；
- 检查数组是否已经有序。

是的，读完上面的算法后，你会意识到 Bogosort 的期望时间复杂度实际上是 $O(n \cdot n!)$！

Bogosort 如此迷人，但运行得实在太慢，这非常遗憾。因此，让我们用以下算法——**快速猴子排序（Fast Bogosort）**来优化它，用于对一个 $1$ 到 $n$ 的排列进行排序：
- 如果数组已经有序，则停止；
- 否则，将数组划分为尽可能多的段，使得每一段对应区间 $[l_i, r_i]$，且恰好包含数字 $[l_i, r_i]$ 的一个排列。注意，这些段必须互不重叠，且它们的并集必须是整个区间 $[1, n]$；
- 对于划分出的每一段 $[l, r]$，如果 $l < r$，则调用 `shuffle(l, r)` 将该段内的数字等概率随机打乱。

如果我们只关心调用 `shuffle(l, r)` 的次数，显然原始 Bogosort 的期望调用次数为 $n!$。现在给定一个 $1$ 到 $n$ 的排列，请你计算 Fast Bogosort 调用 `shuffle(l, r)` 的期望次数。

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 10^5$），表示数组的长度。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$，表示数组的内容。保证 $a_1, a_2, \dots, a_n$ 是 $1 \sim n$ 的一个排列。

### 输出格式

输出 Fast Bogosort 调用 `shuffle(l, r)` 的期望次数。可以证明，该期望值总是一个有理数。此外，在本题的约束下，还可以证明当该值表示为最简分数 $\frac{P}{Q}$ 时，满足 $Q \not\equiv 0 \pmod{998244353}$。因此存在唯一的整数 $R$（$0 \le R < 998244353$）使得 $R \times Q \equiv P \pmod{998244353}$。请输出这个 $R$。

### 样例

#### 样例输入 1
```
5
2 1 5 3 4
```

#### 样例输出 1
```
332748123
```

#### 样例输入 2
```
10
4 2 3 1 6 5 9 7 10 8
```

#### 样例输出 2
```
453747445
```

---

## 题解

### 核心思路

首先观察算法的独立性：一旦排列被划分为若干个极小连续段 $[l_i, r_i]$（满足区间内恰好包含 $\{l_i, \dots, r_i\}$ 的排列），之后每一段内部的 `shuffle` 操作互不干扰，可以完全独立地递归执行，直到所有段长度都变为 $1$。

因此，设 $f(n)$ 表示对一个**长度为 $n$ 的不可再分段**（即即将执行 `shuffle(1, n)` 的长度为 $n$ 的段）排序所需的期望 `shuffle` 总次数。显然 $f(1) = 0$。对于给定的初始排列 $a_1, \dots, a_n$，只需贪心找出所有前缀最大值等于当前下标的位置（$\max_{1 \le i \le r} a_i = r$）作为切分点，将初始排列划分为若干段长度 $c_1, c_2, \dots, c_k$，答案即为 $\sum_{i=1}^k f(c_i)$。

接下来求 $f(n)$（$n \ge 2$）：
1. **不可分解排列计数 $g(n)$**：
   称一个长度为 $n$ 的排列是**不可分解（indecomposable）**的，当且仅当不存在 $1 \le k < n$ 使得前 $k$ 个元素恰好是 $1 \sim k$ 的排列。
   任意一个排列都可以唯一地分解为若干个不可分解排列的拼接。设 $A(x) = \sum_{n \ge 1} n! x^n$，$G(x) = \sum_{n \ge 1} g(n) x^n$，则有：
   $$1 + A(x) = \frac{1}{1 - G(x)} \implies G(x) = 1 - \frac{1}{1 + A(x)}$$
   通过**多项式求逆（NTT）**可在 $O(n \log n)$ 时间内求出所有 $g(1), \dots, g(n)$。

2. **推导 $f(n)$ 的递推式**：
   对长度为 $n \ge 2$ 的段执行一次 `shuffle(1, n)` 后，等概率得到 $n!$ 种排列之一，随后再按极小不可分解段切分并递归。
   由期望的线性性，在所有 $n!$ 种排列中，枚举一个长度为 $c$ 的极小不可分解段出现在区间 $[l, l+c-1]$（$1 \le l \le n - c + 1$）：
   - 左侧 $l-1$ 个位置为 $1 \sim l-1$ 的任意排列，有 $(l-1)!$ 种；
   - 中间长度为 $c$ 的段为不可分解排列，有 $g(c)$ 种；
   - 右侧 $n-l-c+1$ 个位置为剩余数的任意排列，有 $(n-l-c+1)!$ 种。

   令 $h(k) = \sum_{i=0}^{k} i! (k-i)!$（可通过一次 NTT 卷积 $\left(\sum i! x^i\right)^2$ 预处理），则：
   $$f(n) = 1 + \frac{1}{n!} \sum_{c=1}^{n} g(c) f(c) h(n - c)$$
   由于 $h(0) = 1$，将右侧 $c = n$ 的项移至左侧整理得：
   $$\bigl(n! - g(n)\bigr) f(n) = n! + \sum_{c=1}^{n-1} g(c) f(c) h(n - c)$$
   这是一个标准的**半在线卷积**形式，直接使用 **CDQ 分治 + NTT** 即可在 $O(n \log^2 n)$ 时间内递推出所有 $f(1), \dots, f(n)$。

### 复杂度分析
- **时间复杂度**：多项式求逆与预处理 $h$ 耗时 $O(n \log n)$，CDQ 分治 NTT 求 $f$ 耗时 $O(n \log^2 n)$，总时间复杂度 $O(n \log^2 n)$。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int MOD = 998244353;
const int G = 3;

ll qpow(ll a, ll b) {
    ll r = 1;
    for (; b; b >>= 1, a = a * a % MOD)
        if (b & 1) r = r * a % MOD;
    return r;
}

void ntt(vector<int>& a, bool inv) {
    int n = a.size();
    for (int i = 1, j = 0; i < n; ++i) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    for (int len = 2; len <= n; len <<= 1) {
        ll wlen = qpow(G, (MOD - 1) / len);
        if (inv) wlen = qpow(wlen, MOD - 2);
        for (int i = 0; i < n; i += len) {
            ll w = 1;
            for (int j = 0; j < len / 2; ++j) {
                int u = a[i + j];
                int v = (ll)a[i + j + len / 2] * w % MOD;
                a[i + j] = u + v < MOD ? u + v : u + v - MOD;
                a[i + j + len / 2] = u - v >= 0 ? u - v : u - v + MOD;
                w = w * wlen % MOD;
            }
        }
    }
    if (inv) {
        ll inv_n = qpow(n, MOD - 2);
        for (int& x : a) x = x * inv_n % MOD;
    }
}

vector<int> poly_mul(const vector<int>& a, const vector<int>& b) {
    if (a.empty() || b.empty()) return {};
    int sz = 1;
    while (sz < (int)(a.size() + b.size() - 1)) sz <<= 1;
    vector<int> fa(a.begin(), a.end()), fb(b.begin(), b.end());
    fa.resize(sz);
    fb.resize(sz);
    ntt(fa, false);
    ntt(fb, false);
    for (int i = 0; i < sz; ++i) fa[i] = (ll)fa[i] * fb[i] % MOD;
    ntt(fa, true);
    fa.resize(a.size() + b.size() - 1);
    return fa;
}

vector<int> poly_inv(const vector<int>& a, int n) {
    vector<int> b = {(int)qpow(a[0], MOD - 2)};
    for (int len = 2; len < (n << 1); len <<= 1) {
        int lim = len << 1;
        vector<int> f(a.begin(), a.begin() + min((int)a.size(), len));
        f.resize(lim);
        b.resize(lim);
        ntt(f, false);
        ntt(b, false);
        for (int i = 0; i < lim; ++i) {
            b[i] = (2 - (ll)f[i] * b[i] % MOD + MOD) % MOD * b[i] % MOD;
        }
        ntt(b, true);
        b.resize(len);
    }
    b.resize(n);
    return b;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;
    vector<int> a(n + 1);
    for (int i = 1; i <= n; ++i) cin >> a[i];

    vector<int> fac(n + 1, 1);
    for (int i = 1; i <= n; ++i) fac[i] = (ll)fac[i - 1] * i % MOD;

    // 1. 求不可分解排列数 g[1..n]: G(x) = 1 - 1 / (1 + sum_{k>=1} k! x^k)
    vector<int> inv_fac_poly = poly_inv(fac, n + 1);
    vector<int> g(n + 1, 0);
    for (int i = 1; i <= n; ++i) g[i] = (MOD - inv_fac_poly[i]) % MOD;

    // 2. 预处理 h[k] = sum_{i=0}^k i! * (k-i)!
    vector<int> h = poly_mul(fac, fac);
    h.resize(n + 1);

    // 3. CDQ 分治 + NTT 求 f[1..n]
    vector<int> f(n + 1, 0), gf(n + 1, 0), sum(n + 1, 0);

    function<void(int, int)> cdq = [&](int l, int r) {
        if (l == r) {
            if (l >= 2) {
                ll num = (fac[l] + sum[l]) % MOD;
                ll den = (fac[l] - g[l] + MOD) % MOD;
                f[l] = num * qpow(den, MOD - 2) % MOD;
                gf[l] = (ll)g[l] * f[l] % MOD;
            }
            return;
        }
        int mid = (l + r) >> 1;
        cdq(l, mid);
        vector<int> A(mid - l + 1), B(r - l + 1);
        for (int i = l; i <= mid; ++i) A[i - l] = gf[i];
        for (int i = 0; i <= r - l; ++i) B[i] = h[i];
        vector<int> C = poly_mul(A, B);
        for (int i = mid + 1; i <= r; ++i) {
            sum[i] += C[i - l];
            if (sum[i] >= MOD) sum[i] -= MOD;
        }
        cdq(mid + 1, r);
    };

    cdq(1, n);

    // 4. 切分初始排列并累加期望
    ll ans = 0;
    int mx = 0, last = 0;
    for (int i = 1; i <= n; ++i) {
        mx = max(mx, a[i]);
        if (mx == i) {
            ans = (ans + f[i - last]) % MOD;
            last = i;
        }
    }
    cout << ans << '\n';
    return 0;
}
```
