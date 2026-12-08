---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-H"
tier: "gold"
topic: "数位拆分、二维整点计数、分段多项式求和"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-H. 友谊是魔法 (Friendship is Magic)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥇 金牌题
- **核心考点**：数位拆分、二维整点计数、分段多项式求和

---

- **时间限制**：1 second
- **内存限制**：1024 megabytes

### 题目描述

Rockdu 是生活在小马谷（Ponyville）的一匹小马。他最好的朋友 Macaronlin 也住在那里。Rockdu 非常珍视友谊，他会与 Macaronlin 分享一切，甚至是整数。

问题来了：如何与别人分享一个整数呢？对于一个整数 $x$，Rockdu 会将其拆分成两部分。具体来说，他将 $x$ 的无前导零十进制表示视为一个字符串，并在某个位置将其拆分成两个非空子串。然后他将这两个子串视为两个独立的十进制整数，分别记为 $x_1$（前者）和 $x_2$（后者）。

Rockdu 希望 $x_1$ 和 $x_2$ 的数值尽可能接近。因此，在所有可能的拆分方式中，他会选择使 $x_1$ 与 $x_2$ 的绝对差最小的那一种。例如，如果 $x = 1003$，有三种拆分方式：`1|003`、`10|03` 和 `100|3`。Rockdu 会选择第一种方式，因为它产生的绝对差最小：$|1 - 3| = 2$，而其他方式分别得到 $|10 - 3| = 7$ 和 $|100 - 3| = 97$。

定义 $f(x)$ 为拆分 $x$ 后得到的两个整数的最小绝对差。例如，$f(1003) = 2$。给定两个整数 $l$ 和 $r$，Rockdu 想计算区间 $[l, r]$ 内所有整数 $i$ 的 $f(i)$ 之和。由于答案可能非常大，请输出答案对 $10^9 + 7$ 取模的结果。

### 输入格式

第一行包含一个整数 $T$（$1 \le T \le 1000$），表示测试用例的数量。

每个测试用例占一行，包含两个整数 $l, r$（$10 \le l \le r \le 10^{18}$）。

### 输出格式

对于每个测试用例，在一行中输出答案对 $10^9 + 7$ 取模后的结果。

### 样例

**输入**
```
2
108 112
114514 1919810
```

**输出**
```
31
86328270
```

### 样例解释

对于样例中的第一个测试用例：
- $f(108) = \min(|1 - 8|, |10 - 8|) = \min(7, 2) = 2$
- $f(109) = \min(|1 - 9|, |10 - 9|) = \min(8, 1) = 1$
- $f(110) = \min(|1 - 10|, |11 - 0|) = \min(9, 11) = 9$
- $f(111) = \min(|1 - 11|, |11 - 1|) = \min(10, 10) = 10$
- $f(112) = \min(|1 - 12|, |11 - 2|) = \min(11, 9) = 9$

因此，$\sum_{i=108}^{112} f(i) = 2 + 1 + 9 + 10 + 9 = 31$。

---

## 题解

### 核心思路

1. **前缀和转化与唯一拆分**：
   令 $S(N) = \sum_{x=10}^N f(x)$，答案为 $S(r) - S(l - 1)$。
   对于任意 $x \ge 10$，当分割点从左向右移动时，左半部分 $x_1$ 严格递增，右半部分 $x_2$ 单调不增。因此最小绝对差一定出现在最后一个满足 $x_1 < x_2$ 的分割点或其下一个位置。
   将 $x$ 唯一地表示为三段 $(L, m, R)$：其中 $L \ge 1$（无前导零），$m \in [0, 9]$ 为单个十进制位，$R$ 为长度为 $k$（$0 \le k \le 17$）的十进制串（允许前导零，$0 \le R < 10^k$），满足：
   $$L < m \cdot 10^k + R \quad \text{且} \quad 10L + m \ge R$$
   此时，$x = (10L + m) \cdot 10^k + R$，且
   $$f(x) = \min(10L + m - R,\ m \cdot 10^k + R - L)$$

