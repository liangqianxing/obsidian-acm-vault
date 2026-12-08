---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-B"
tier: "gold"
topic: "字符串 / Lyndon 串 / Duval 算法 / 剪枝搜索"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-B. 呼唤你的名字 4（Call You With Your Name 4）

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥇 金牌题
- **核心考点**：字符串 / Lyndon 串 / Duval 算法 / 剪枝搜索

---

**时间限制**：3 秒

小青鱼非常喜欢弦论（字符串理论）。今天，小青鱼邀请你继续和他一起研究人类的昵称。

在小青鱼的宇宙中，一个人类的昵称可以表示为仅由小写拉丁字母（`a` 到 `z`）组成的字符串。例如，`"qingyu"` 和 `"xiuga"` 是人类昵称，而 `"Abacde"` 不是。

小青鱼认为一个名字 $s$ 是 **Lyndon 串**，当且仅当 $s$ 的字典序严格小于[^1] $s$ 的每一个真后缀[^2] $t$。例如，`"abacde"` 是一个 Lyndon 串，而 `"qingyu"` 不是 Lyndon 串（因为它的字典序不小于其真后缀 `"ingyu"`）。

现在，小青鱼给了你一个长度为 $n$ 的人类昵称 $s$。在一次操作中，你可以选择一个位置，并将其字符替换为任意一个小写拉丁字母。请你求出使 $s$ 成为 Lyndon 串所需的最少操作次数。

[^1]: 一个字符串字典序小于另一个字符串，当且仅当它是另一个字符串的真前缀，或者在两个字符串第一个不同的位置上，前者的字符在字母表中更靠前。
[^2]: 真后缀是指非空且不等于原字符串的后缀。例如，`"qqoj"` 有 $3$ 个真后缀，分别是 `"j"`、`"oj"` 和 `"qoj"`。

### 输入格式

本题包含多组测试数据。第一行包含一个整数 $T$（$1 \le T \le 10^4$），表示测试数据的组数。

对于每组测试数据：
- 第一行包含一个整数 $n$（$1 \le n \le 3000$）。
- 第二行包含一个长度为 $n$、仅由小写拉丁字母组成的字符串 $s$。

保证所有测试数据中 $n^2$ 的总和不超过 $9 \times 10^6$。

### 输出格式

对于每组测试数据，输出一行一个整数，表示使 $s$ 成为 Lyndon 串所需的最少操作次数。

### 样例

#### 样例输入 1

```text
4
4
abac
4
aaaa
4
bbaa
5
bbaaa
```

#### 样例输出 1

```text
0
1
2
3
```

#### 样例解释

- 在第一组测试数据中，字符串已经是 Lyndon 串，因此不需要任何操作。
- 在第二组测试数据中，小青鱼可以将最后一个字符改为 `b`，得到 `aaab`。
- 在第三组测试数据中，他可以将第一个和最后一个字符分别改为 `a` 和 `c`，得到 `abac`。一次操作是不够的。
- 在第四组测试数据中，他可以将前两个字符改为 `a`，并将最后一个字符改为 `b`，得到 `aaaab`。无法在少于三次操作内完成。

---

## 题解

### 核心思路

当 $n = 1$ 时，$s$ 没有真后缀，本身就是 Lyndon 串，答案为 $0$。下面假设 $n \ge 2$，记最小操作次数为 $\mathrm{OPT}$。

#### 1. 答案上界 $O(\sqrt{n})$ 与 Duval 刻画
令 $L = \lfloor \sqrt{n} \rfloor$，构造字符串 $t[1..n]$：将 $t[1..L]$ 全设为 `'a'`，将 $t[n]$ 以及所有满足 $i \in [L+1, n-1]$ 且 $i \equiv 1 \pmod L$ 的位置设为 `'z'`，其余保持 $s[i]$ 不变。容易验证 $t$ 是 Lyndon 串，且修改次数不超过 $L + \lfloor (n - 2)/L \rfloor + 1 \le 2\sqrt{n} + 1$。令 $M = L + \lfloor (n - 2)/L \rfloor + 2 = O(\sqrt{n})$，则必有 $\mathrm{OPT} < M$。

