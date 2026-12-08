---
contest: "3rd UCup Semifinals (+428)"
qoj_id: "2506-J"
tier: "gold"
topic: "概率期望、容斥原理、多项式求逆"
url: "https://qoj.ac/contest/2506"
status: "todo"
---

# 2506-J. 国际钓鱼奥林匹克（International Olympiad in Fishing）

- **来源**：3rd UCup Semifinals (+428)（[QOJ 原题场次](https://qoj.ac/contest/2506)）
- **分级**：🥇 金牌题
- **核心考点**：概率期望、容斥原理、多项式求逆

---

- **时间限制**：2 秒
- **内存限制**：1024 MB

### 题意

第一届国际钓鱼奥林匹克竞赛（“IOF”）计划于今年在亚特兰蒂斯举办。来自世界各地的最强鱼类将角逐世界鱼王（World Fish Champion）的称号。

小青鱼将参加这次锦标赛。比赛主席小果冻鱼（Little Gelly Fish）告诉了他今年比赛的规则：将通过一款名为“Balatro”的卡牌游戏来决出胜者。

在这款游戏中，共有 $n$ 张卡牌，编号为 $1$ 到 $n$。每张卡牌还有两个额外属性：**点数（rank）**和**花色（suit）**。点数和花色都是在 $[1, n]$ 范围内独立且均匀随机选取的整数，两张不同的卡牌可能具有相同的点数或花色。

每张卡牌的编号写在卡牌背面，而点数和花色写在正面。目前，所有卡牌背面朝上，按编号从小到大排在桌子上。因此，玩家知道所有卡牌的编号，但看不到任何一张卡牌的点数或花色。

桌子上还有两个按钮，分别标有“Rank”（点数）和“Suit”（花色）。小果冻鱼告诉小青鱼，他可以按以下规则操作这两个按钮：
- 如果小青鱼按下“Rank”按钮，所有卡牌将按点数从小到大排序。
- 如果小青鱼按下“Suit”按钮，所有卡牌将按花色从小到大排序。

小果冻鱼强调，排序过程是**稳定**的。也就是说，按下某个按钮后，对于任意两张卡牌，如果它们对应的属性（取决于所按按钮，为点数或花色）不同，则属性值较小的卡牌会排在前面；如果它们对应的属性相同，则它们的相对顺序保持不变。

“你可以按任意多次按钮，”小果冻鱼说道，“然后……你必须告诉我每张卡牌确切的点数和花色。”

小青鱼想知道，在最优策略下，他猜对所有卡牌的点数和花色的概率是多少。由于小果冻鱼生活在有限域 $\mathbb{F}_{998\,244\,353}$ 的世界里，你只需要输出答案对 $998\,244\,353$ 取模的结果。

### 输入格式

第一行包含一个整数 $n$（$1 \le n \le 5 \times 10^5$）。

### 输出格式

输出一行一个整数，表示答案对 $998\,244\,353$ 取模的结果。

### 样例

#### 样例输入 1
```
2
```

#### 样例输出 1
```
686292993
```

#### 样例输入 2
```
5
```

#### 样例输出 2
```
301495273
```

#### 样例输入 3
```
52
```

#### 样例输出 3
```
126716306
```

### 样例解释

第一个样例中有两张卡牌，小青鱼可以采用如下策略：

首先，小青鱼按一次“Rank”按钮并观察两张卡牌是否交换了位置，然后再按一次“Suit”按钮并观察两张卡牌是否交换了位置。

考虑所有可能的结果：
- 如果“Rank”按钮和“Suit”按钮都导致了两张卡牌交换位置，小青鱼猜测：
  - 第 $1$ 张卡牌的点数为 $2$，花色为 $1$；
  - 第 $2$ 张卡牌的点数为 $1$，花色为 $2$。
- 如果“Rank”按钮导致了交换，而“Suit”按钮没有导致交换，小青鱼猜测：
  - 第 $1$ 张卡牌的点数为 $2$，花色为 $2$；
  - 第 $2$ 张卡牌的点数为 $1$，花色为 $1$。
- 如果“Rank”按钮和“Suit”按钮都没有导致交换，小青鱼猜测：
  - 第 $1$ 张卡牌的点数为 $1$，花色为 $1$；
  - 第 $2$ 张卡牌的点数为 $2$，花色为 $2$。
- 如果“Rank”按钮没有导致交换，而“Suit”按钮导致了交换，小青鱼再按一次“Rank”按钮：
  - 如果第二次按“Rank”按钮导致了交换，小青鱼猜测：
    - 第 $1$ 张卡牌的点数为 $1$，花色为 $2$；
    - 第 $2$ 张卡牌的点数为 $2$，花色为 $1$。
  - 如果第二次按“Rank”按钮没有导致交换，小青鱼猜测：
    - 第 $1$ 张卡牌的点数为 $1$，花色为 $2$；
    - 第 $2$ 张卡牌的点数为 $1$，花色为 $1$。

可以证明，采用上述策略时，小青鱼猜对所有点数和花色的概率为 $\frac{5}{16} \equiv 686\,292\,993 \pmod{998\,244\,353}$，且这是所有策略中的最优概率。

---

## 题解

### 核心思路

1. **信息等价与转化为计数**
   不妨设第一次按下“Rank”按钮（由对称性，先按“Suit”完全等价）。连续按同一个按钮不会产生新信息，因此只能交替按下按钮：Rank → Suit → Rank → Suit → …。
   设前三次按键后卡牌编号形成的排列分别为 $p, q, r$，由稳定排序的性质可知：
   - $p$：以 $(\text{Rank}, \text{ID})$ 为关键字升序排列；
   - $q$：以 $(\text{Suit}, \text{Rank}, \text{ID})$ 为关键字升序排列；
   - $r$：以 $(\text{Rank}, \text{Suit}, \text{ID})$ 为关键字升序排列。
   此后继续交替按键，排列只会在 $q, r, q, r, \dots$ 之间循环，不再提供任何新信息。

   对于任意一种可能观察到的三元组 $(p, q, r)$，若共有 $x$ 种初始局面会产生它，则其出现概率为 $\frac{x}{n^{2n}}$，最优策略从中任猜一种的成功概率为 $\frac{1}{x}$，对总胜率的贡献恰好为 $\frac{x}{n^{2n}} \cdot \frac{1}{x} = \frac{1}{n^{2n}}$。
   因此，若共有 $L$ 种不同的合法三元组 $(p, q, r)$，答案就是 $\frac{L}{n^{2n}} \bmod 998244353$。

2. **刻画合法的 $(p, q, r)$ 划分**
   将 $p$ 划分为若干连续段 $S_1, S_2, \dots, S_m$（每段代表相同点数的卡牌集合），则 $p$ 是在每段内按编号升序排列，而 $r$ 是在每段内按在 $q$ 中的位置 $q^{-1}_i$ 升序排列。
   为了不重不漏地计数 $(p, q, r)$，对相邻两段 $S_{k-1}, S_k$ 施加**极小分段条件**（即不能合并后仍得到相同的 $(p, r)$）：
   - 要么 $\max(S_{k-1}) > \min(S_k)$（否则两段在 $p$ 中可以合并）；
   - 要么 $\max(T_{k-1}) > \min(T_k)$（否则两段在 $r$ 中可以合并），其中 $T_k = \{q^{-1}_i \mid i \in S_k\}$。

   这样，每一个合法的集合划分序列 $[(S_1, T_1), \dots, (S_m, T_m)]$ 对应 $\prod_{k=1}^m |S_k|!$ 种不同的 $q^{-1}$（从而唯一确定 $(p, q, r)$），其中：
   - $|S_k| = |T_k| \ge 1$，$\bigsqcup S_k = \bigsqcup T_k = \{1, \dots, n\}$；
   - 对所有 $2 \le k \le m$，满足 $\max(S_{k-1}) > \min(S_k)$ 或 $\max(T_{k-1}) > \min(T_k)$。

3. **容斥原理与多项式求逆**
   对“相邻两段同时满足 $\max(S_{k-1}) < \min(S_k)$ 且 $\max(T_{k-1}) < \min(T_k)$”进行容斥：
   - 定义容斥系数 $f_i$ 表示将长度为 $i$ 的一段划分成若干连续块（每块带权重 $|S|!$、每切一刀乘以 $-1$）的带权和：
     $$f_0 = 1, \qquad f_i = -\sum_{j=1}^i f_{i-j} \cdot j! \quad (i \ge 1)$$
     即生成函数满足 $F(x) = \left(\sum_{j=0}^n j!\,x^j\right)^{-1} \pmod{x^{n+1}}$。
   - 定义 $g_i$ 为规模为 $i$ 时的合法三元组总数 $L$，由容斥可得：
     $$g_0 = 1, \qquad g_i = -\sum_{j=1}^i g_{i-j} \cdot f_j \cdot \binom{i}{j}^2 \quad (i \ge 1)$$
     两边同除以 $(i!)^2$：
     $$\frac{g_i}{(i!)^2} = -\sum_{j=1}^i \frac{g_{i-j}}{((i-j)!)^2} \cdot \frac{f_j}{(j!)^2}$$
     令 $H(x) = \sum_{j=0}^n \frac{f_j}{(j!)^2} x^j$，则 $G(x) = \sum_{i=0}^n \frac{g_i}{(i!)^2} x^i = H(x)^{-1} \pmod{x^{n+1}}$。

   使用 NTT 进行两次多项式求逆即可求出 $g_n = [x^n]G(x) \cdot (n!)^2$，最终输出 $g_n \cdot (n^{2n})^{-1} \bmod 998244353$。

### 复杂度分析
- **时间复杂度**：$O(n \log n)$（两次 NTT 多项式求逆）。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;
const int G = 3;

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

void ntt(vector<int>& a, bool invert) {
    int n = (int)a.size();
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    for (int len = 2; len <= n; len <<= 1) {
        long long wlen = qpow(G, (MOD - 1) / len);
        if (invert) wlen = qpow(wlen, MOD - 2);
        for (int i = 0; i < n; i += len) {
            long long w = 1;
            for (int j = 0; j < len / 2; j++) {
                int u = a[i + j];
                int v = (int)(a[i + j + len / 2] * w % MOD);
                a[i + j] = u + v < MOD ? u + v : u + v - MOD;
                a[i + j + len / 2] = u - v >= 0 ? u - v : u - v + MOD;
                w = w * wlen % MOD;
            }
        }
    }
    if (invert) {
        long long inv_n = qpow(n, MOD - 2);
        for (int& x : a) x = (int)(x * inv_n % MOD);
    }
}

vector<int> poly_inv(const vector<int>& a, int n) {
    vector<int> b = {(int)qpow(a[0], MOD - 2)};
    for (int len = 1; len < n; len <<= 1) {
        int m = min(n, len << 1);
        int sz = len << 2;
        vector<int> fa(sz, 0), fb(sz, 0);
        for (int i = 0; i < min((int)a.size(), m); i++) fa[i] = a[i];
        for (int i = 0; i < (int)b.size(); i++) fb[i] = b[i];
        ntt(fa, false);
        ntt(fb, false);
        for (int i = 0; i < sz; i++) {
            long long t = (2 - 1LL * fa[i] * fb[i] % MOD + MOD) % MOD;
            fb[i] = (int)(fb[i] * t % MOD);
        }
        ntt(fb, true);
        b.assign(fb.begin(), fb.begin() + m);
    }
    return b;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> fac(n + 1, 1), inv_fac(n + 1, 1);
    for (int i = 1; i <= n; i++) fac[i] = (int)(1LL * fac[i - 1] * i % MOD);
    inv_fac[n] = (int)qpow(fac[n], MOD - 2);
    for (int i = n; i >= 1; i--) inv_fac[i - 1] = (int)(1LL * inv_fac[i] * i % MOD);

    // 1. F(x) = (sum_{j=0}^n j! x^j)^{-1}
    vector<int> A(n + 1);
    for (int i = 0; i <= n; i++) A[i] = fac[i];
    vector<int> F = poly_inv(A, n + 1);

    // 2. H(x) = sum_{j=0}^n (f_j / (j!)^2) x^j, G(x) = H(x)^{-1}
    vector<int> H(n + 1);
    for (int i = 0; i <= n; i++) {
        long long inv2 = 1LL * inv_fac[i] * inv_fac[i] % MOD;
        H[i] = (int)(1LL * F[i] * inv2 % MOD);
    }
    vector<int> G_poly = poly_inv(H, n + 1);

    long long g_n = 1LL * G_poly[n] * fac[n] % MOD * fac[n] % MOD;
    long long denom = qpow(n, 2LL * n);
    long long ans = g_n * qpow(denom, MOD - 2) % MOD;
    cout << ans << "\n";
    return 0;
}
```