2. **枚举 $(k, m)$ 转化为二维整点求和**：
   固定 $k \in [0, 17]$ 和 $m \in [0, 9]$，令 $P = 10^k$。由 $x \le N$ 得 $10L + m \le \lfloor N / P \rfloor$，从而确定 $L$ 的上界 $L_{\max}$：
   - 当 $L = L_{\max}$ 时，$R$ 的上界为 $\min(P - 1,\ N - (10L_{\max} + m)P)$，此时 $L$ 固定，直接 $O(1)$ 计算关于 $R$ 的两段等差数列之和。
   - 当 $1 \le L < L_{\max}$ 时，$R \in [0, P - 1]$。结合条件，对每个固定的 $L$，$R$ 的合法区间为 $[R_{\text{lo}}(L), R_{\text{hi}}(L)]$，其中：
     $$R_{\text{lo}}(L) = \max(0,\ L - mP + 1), \quad R_{\text{hi}}(L) = \min(P - 1,\ 10L + m)$$
   比较 $\min$ 内部两项的大小：
   $$mP + R - L \le 10L + m - R \iff 2R \le 11L + m - mP$$
   设分界点 $R_{\text{mid}}(L) = \left\lfloor \frac{11L + m - mP}{2} \right\rfloor$：
   - 对 $R \in [R_{\text{lo}}(L), \min(R_{\text{hi}}(L), R_{\text{mid}}(L))]$，贡献为 $mP + R - L$；
   - 对 $R \in [\max(R_{\text{lo}}(L), R_{\text{mid}}(L) + 1), R_{\text{hi}}(L)]$，贡献为 $10L + m - R$。

3. **按 $L$ 的奇偶性分段 + $O(1)$ 二次多项式求和**：
   为消除 $R_{\text{mid}}(L)$ 中的下取整，按 $L$ 的奇偶性分类（令 $L = 2t + p,\ p \in \{0, 1\}$）。此时 $R_{\text{lo}}, R_{\text{mid}}, R_{\text{hi}}$ 都是关于 $t$ 的**整系数分段一次函数**，且所有 $\max / \min$ 切换的关键点总数只有 $O(1)$ 个（不超过 $10$ 个）！
   将所有关键点排序去重，把 $t$ 的合法区间划分为若干段。在每一段 $[t_1, t_2]$ 内，固定 $t$ 对 $R$ 求和的结果 $g(t)$ 是关于 $t$ 的**不超过二次的多项式**，因此 $\sum_{t=t_1}^{t_2} g(t)$ 只需取该段前 $4$ 个点（或直接用三次多项式拉格朗日插值 / 幂和公式）即可在 $O(1)$ 时间内精确求出！

### 复杂度分析
- **时间复杂度**：每组数据枚举 $k \in [0, 17]$、$m \in [0, 9]$、奇偶性 $p \in \{0, 1\}$，每次分段排序与插值均为 $O(1)$，总时间复杂度 $O(T \cdot |\Sigma| \log_{10} r)$（其中 $|\Sigma| = 10$）。
- **空间复杂度**：$O(1)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using i128 = __int128_t;

const ll MOD = 1000000007;
const ll INV2 = (MOD + 1) / 2;
const ll INV6 = (MOD + 1) / 6;

ll pow10_arr[19];

inline ll norm(i128 x) {
    x %= MOD;
    if (x < 0) x += MOD;
    return (ll)x;
}

// 计算区间 [a, b] 上 R 的一次函数 sum_{R=a}^b (A + B * R)
inline ll sum_linear_R(ll a, ll b, i128 A, ll B) {
    if (a > b) return 0;
    ll cnt = norm(b - a + 1);
    ll sumR = norm((i128)(a + b) * (b - a + 1) / 2);
    return (norm(A) * cnt + norm(B) * sumR) % MOD;
}

// 固定 L, m, P, R_up (R <= R_up)，计算该 L 的贡献
ll eval_L(ll L, int m, ll P, ll R_up) {
    ll lo = max(0LL, L - (ll)m * P + 1);
    ll hi = min(R_up, 10LL * L + m);
    if (lo > hi) return 0;
    i128 num = (i128)11 * L + m - (i128)m * P;
    ll mid = (num >= 0) ? (ll)(num / 2) : (ll)((num - 1) / 2);

    ll ans = 0;
    // Left part: R in [lo, min(hi, mid)], val = m*P - L + R
    ll r1 = min(hi, mid);
    if (lo <= r1) {
        ans = (ans + sum_linear_R(lo, r1, (i128)m * P - L, 1)) % MOD;
    }
    // Right part: R in [max(lo, mid + 1), hi], val = 10*L + m - R
    ll l2 = max(lo, mid + 1);
    if (l2 <= hi) {
        ans = (ans + sum_linear_R(l2, hi, (i128)10 * L + m, -1)) % MOD;
    }
    return ans;
}

