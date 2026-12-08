---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-C"
tier: "iron"
topic: "数学/不变量"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-C. 相邻加法（Adjacent Add）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🪨 铁牌题（签到）
- **核心考点**：数学/不变量

---

- **时间限制**：1 秒
- **内存限制**：1024 MB

### 题意

小青鱼有一个长度为 $n$ 的整数序列 $a_1, a_2, \dots, a_n$。

给定一个整数 $k \ge 2$，小青鱼可以进行任意次（包括零次）如下操作：

- 首先，选择一个整数 $i$ 满足 $1 \le i \le n - 1$，并选择一个整数 $x$（$x$ 可以为负数）。
- 然后，将 $a_i$ 加上 $x$，将 $a_{i+1}$ 加上 $k \cdot x$。

小青鱼想知道，经过若干次操作后，能否使序列 $a$ 中的所有元素都相等。

### 输入格式

每个测试文件包含多组测试数据。第一行包含一个整数 $T$（$T \ge 1$），表示测试数据组数。对于每组测试数据：

第一行包含两个整数 $n$ 和 $k$（$n \ge 2$，$2 \le k \le 10^9$）。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$（$0 \le a_i \le 10^9$）。

保证所有测试数据中 $n$ 的总和不超过 $5 \times 10^5$。

### 输出格式

对于每组测试数据，如果能够使所有元素相等，输出一行 `Yes`，否则输出 `No`。

### 样例

#### 样例输入
```
3
3 2
9 4 2
2 4
4 7
5 3
40 63 64 96 1
```

#### 样例输出
```
Yes
Yes
No
```

### 样例解释

对于第一组测试数据，可以通过如下操作使所有元素相等：
- 选择 $i = 2, x = 4$，将 $a_2$ 加 $4$，$a_3$ 加 $8$，数组变为 $a = (9, 8, 10)$。
- 选择 $i = 1, x = 1$，将 $a_1$ 加 $1$，$a_2$ 加 $2$，数组变为 $a = (10, 10, 10)$。

对于第二组测试数据，可以通过如下操作使所有元素相等：
- 选择 $i = 1, x = -1$，将 $a_1$ 加 $-1$，$a_2$ 加 $-4$，数组变为 $a = (3, 3)$。

---

## 题解

### 核心思路

考虑寻找操作的不变量。每次操作将 $a_i$ 加上 $x$、$a_{i+1}$ 加上 $kx$，若给位置 $i$ 赋予权值 $(-k)^{n-i}$，则：
$$x \cdot (-k)^{n-i} + kx \cdot (-k)^{n-i-1} = 0$$
因此，加权和
$$S = \sum_{i=1}^{n} a_i (-k)^{n-i}$$
是操作的不变量。

假设最终所有元素都变为整数 $v$，则必然满足：
$$\sum_{i=1}^{n} (a_i - v)(-k)^{n-i} = 0 \iff S = v \cdot P$$
其中 $P = \sum_{i=0}^{n-1} (-k)^i$。

另一方面，这一条件也是**充分**的：若存在整数 $v$ 使得 $\sum_{i=1}^n (a_i - v)(-k)^{n-i} = 0$，我们可以从左到右依次确定每步操作量 $x_1 = v - a_1$，$x_2 = v - (a_2 + k x_1)$，……，$x_{n-1} = v - (a_{n-1} + k x_{n-2})$，将前 $n-1$ 个数依次调整为 $v$；由于不变量相等，最后一个数 $a_n$ 也会自动变为 $v$。

由于 $n$ 可达 $5 \times 10^5$、$k$ 可达 $10^9$，无法直接计算高精度整数 $S$ 与 $P$。但我们可以利用 $k \ge 2$ 的收敛性质：
1. **估算候选值 $v$**：将分子 $S$ 和分母 $P$ 同时除以 $(-k)^{n-1}$，得到：
   $$v = \frac{\sum_{i=1}^{n} a_i (-k)^{-(i-1)}}{\sum_{i=1}^{n} (-k)^{-(i-1)}}$$
   因为 $k \ge 2$ 且 $0 \le a_i \le 10^9$，截断到前 $\min(n, 70)$ 项时，截断误差远小于 $10^{-6}$。用 `long double` 计算出近似商 $v_0 = \operatorname{round}(\text{num}/\text{den})$，真实的整数解 $v$（若存在）必在 $\{v_0 - 1, v_0, v_0 + 1\}$ 中。
2. **精确验证 $v$**：令 $b_i = a_i - v$，需判断 $\sum_{i=1}^{n} b_i (-k)^{n-i} = 0$ 是否成立。
   从左到右维护余数 $r_0 = 0$，$r_i = b_i - k \cdot r_{i-1}$，容易归纳得到 $r_i (-k)^{n-i} + \sum_{j=i+1}^{n} b_j (-k)^{n-j} = \sum_{j=1}^{n} b_j (-k)^{n-j}$。
   由于 $|b_j| \le 4 \times 10^9$ 且 $k \ge 2$，后面所有项的贡献绝对值之和严格小于 $4 \times 10^9 \cdot k^{n-i}$。因此只要中途出现 $|r_i| > 4 \times 10^9$，后续不可能再归零，可直接判定该 $v$ 非法（同时避免了溢出）；若全程未越界且最终 $r_n = 0$，则该 $v$ 合法。

### 复杂度分析
- **时间复杂度**：$O(n)$，估算 $v$ 仅需前至多 $70$ 项，验证每个候选 $v$ 为线性扫描。
- **空间复杂度**：$O(n)$，用于存储序列 $a$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

void solve() {
    int n;
    ll k;
    cin >> n >> k;
    vector<ll> a(n);
    for (int i = 0; i < n; i++) cin >> a[i];

    // 取前 min(n, 70) 项用 long double 估算 v = S / P
    int lim = min(n, 70);
    long double num = 0.0L, den = 0.0L, pw = 1.0L;
    for (int i = 0; i < lim; i++) {
        num += (long double)a[i] * pw;
        den += pw;
        pw /= (long double)(-k);
    }
    ll v0 = llround(num / den);

    auto check = [&](ll v) -> bool {
        ll r = 0;
        const ll LIMIT = 4000000000LL;
        for (int i = 0; i < n; i++) {
            if (llabs(r) > LIMIT) return false;
            __int128 nr = (__int128)(a[i] - v) - (__int128)k * r;
            if (nr > LIMIT || nr < -LIMIT) return false;
            r = (ll)nr;
        }
        return r == 0;
    };

    for (ll v = v0 - 1; v <= v0 + 1; v++) {
        if (check(v)) {
            cout << "Yes\n";
            return;
        }
    }
    cout << "No\n";
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin >> T;
    while (T--) solve();
    return 0;
}
```