由 Duval 算法的不变量，$t[1..n]$ 是 Lyndon 串当且仅当从 $p = 1$ 开始从左到右扫描 $j = 2, \dots, n$：
- 始终满足 $t[j] \ge t[j - p]$；
- 若 $t[j] = t[j - p]$，周期 $p$ 不变；
- 若 $t[j] > t[j - p]$，令 $p \leftarrow j$；
- 最终扫描到 $j = n$ 时满足 $p = n$。

任意中间前缀 $t[1..i]$ 本身是 Lyndon 串当且仅当 $p = i$。

#### 2. 前缀支配引理与字典序 DFS
**前缀支配引理**：若 $u, v$ 为等长字符串，$u$ 是 Lyndon 串且字典序 $u < v$，则对任意后缀 $w$，只要 $vw$ 是 Lyndon 串，那么 $uw$ 也一定是 Lyndon 串。

设 $t^*$ 为达到最小操作次数 $\mathrm{OPT}$ 且**字典序最小**的 Lyndon 串。我们按字典序严格递增的顺序 DFS 构造前缀 $t[1..i]$，维护当前周期 $p$、当前修改次数 $c$，以及全局最优解 $\mathrm{ans}$ 和数组 $f[1..n]$（初始化为 $M$，$f[i]$ 记录已访问的长度为 $i$ 的 Lyndon 串的最小代价）：
1. **首字符**：$t^*[1] \in \{\text{'a'}, s[1]\}$ 且 $t^*[1] < \text{'z'}$。
2. **单步候选转移**：在位置 $j \ge 2$，设参考字符 $r = t[j - p]$。按字典序只需尝试：
   - $t[j] = r$（保持周期 $p$）；
   - $t[j] = r + 1$（若 $r < \text{'z'}$，重置 $p \leftarrow j$）；
   - $t[j] = s[j]$（若 $s[j] > r + 1$，零代价重置 $p \leftarrow j$）。
3. **剪枝**：若 $i < n$ 且 $c \ge \mathrm{ans}$ 或 $c \ge f[i]$，直接剪枝返回（由前缀支配引理，若 $c \ge f[i]$ 则此前已有字典序更小且代价不大于 $c$ 的长度为 $i$ 的 Lyndon 前缀，不可能通向 $t^*$）；否则若 $p = i$，更新 $f[i] \leftarrow c$。

#### 3. 跳过零代价复制段达到 $O(n^2)$
若逐字符扩展，零代价复制 $t[k] = t[k-p] = s[k]$ 可能耗时 $\Theta(n)$。预处理两个表：
- $\mathrm{pre}[j]$：不超过 $j$ 且满足 $s[k] \neq \text{'z'}$ 的最大下标 $k$（无则为 $0$）；
- $\mathrm{nxt}[p][j]$：不小于 $j$ 且满足 $s[k] \neq s[k - p]$ 的最小下标 $k$（无则为 $n + 1$）。

DFS 中用栈 $\mathrm{stk}[1..c]$ 按下标递增记录所有 $t[x] \neq s[x]$ 的位置，并维护指针 $\mathrm{it}$ 指向 $\mathrm{stk}$ 中满足 $\mathrm{stk}[\mathrm{it}] + p \ge i + 1$ 的最小位置（每当 $p$ 重置时 $\mathrm{it} \leftarrow 1$）。在状态 $(i, p, \mathrm{it})$ 下，令 $\mathrm{lim}_1 = \mathrm{stk}[\mathrm{it}] + p$（若 $\mathrm{it} \le c$，否则 $n+1$），$\mathrm{lim} = \min(\mathrm{nxt}[p][i+1], \mathrm{lim}_1)$，则区间 $[i+1, \mathrm{lim}-1]$ 可以直接零代价复制。
- **走完整个复制段到达 $\mathrm{lim}$**（仅当 $\mathrm{lim} \le n$）：在位置 $\mathrm{lim}$ 按字典序分支尝试 $r = t[\mathrm{lim} - p]$、$r + 1$（若 $r < \text{'z'}$）和 $s[\mathrm{lim}]$（若 $s[\mathrm{lim}] > r + 1$）。
- **在 $[i+1, \mathrm{lim}-1]$ 内部提前打破周期**：由前缀支配引理，只需在最后一个满足 $s[j] < \text{'z'}$ 的位置 $j_2 = \mathrm{pre}[\mathrm{lim} - 1]$（若 $j_2 \ge i + 1$）将 $t[j_2]$ 设为 $s[j_2] + 1$ 并重置 $p \leftarrow j_2$，且该分支字典序严格大于上述所有分支，放在最后尝试。