// 对三次多项式前 4 项前缀和 y0, y1, y2, y3 (对应 x=0,1,2,3)，求 x = n 处的值
ll lagrange_cubic(ll y0, ll y1, ll y2, ll y3, ll n) {
    if (n == 0) return y0;
    if (n == 1) return y1;
    if (n == 2) return y2;
    if (n == 3) return y3;
    ll x = n % MOD;
    ll y[4] = {y0, y1, y2, y3};
    // 分母的逆元：
    // i=0: (-1)(-2)(-3) = -6
    // i=1: (1)(-1)(-2) = 2
    // i=2: (2)(1)(-1) = -2
    // i=3: (3)(2)(1) = 6
    ll inv_den[4] = {MOD - INV6, INV2, MOD - INV2, INV6};
    ll res = 0;
    for (int i = 0; i < 4; ++i) {
        ll num = 1;
        for (int j = 0; j < 4; ++j) {
            if (i != j) num = num * ((x - j + MOD) % MOD) % MOD;
        }
        res = (res + y[i] * num % MOD * inv_den[i]) % MOD;
    }
    return res;
}

ll calc(ll N) {
    if (N < 10) return 0;
    ll total = 0;

    for (int k = 0; k <= 17; ++k) {
        ll P = pow10_arr[k];
        if (P > N) break;
        ll Q = N / P;
        for (int m = 0; m <= 9; ++m) {
            if (Q < 10 + m) continue;
            ll L_max = (Q - m) / 10;
            // 1. 单独处理 L = L_max
            ll R_rem = min(P - 1, N - (10 * L_max + m) * P);
            total = (total + eval_L(L_max, m, P, R_rem)) % MOD;

            // 2. 处理 1 <= L <= L_max - 1，此时 R_up = P - 1
            ll L_lim = L_max - 1;
            if (L_lim < 1) continue;

            // 收集所有可能使 lo, hi, mid 发生分段切换的 L 关键点
            // lo = max(0, L - mP + 1) -> L = mP - 1
            // hi = min(P - 1, 10L + m) -> L = (P - 1 - m) / 10
            // lo <= hi -> L - mP + 1 <= P - 1 => L <= (m+1)P - 2
            // mid 与 lo, hi 的交点：
            // (11L + m - mP)/2 = 0 => 11L = mP - m
            // (11L + m - mP)/2 = P - 1 => 11L = (m+2)P - m - 2
            // (11L + m - mP)/2 = L - mP + 1 => 9L = -mP - m + 2
            // (11L + m - mP)/2 = 10L + m => 9L = -mP - m
            vector<ll> pts;
            auto add_pt = [&](ll v) {
                for (ll d = -2; d <= 2; ++d) {
                    ll x = v + d;
                    if (x >= 1 && x <= L_lim + 1) pts.push_back(x);
                }
            };
            pts.push_back(1);
            pts.push_back(L_lim + 1);
            add_pt((ll)m * P - 1);
            if (P - 1 >= m) add_pt((P - 1 - m) / 10);
            add_pt((ll)(m + 1) * P - 2);
            if ((i128)m * P >= m) add_pt((ll)(((i128)m * P - m) / 11));
            add_pt((ll)(((i128)(m + 2) * P - m - 2) / 11));

            sort(pts.begin(), pts.end());
            pts.erase(unique(pts.begin(), pts.end()), pts.end());

            for (size_t idx = 0; idx + 1 < pts.size(); ++idx) {
                ll A = pts[idx], B = pts[idx + 1] - 1;
                if (A > B) continue;
                for (int p = 0; p < 2; ++p) {
                    ll first = (A % 2 == p) ? A : A + 1;
                    ll last = (B % 2 == p) ? B : B - 1;
                    if (first > last) continue;
                    ll cnt = (last - first) / 2 + 1;
                    if (cnt <= 4) {
                        for (ll L = first; L <= last; L += 2) {
                            total = (total + eval_L(L, m, P, P - 1)) % MOD;
                        }
                    } else {
                        ll s0 = eval_L(first, m, P, P - 1);
                        ll s1 = (s0 + eval_L(first + 2, m, P, P - 1)) % MOD;
                        ll s2 = (s1 + eval_L(first + 4, m, P, P - 1)) % MOD;
                        ll s3 = (s2 + eval_L(first + 6, m, P, P - 1)) % MOD;
                        total = (total + lagrange_cubic(s0, s1, s2, s3, cnt - 1)) % MOD;
                    }
                }
            }
        }
    }
    return total;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    pow10_arr[0] = 1;
    for (int i = 1; i <= 18; ++i) pow10_arr[i] = pow10_arr[i - 1] * 10;

    int T;
    cin >> T;
    while (T--) {
        ll l, r;
        cin >> l >> r;
        ll ans = (calc(r) - calc(l - 1) + MOD) % MOD;
        cout << ans << "\n";
    }
    return 0;
}
```
