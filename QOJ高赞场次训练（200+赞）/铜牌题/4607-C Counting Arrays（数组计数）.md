---
contest: "5th UCup S5: Chengdu (+238)"
qoj_id: "4607-C"
tier: "bronze"
topic: "动态规划/计数"
url: "https://qoj.ac/contest/4607"
status: "todo"
---

# 4607-C. Counting Arrays（数组计数）

- **来源**：5th UCup S5: Chengdu (+238)（[QOJ 原题场次](https://qoj.ac/contest/4607)）
- **分级**：🥉 铜牌题
- **核心考点**：动态规划/计数

---

**时间限制**：2s

### 题意

VegiCat 给你两个整数 $n$ 和 $m$。考虑满足如下条件的整数数组 $a_1, a_2, \dots, a_n$：
$$a_1 = 0, \qquad 0 \le a_{i+1} - a_i \le 1 \quad (1 \le i < n)$$

令 $s_i = a_1 + a_2 + \dots + a_i$ 为数组 $a$ 的前缀和。VegiCat 还告诉了你 $m$ 个位置上的前缀和，即给出 $m$ 条限制条件：
$$s_{p_j} = v_j \quad (1 \le j \le m)$$

请你计算满足所有限制条件的数组个数，对 $998244353$ 取模。如果没有数组满足所有限制条件，则答案为 $0$。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试用例的数量。接下来是各测试用例的描述。

每个测试用例格式如下：
- 第一行包含两个整数 $n$ 和 $m$（$1 \le n \le 100$，$0 \le m \le n$），分别表示数组的长度和前缀和限制条件的数量。
- 接下来的 $m$ 行中，第 $j$ 行包含两个整数 $p_j$ 和 $v_j$（$1 \le p_j \le n$，$0 \le v_j \le 10^9$），表示一条限制：数组前 $p_j$ 个元素的和必须等于 $v_j$。
- 位置 $p_j$ 按严格递增顺序给出。

### 输出格式

对于每个测试用例，输出一个整数——合法数组的数量对 $998244353$ 取模的结果。

### 样例

**Sample Input 1**
```
6
1 0
3 1
3 1
3 1
2 0
4 1
4 3
5 2
1 0
5 4
5 2
2 0
5 10
```

**Sample Output 1**
```
1
1
2
2
2
0
```

### 样例解释

如果没有前缀和限制，共有恰好 $2^{n-1}$ 个这样的数组，因为 $n-1$ 个相邻差值可以各自独立地取 $0$ 或 $1$。

- 在第二个测试用例中，唯一满足 $s_3 = 1$ 的数组是 $(0, 0, 1)$。
- 在第三个测试用例中，$s_2 = 0$ 强制 $a_2 = 0$，之后 $a_3$ 可以是 $0$ 或 $1$。
- 在第四个测试用例中，合法数组为 $(0, 1, 1, 1)$ 和 $(0, 0, 1, 2)$。
- 在第五个测试用例中，满足 $s_5 = 4$ 的数组为 $(0, 0, 1, 1, 2)$ 和 $(0, 1, 1, 1, 1)$。
- 在第六个测试用例中，$s_2 = 0$ 强制 $a_1 = a_2 = 0$，因此 $s_5 \le 6$，限制 $s_5 = 10$ 不可能满足。

---

## 题解

### 核心思路

由于 $a_1 = 0$ 且 $0 \le a_{i+1} - a_i \le 1$，令差分 $x_i = a_i - a_{i-1} \in \{0, 1\}$（$2 \le i \le n$）。

考虑相邻两个前缀和限制 $(p_{j-1}, v_{j-1})$ 与 $(p_j, v_j)$（若 $p_1 > 1$，可先补上虚拟限制 $(1, 0)$；若 $p_1 = 1$ 且 $v_1 \ne 0$，直接无解返回 $0$）。令区间长度 $L = p_j - p_{j-1}$，区间内差分为 $x_1, x_2, \dots, x_L \in \{0, 1\}$，则：
$$a_{p_{j-1} + k} = a_{p_{j-1}} + \sum_{t=1}^{k} x_t \quad (1 \le k \le L)$$

对 $k = 1 \dots L$ 求和，可得这一段的前缀和增量：
$$v_j - v_{j-1} = s_{p_j} - s_{p_{j-1}} = L \cdot a_{p_{j-1}} + \sum_{k=1}^{L} (L - k + 1) x_k$$

令 $c = \sum_{k=1}^{L} x_k = a_{p_j} - a_{p_{j-1}}$，$S = \sum_{k=1}^{L} (L - k + 1) x_k = (v_j - v_{j-1}) - L \cdot a_{p_{j-1}}$。
显然，选出 $c$ 个 $x_k = 1$ 使得加权和为 $S$ 的方案数，等价于**从 $\{1, 2, \dots, L\}$ 中选出 $c$ 个互不相同的数，使其和恰好为 $S$ 的方案数**，记为 `ways[L][c][S]`。

注意到 $S$ 的取值范围为 $\left[\frac{c(c+1)}{2}, cL - \frac{c(c-1)}{2}\right]$，平移 $S' = S - \frac{c(c+1)}{2} \in [0, c(L - c)]$ 后，所有 $(L, c, S')$ 状态总数约为 $\frac{n^4}{24} \approx 4.2 \times 10^6$，完全可以在读入前 $O(n^4)$ 预处理出 `ways` 表（递推式为 $\text{ways}[L][c][S] = \text{ways}[L-1][c][S] + \text{ways}[L-1][c-1][S - L]$）。