每个 $p = i$ 的未剪枝状态都会使 $f[i]$ 严格减小，总数不超过 $nM = O(n\sqrt{n})$；每条连续复制链上势能 $c + \mathrm{it}$ 严格递增且不超过 $2M - 1$，链长不超过 $O(\sqrt{n})$。因此 DFS 总状态数为 $O(nM^2) = O(n^2)$。

### 复杂度分析
- **时间复杂度**：单组数据预处理 $\mathrm{nxt}$ 表与 DFS 均为 $O(n^2)$，总时间复杂度 $O(\sum n^2)$。
- **空间复杂度**：$O(\max n^2)$（使用 `uint16_t` 存储 $\mathrm{nxt}$ 表约占 $18\text{ MB}$）。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 3005;

int n, M, ans;
char s[MAXN], t[MAXN];
int pre_nz[MAXN], f[MAXN], stk[MAXN], top_stk;
uint16_t nxt[MAXN][MAXN];

void dfs(int i, int p, int it) {
    int c = top_stk;
    if (i == n) {
        if (p == n && c < ans) ans = c;
        return;
    }
    if (c >= ans || c >= f[i]) return;
    if (p == i) f[i] = c;

    int lim1 = (it <= c) ? (stk[it] + p) : (n + 1);
    int lim = min((int)nxt[p][i + 1], lim1);

    if (lim <= n) {
        char r = t[lim - p];
        // 1. Copy t[lim] = r
        int nit = (it <= c && stk[it] + p == lim) ? (it + 1) : it;
        if (r != s[lim]) {
            t[lim] = r;
            stk[++top_stk] = lim;
            dfs(lim, p, nit);
            --top_stk;
            t[lim] = s[lim];
        } else {
            dfs(lim, p, nit);
        }
        // 2. Set t[lim] = r + 1
        if (r < 'z') {
            char ch = r + 1;
            if (ch != s[lim]) {
                t[lim] = ch;
                stk[++top_stk] = lim;
                dfs(lim, lim, 1);
                --top_stk;
                t[lim] = s[lim];
            } else {
                dfs(lim, lim, 1);
            }
        }
        // 3. Keep t[lim] = s[lim] if s[lim] > r + 1
        if (s[lim] > r + 1) {
            dfs(lim, lim, 1);
        }
    }

    // 4. Break copy run early at the rightmost non-'z' position in [i+1, lim-1]
    int j2 = pre_nz[lim - 1];
    if (j2 >= i + 1) {
        t[j2] = s[j2] + 1;
        stk[++top_stk] = j2;
        dfs(j2, j2, 1);
        --top_stk;
        t[j2] = s[j2];
    }
}

void solve() {
    cin >> n >> (s + 1);
    if (n == 1) {
        cout << 0 << '\n';
        return;
    }
    int L = max(1, (int)sqrt(n));
    M = L + (n - 2) / L + 2;
    ans = M;
    for (int i = 1; i <= n; ++i) {
        t[i] = s[i];
        f[i] = M;
        pre_nz[i] = (s[i] != 'z') ? i : pre_nz[i - 1];
    }
    for (int p = 1; p < n; ++p) {
        nxt[p][n + 1] = n + 1;
        for (int j = n; j > p; --j) {
            nxt[p][j] = (s[j] != s[j - p]) ? (uint16_t)j : nxt[p][j + 1];
        }
    }
    top_stk = 0;
    if (s[1] != 'a') {
        t[1] = 'a';
        stk[++top_stk] = 1;
        dfs(1, 1, 1);
        --top_stk;
        t[1] = s[1];
    }
    if (s[1] < 'z') {
        dfs(1, 1, 1);
    }
    cout << ans << '\n';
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
