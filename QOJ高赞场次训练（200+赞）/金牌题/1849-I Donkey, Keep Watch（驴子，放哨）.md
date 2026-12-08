---
contest: "3rd UCup S18: SEERC (+251)"
qoj_id: "1849-I"
tier: "gold"
topic: "线性基 / 容斥原理 / 状压 DP"
url: "https://qoj.ac/contest/1849"
status: "todo"
---

# 1849-I. Donkey, Keep Watch（驴子，放哨）

- **来源**：3rd UCup S18: SEERC (+251)（[QOJ 原题场次](https://qoj.ac/contest/1849)）
- **分级**：🥇 金牌题
- **核心考点**：线性基 / 容斥原理 / 状压 DP

---

- **时间限制**：2 秒
- **内存限制**：512 MB

### 题意

驴子、史莱克和穿靴子的猫潜入了仙女教母（Fairy Godmother）的药水工厂，想找一瓶能解决史莱克婚姻问题的药水。然而，他们没能找到现成的药水，只好自己调制一瓶。

工厂里共有 $n$ 瓶药水，第 $i$ 瓶药水的药效为 $a_i$。他们需要从中选择某个非空子集的药水混合调制，以制成一瓶“好药水”。调制出的新药水具有以下三项属性：

- **甜度（sweetness）**：等于所选药水药效的按位异或（bitwise XOR）。
- **香气（aroma）**：等于所选药水药效的按位与（bitwise AND）。
- **持续时间（duration）**：等于所选药水药效的按位或（bitwise OR）。

一瓶调制出的药水是**好药水**，当且仅当它的甜度与香气之和等于它的持续时间。你需要计算史莱克和他的朋友们调制出好药水的方案数。

换句话说，求数组 $a$ 的非空子序列 $s$ 的个数，满足：
$$\operatorname{XOR}(s) + \operatorname{AND}(s) = \operatorname{OR}(s).$$

### 输入格式

第一行包含一个整数 $n$，表示可用药水的数量。

第二行包含 $n$ 个整数 $a_1, a_2, \dots, a_n$，表示各瓶药水的药效。

### 数据范围

- $1 \le n \le 10^6$；
- $0 \le a_i \le 15 \cdot 10^3$。

### 输出格式

输出一个整数，表示调制出好药水的不同方案数。由于答案可能很大，请对 $10^9 + 7$ 取模后输出。

### 样例

#### 样例输入

```
5
1 2 3 4 5
```

#### 样例输出

```
11
```

### 样例解释

在样例中，能够制成好药水的子集共有 $11$ 个：$\{1, 2\}, \{1, 3\}, \{1, 4\}, \{1, 5\}, \{2, 3\}, \{2, 4\}, \{2, 5\}, \{3, 4\}, \{3, 5\}, \{4, 5\}$ 以及 $\{1, 2, 4\}$。

例如，选择集合 $\{1, 2, 4\}$ 时，按位或为 $7$，按位与为 $0$，按位异或为 $7$，因为 $0 + 7 = 7$，所以这确实能调制出一瓶好药水。

---

## 题解

### 核心思路

由于 $a_i \le 15000 < 2^{14}$，所有数字最多只有 $K = 14$ 个二进制位。按所选非空子序列 $s$ 的大小 $|s|$ 的奇偶性分类讨论：

#### 1. $|s|$ 为偶数
按位独立考察：
- 若某一位在 $s$ 中全为 $1$，则该位在 $\operatorname{AND}$ 中为 $1$，在 $\operatorname{XOR}$ 中为 $0$（因 $|s|$ 为偶数）。
- 因此任意一位在 $\operatorname{AND}$ 和 $\operatorname{XOR}$ 中至多出现一次，恒有 $\operatorname{AND}(s) + \operatorname{XOR}(s) \le \operatorname{OR}(s)$。
- 等号成立的充要条件是：**每一位在 $s$ 中要么全为 $0$，要么全为 $1$，要么有奇数个 $1$**。

#### 2. $|s|$ 为奇数
若某一位全为 $1$，则它在 $\operatorname{AND}$ 与 $\operatorname{XOR}$ 中均为 $1$，对左边贡献 $+2 \cdot 2^i$、右边贡献 $+2^i$（差 $+2^i$）；若某一位有非零偶数个 $1$，则左边为 $0$、右边为 $+2^i$（差 $-2^i$）。由二进制表示的唯一性，$\sum \pm 2^{i_k} = 0$ 仅在求和为空时成立。
因此等号成立的充要条件是：**每一位在 $s$ 中要么全为 $0$，要么有奇数个 $1$ 且不能全为 $1$**。

#### 3. 三进制掩码 + 容斥 + 线性基合并

对 $K = 14$ 个二进制位构造三进制掩码，每位取 `0`（要求全 $0$）、`1`（要求全 $1$）、`?`（要求该位异或和为 $1$）。设 $B$ 为原数组中满足所有 `0`/`1` 约束的元素多重集。

为了同时控制 `?` 位的异或和与集合大小的奇偶性，将 $B$ 中每个元素映射为一个 $(K + 1)$ 位向量：仅保留 `?` 位置上的 bit，并在第 $K$ 位（奇偶位）恒置为 $1$。设这些向量张成的线性基维度为 $d$：
- **偶数情形**：检查目标向量 `qmask`（`?` 位为 $1$，奇偶位为 $0$）能否由线性基表出。若能，由秩-零度定理，合法子集数为 $2^{|B| - d}$（若 `qmask == 0`，需减 $1$ 去掉空集）。
- **奇数情形**：无法直接在线性基中限制“不能全为 $1$”，故对全 $1$ 位做**容斥**。检查目标向量 `qmask | (1 << K)`（`?` 位为 $1$，奇偶位为 $1$）能否由线性基表出。若能，累加 $(-1)^{\text{\# of } 1\text{s}} \cdot 2^{|B| - d}$。

#### 4. 线性基的快速递推合并

若对每个三进制掩码暴力求线性基会超时。考虑递推：对某个 `?` 位 $p$，将其分别替换为 `0` 和 `1` 得到两个子掩码 `mask0` 和 `mask1`：
- `mask0` 中所有原元素在第 $p$ 位均为 $0$，故其线性基向量在第 $p$ 位恒为 $0$；
- `mask1` 中所有原元素在第 $p$ 位均为 $1$，这与恒为 $1$ 的奇偶位（第 $K$ 位）完全同步！因此在线性组合（高斯消元）后，`mask1` 的任意基向量在第 $p$ 位的值**必然等于它在第 $K$ 位（奇偶位）的值**。

于是，只需将 `mask1` 中奇偶位为 $1$ 的基向量在第 $p$ 位置 $1$，再与 `mask0` 的线性基合并即可。配合 DFS 按位展开，无需存储全部 $3^{14}$ 个线性基，空间极小且速度很快。

### 复杂度分析
- **时间复杂度**：$O(n + 3^K \cdot K^2)$，其中 $K = 14$（实际合并中仅对 `?` 位做异或，常数极小）
- **空间复杂度**：$O(n + 2^K + K^2)$

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int MOD = 1000000007;
const int K = 14;
const int MAXV = 1 << K;

int cnt[MAXV];
int pow2[1000005];
ll ans = 0;

struct Basis {
    uint16_t b[K + 1];
    uint8_t dim;
    int sz;
    Basis() : dim(0), sz(0) {
        memset(b, 0, sizeof(b));
    }
    inline void insert(uint16_t x) {
        while (x) {
            int p = 31 - __builtin_clz(x);
            if (!b[p]) {
                b[p] = x;
                dim++;
                return;
            }
            x ^= b[p];
        }
    }
    inline bool can(uint16_t x) const {
        while (x) {
            int p = 31 - __builtin_clz(x);
            if (!b[p]) return false;
            x ^= b[p];
        }
        return true;
    }
};

// 传入当前层长度为 (1 << (K - bit)) 的 Basis 数组，表示 [0..bit-1] 已确定，[bit..K-1] 取 0/1 的所有状态
void solve_rec(int bit, const vector<Basis>& cur, int qmask, int ones) {
    if (bit == K) {
        const Basis& res = cur[0];
        if (res.sz == 0) return;
        if (res.can(qmask)) {
            ll add = pow2[res.sz - res.dim];
            if (qmask == 0) add = (add - 1 + MOD) % MOD;
            ans += add;
            if (ans >= MOD) ans -= MOD;
        }
        if (res.can(qmask | (1u << K))) {
            ll add = pow2[res.sz - res.dim];
            if (ones & 1) {
                ans -= add;
                if (ans < 0) ans += MOD;
            } else {
                ans += add;
                if (ans >= MOD) ans -= MOD;
            }
        }
        return;
    }

    int half = (int)cur.size() >> 1;
    // 1. 当前 bit 取 0
    vector<Basis> b0(cur.begin(), cur.begin() + half);
    solve_rec(bit + 1, b0, qmask, ones);

    // 2. 当前 bit 取 1
    vector<Basis> b1(cur.begin() + half, cur.end());
    solve_rec(bit + 1, b1, qmask, ones + 1);

    // 3. 当前 bit 取 ?：合并 b0[i] 与 b1[i]
    for (int i = 0; i < half; ++i) {
        b0[i].sz += b1[i].sz;
        for (int j = 0; j <= K; ++j) {
            if (b1[i].b[j]) {
                uint16_t v = b1[i].b[j];
                if (v & (1u << K)) v |= (1u << bit);
                b0[i].insert(v);
            }
        }
    }
    solve_rec(bit + 1, b0, qmask | (1 << bit), ones);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    if (!(cin >> n)) return 0;
    for (int i = 0; i < n; ++i) {
        int x;
        cin >> x;
        cnt[x]++;
    }

    pow2[0] = 1;
    for (int i = 1; i <= n; ++i) {
        pow2[i] = pow2[i - 1] * 2 % MOD;
    }

    // 初始：bit=0，所有 [0..K-1] 均为 0/1
    // 注意索引顺序：cur[mask] 中 bit 0 在最高位，方便前后半切分
    vector<Basis> init(MAXV);
    for (int x = 0; x < MAXV; ++x) {
        if (cnt[x] > 0) {
            int rev = 0;
            for (int b = 0; b < K; ++b) {
                if ((x >> b) & 1) rev |= (1 << (K - 1 - b));
            }
            init[rev].sz = cnt[x];
            init[rev].insert(1u << K);
        }
    }

    solve_rec(0, init, 0, 0);
    cout << ans << "\n";
    return 0;
}
```