对每组测试数据，按限制点依次做动态规划：设 `f[a]` 表示当前到达 $p_{j-1}$ 且 $a_{p_{j-1}} = a$ 的方案数。转移到 $p_j$ 时，枚举 $a \in [0, p_{j-1}-1]$ 与 $c \in [0, L]$，令 $S = (v_j - v_{j-1}) - L \cdot a$，累加 `f[a] * ways[L][c][S]` 到 `nf[a + c]`。最后若 $p_m < n$，剩余 $n - p_m$ 个差分均可任意取 $0$ 或 $1$，将答案乘以 $2^{n - p_m}$ 即可。

### 复杂度分析
- **时间复杂度**：预处理 $O(n_{\max}^4)$（常数约 $\frac{1}{24}$），单组测试数据 $O(n^2)$，总时间复杂度 $O(n_{\max}^4 + T n^2)$。
- **空间复杂度**：$O(n_{\max}^4)$（约 16 MB）。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int MOD = 998244353;
constexpr int MAXN = 100;

vector<int> ways[MAXN + 1][MAXN + 1];
int pw2[MAXN + 1];

void init() {
    pw2[0] = 1;
    for (int i = 1; i <= MAXN; ++i) pw2[i] = (pw2[i - 1] * 2) % MOD;

    for (int L = 0; L <= MAXN; ++L) {
        for (int c = 0; c <= L; ++c) {
            int max_sp = c * (L - c);
            ways[L][c].assign(max_sp + 1, 0);
            if (c == 0) {
                ways[L][c][0] = 1;
            } else {
                // 不选 L：来自 ways[L-1][c]，偏移量相同
                if (c <= L - 1) {
                    for (int sp = 0; sp <= c * (L - 1 - c); ++sp) {
                        ways[L][c][sp] = ways[L - 1][c][sp];
                    }
                }
                // 选 L：来自 ways[L-1][c-1]，原和 S - L 对应新偏移 sp - (L - c)
                int shift = L - c;
                for (int sp = 0; sp <= (c - 1) * (L - c); ++sp) {
                    int nsp = sp + shift;
                    ways[L][c][nsp] += ways[L - 1][c - 1][sp];
                    if (ways[L][c][nsp] >= MOD) ways[L][c][nsp] -= MOD;
                }
            }
        }
    }
}

void solve() {
    int n, m;
    cin >> n >> m;
    vector<pair<int, long long>> lim;
    lim.reserve(m + 1);
    bool ok = true;
    for (int i = 0; i < m; ++i) {
        int p;
        long long v;
        cin >> p >> v;
        if (p == 1) {
            if (v != 0) ok = false;
        }
        lim.push_back({p, v});
    }
    if (!ok) {
        cout << 0 << '\n';
        return;
    }
    if (lim.empty() || lim[0].first != 1) {
        lim.insert(lim.begin(), {1, 0});
    }

    vector<int> f(n, 0), nf(n, 0);
    f[0] = 1;

    for (size_t j = 1; j < lim.size(); ++j) {
        int p_prev = lim[j - 1].first, p_cur = lim[j].first;
        long long dv = lim[j].second - lim[j - 1].second;
        int L = p_cur - p_prev;
        if (dv < 0) {
            cout << 0 << '\n';
            return;
        }
        fill(nf.begin(), nf.begin() + p_cur, 0);
        for (int a = 0; a < p_prev; ++a) {
            if (!f[a]) continue;
            long long S = dv - 1LL * L * a;
            if (S < 0 || S > 1LL * L * (L + 1) / 2) continue;
            for (int c = 0; c <= L; ++c) {
                long long sp = S - 1LL * c * (c + 1) / 2;
                if (sp < 0 || sp > 1LL * c * (L - c)) continue;
                int w = ways[L][c][sp];
                if (w) {
                    nf[a + c] = (nf[a + c] + 1LL * f[a] * w) % MOD;
                }
            }
        }
        f.swap(nf);
    }

    long long ans = 0;
    int last_p = lim.back().first;
    for (int a = 0; a < last_p; ++a) {
        ans += f[a];
        if (ans >= MOD) ans -= MOD;
    }
    ans = ans * pw2[n - last_p] % MOD;
    cout << ans << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    init();
    int T;
    cin >> T;
    while (T--) solve();
    return 0;
}
```


