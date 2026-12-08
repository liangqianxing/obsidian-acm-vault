---
contest: "3rd UCup S15: Chengdu (+281)"
qoj_id: "1821-C"
tier: "gold"
topic: "交互、博弈搜索、BFS"
url: "https://qoj.ac/contest/1821"
status: "todo"
---

# 1821-C. 中国象棋 (Chinese Chess)

- **来源**：3rd UCup S15: Chengdu (+281)（[QOJ 原题场次](https://qoj.ac/contest/1821)）
- **分级**：🥇 金牌题
- **核心考点**：交互、博弈搜索、BFS

---

- **时间限制**：1 second
- **内存限制**：1024 megabytes

### 题目描述

**这是一道交互题。**

中国象棋是一种在中国非常流行的双人策略棋类游戏。中国象棋棋盘有 $10$ 行和 $9$ 列。我们用 $(r, c)$（$0 \le r \le 9, 0 \le c \le 8$）表示从下往上第 $r$ 行、从左往右第 $c$ 列的点。

本题中有六种棋子：将/帅（King）、士/仕（Mandarin）、车（Rook）、马（Knight）、象/相（Bishop）和兵/卒（Pawn）。注意不考虑炮。此外，所有棋子都可以在棋盘上的任意位置移动，这与原版规则略有不同。每种棋子的移动规则如下（假设当前位置为 $(r, c)$）：

| 棋子 | 符号 | 一步可到达的位置 |
| :--- | :---: | :--- |
| 将/帅 (King) | `J` | $(r+1, c),\ (r-1, c),\ (r, c+1),\ (r, c-1)$ |
| 士/仕 (Mandarin) | `S` | $(r+1, c+1),\ (r+1, c-1),\ (r-1, c+1),\ (r-1, c-1)$ |
| 车 (Rook) | `C` | 所有满足 $r' = r$ 或 $c' = c$ 的 $(r', c')$，不包括 $(r, c)$ 本身 |
| 马 (Knight) | `M` | $(r+2, c+1),\ (r+2, c-1),\ (r-2, c+1),\ (r-2, c-1),$ <br> $(r+1, c+2),\ (r+1, c-2),\ (r-1, c+2),\ (r-1, c-2)$ |
| 象/相 (Bishop) | `X` | $(r+2, c+2),\ (r+2, c-2),\ (r-2, c+2),\ (r-2, c-2)$ |
| 兵/卒 (Pawn) | `B` | 若 $r \le 4$，为 $(r+1, c)$；否则为 $(r+1, c),\ (r, c+1),\ (r, c-1)$ |

当然，棋子不能移出棋盘边界。现在你已经理解了规则，让我们来玩一个游戏。

我在棋盘上放置了一枚棋子，你看不到它的位置和类型。不过，我会给你一个包含 $n$ 个可能位置的集合 $A$，这枚棋子可能位于其中之一。你的目标是用最少的询问次数确定这枚棋子的类型。每次询问，你可以选择棋盘上的一个位置，我会告诉你这枚棋子移动到该位置所需的最少步数，或者告诉你这枚棋子无法到达该位置。

很有趣，不是吗？更有趣的是，我其实在暗中与你博弈。实话告诉你，虽然集合 $A$ 是固定的，但我从一开始并没有固定这枚棋子的类型和位置。我的策略是：在不与已给出信息矛盾的前提下，调整对你每次询问的回答，以最大化你所需的询问次数。在双方都采取最优策略的情况下，你的询问次数 $m$ 实际上是确定的。我相信你足够聪明，能够算出来。游戏开始吧！

### 交互协议

首先，你需要从标准输入读取一个整数 $n$（$1 \le n \le 90$），表示集合 $A$ 的大小。

接下来读取 $n$ 行，每行包含两个整数 $r$ 和 $c$，表示集合 $A$ 中的一个位置。保证所有位置互不相同。

读取这 $n + 1$ 行之后，你需要向标准输出输出一个整数 $m$，表示询问次数。如果你输出的 $m$ 不正确，你将获得 `Wrong answer` 的判定。随后你必须进行恰好 $m$ 次询问。

要进行一次询问，在一行中输出 `? r c`（$0 \le r \le 9, 0 \le c \le 8$）。然后你需要从标准输入读取一个整数，表示棋子到达所选位置所需的最少步数，如果无法到达则为 $-1$。如果你的程序发出了无效询问或超过了询问次数，交互器将立即终止，你将获得 `Wrong answer` 的判定。

要输出你对棋子类型的猜测，你需要输出 `! ch`，其中 `ch` 是题目描述中所示代表该棋子的符号。

在每次输出询问或答案（包括输出 $m$ 和棋子类型）后，不要忘记输出换行符 `\n` 并刷新输出缓冲区。可以使用：
- C++：`fflush(stdout)` 或 `cout.flush()`；
- Java：`System.out.flush()`；
- Python：`stdout.flush()`。

### 样例

**样例 1**
```
标准输入          标准输出
1
9 0
                  1
                  ? 3 6
6
                  ! S
```

**样例 2**
```
标准输入          标准输出
4
2 1
2 3
2 5
2 7
                  2
                  ? 0 0
3
                  ? 2 0
1
                  ! J
```

### 样例解释

对于第一个样例，六种棋子从位置 $(9, 0)$ 移动到 $(3, 6)$ 所需的步数如下：

| 棋子 | 将/帅 (`J`) | 士/仕 (`S`) | 车 (`C`) | 马 (`M`) | 象/相 (`X`) | 兵/卒 (`B`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 步数 | $12$ | $6$ | $2$ | $4$ | $3$ | $-1$ |

因此，你只需要进行 $1$ 次询问即可确定答案。

---

## 题解

### 核心思路

1. **预处理距离矩阵**：
   棋盘共有 $10 \times 9 = 90$ 个格点，棋子共有 $6$ 种（`J`, `S`, `C`, `M`, `X`, `B`）。由于棋盘上只有这一枚棋子，马和象均不存在“蹩马腿/塞象眼”的限制；兵/卒在 $r \le 4$ 时只能向上走一步，在 $r \ge 5$ 时可向上/左/右走一步；车一步可达同行或同列任意其他格点。
   对每种棋子、每个起点做一次 BFS，预处理出 $d[\text{type}][u][v]$ 表示类型为 $\text{type}$ 的棋子从 $u$ 到 $v$ 的最少步数（不可达记为 $-1$）。

2. **博弈模型与迭代加深搜索（IDS）**：
   将每一种可能的 `(位置, 类型)` 视为一个状态，初始状态集合为 $S = \{(u, \text{type}) \mid u \in A,\ \text{type} \in \{0..5\}\}$。
   每次询问一个格点 $v \in [0, 89]$，交互器会根据距离 $d[\text{type}][u][v]$ 将 $S$ 划分为若干非空等价类（子集）$S_1, S_2, \dots, S_k$，并选择最坏的一个子集继续博弈。当某个子集中所有状态的棋子类型相同时，即可确定答案。

   关键观察：**即使 $A$ 包含全部 $90$ 个格点，在最优策略下也至多需要 $3$ 次询问即可确定棋子类型！**
   因此我们可以采用迭代加深搜索，依次检验 `limit = 1, 2, 3` 是否可行：
   - 当 `limit == 1` 时，无需递归，直接枚举格点 $v$，检查按距离分桶后是否每个桶内都只包含同一种棋子类型。
   - 当 `limit == 2` 或 `3` 时，枚举询问格点 $v$，将 $S$ 按距离分桶（若只分出 $1$ 个桶则无效跳过），对每个包含超过 $1$ 种类型的子集递归调用 `check(sub, limit - 1)`。若所有子集都成功，则找到了可行解并记录最优询问点 $v$。

3. **交互执行**：
   先通过搜索求出最小步数 $m$ 并输出；随后循环 $m$ 次：输出当前状态集合 $S$ 对应的最优询问点 $v$，读入交互器返回的距离 $ans$，将 $S$ 过滤为满足 $d[\text{type}][u][v] = ans$ 的状态，并用剩余步数 $m - 1$ 递归确定下一步询问点。最后 $S$ 中所有状态的棋子类型必唯一，输出即可。

### 复杂度分析
- **时间复杂度**：预处理 BFS 为 $O(6 \times 90^2)$；由于最优步数不超过 $3$，且 `limit = 1` 只需线性扫描分桶，加上合法性剪枝，单次搜索在毫秒级即可完成（最坏 $O(90^2 \cdot |S|)$）。
- **空间复杂度**：$O(6 \times 90^2)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

const char TYPES[6] = {'J', 'S', 'C', 'M', 'X', 'B'};
int dist_mat[6][90][90];

inline int id(int r, int c) { return r * 9 + c; }

void precompute() {
    memset(dist_mat, -1, sizeof(dist_mat));
    for (int t = 0; t < 6; ++t) {
        for (int s = 0; s < 90; ++s) {
            queue<int> q;
            dist_mat[t][s][s] = 0;
            q.push(s);
            while (!q.empty()) {
                int u = q.front();
                q.pop();
                int r = u / 9, c = u % 9;
                auto add = [&](int nr, int nc) {
                    if (nr >= 0 && nr < 10 && nc >= 0 && nc < 9) {
                        int v = id(nr, nc);
                        if (dist_mat[t][s][v] == -1) {
                            dist_mat[t][s][v] = dist_mat[t][s][u] + 1;
                            q.push(v);
                        }
                    }
                };
                if (t == 0) { // J: King
                    add(r + 1, c); add(r - 1, c); add(r, c + 1); add(r, c - 1);
                } else if (t == 1) { // S: Mandarin
                    add(r + 1, c + 1); add(r + 1, c - 1);
                    add(r - 1, c + 1); add(r - 1, c - 1);
                } else if (t == 2) { // C: Rook
                    for (int nr = 0; nr < 10; ++nr) if (nr != r) add(nr, c);
                    for (int nc = 0; nc < 9; ++nc) if (nc != c) add(r, nc);
                } else if (t == 3) { // M: Knight
                    const int dr[8] = {2, 2, -2, -2, 1, 1, -1, -1};
                    const int dc[8] = {1, -1, 1, -1, 2, -2, 2, -2};
                    for (int k = 0; k < 8; ++k) add(r + dr[k], c + dc[k]);
                } else if (t == 4) { // X: Bishop
                    add(r + 2, c + 2); add(r + 2, c - 2);
                    add(r - 2, c + 2); add(r - 2, c - 2);
                } else { // B: Pawn
                    add(r + 1, c);
                    if (r >= 5) { add(r, c + 1); add(r, c - 1); }
                }
            }
        }
    }
}

struct State {
    int pos, type;
};

int type_mask(const vector<State>& S) {
    int mask = 0;
    for (auto& st : S) mask |= (1 << st.type);
    return mask;
}

bool can_solve(const vector<State>& S, int limit, int& best_v) {
    int mask = type_mask(S);
    if (__builtin_popcount(mask) <= 1) {
        best_v = 0;
        return true;
    }
    if (limit == 0) return false;

    for (int v = 0; v < 90; ++v) {
        int bmask[25] = {0};
        if (limit == 1) {
            bool ok = true;
            for (auto& st : S) {
                int d = dist_mat[st.type][st.pos][v] + 1;
                bmask[d] |= (1 << st.type);
                if (__builtin_popcount(bmask[d]) > 1) {
                    ok = false;
                    break;
                }
            }
            if (ok) {
                best_v = v;
                return true;
            }
        } else {
            vector<State> buckets[25];
            int non_empty = 0;
            for (auto& st : S) {
                int d = dist_mat[st.type][st.pos][v] + 1;
                if (buckets[d].empty()) non_empty++;
                buckets[d].push_back(st);
                bmask[d] |= (1 << st.type);
            }
            if (non_empty <= 1) continue;
            bool ok = true;
            for (int d = 0; d < 25; ++d) {
                if (__builtin_popcount(bmask[d]) > 1) {
                    int dummy;
                    if (!can_solve(buckets[d], limit - 1, dummy)) {
                        ok = false;
                        break;
                    }
                }
            }
            if (ok) {
                best_v = v;
                return true;
            }
        }
    }
    return false;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    precompute();

    int n;
    if (!(cin >> n)) return 0;
    vector<State> S;
    for (int i = 0; i < n; ++i) {
        int r, c;
        cin >> r >> c;
        int u = id(r, c);
        for (int t = 0; t < 6; ++t) S.push_back({u, t});
    }

    int m = 0, first_v = 0;
    for (int lim = 0; lim <= 4; ++lim) {
        if (can_solve(S, lim, first_v)) {
            m = lim;
            break;
        }
    }

    cout << m << "\n" << flush;

    int rem = m, cur_v = first_v;
    while (rem > 0) {
        cout << "? " << (cur_v / 9) << " " << (cur_v % 9) << "\n" << flush;
        int d;
        cin >> d;
        vector<State> next_S;
        for (auto& st : S) {
            if (dist_mat[st.type][st.pos][cur_v] == d) {
                next_S.push_back(st);
            }
        }
        S.swap(next_S);
        rem--;
        if (rem > 0) {
            can_solve(S, rem, cur_v);
        }
    }

    cout << "! " << TYPES[S[0].type] << "\n" << flush;
    return 0;
}
```
