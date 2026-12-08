---
contest: "4th UCup Semifinals (+244)"
qoj_id: "4576-D"
tier: "silver"
topic: "交互/图论"
url: "https://qoj.ac/contest/4576"
status: "todo"
---

# 4576-D. Guess the Graph

- **来源**：4th UCup Semifinals (+244)（[QOJ 原题场次](https://qoj.ac/contest/4576)）
- **分级**：🥈 银牌题
- **核心考点**：交互/图论

---

**时间限制**：1 秒

**这是一道交互题。**

小青鱼有一张隐藏的 $n$ 个顶点的简单无向图，顶点编号从 $1$ 到 $n$。你知道 $n$ 的值，但你不知道任何一条边。小青鱼非常喜欢“割”的概念。对于一个顶点集合 $S$，令 $\operatorname{cut}(S)$ 表示恰好有一个端点在 $S$ 中的边的数量。

小青鱼允许你通过询问来比较割的大小。在一次询问中，你选择两个顶点集合 $S_1$ 和 $S_2$。小青鱼会告诉你 $\operatorname{cut}(S_1)$ 是小于、等于还是大于 $\operatorname{cut}(S_2)$。

你大概能猜到接下来的要求会是还原整张图，但这次任务更简单。小青鱼给你一个顶点 $u$，他希望你在至多 $n + 10$ 次询问内找出所有与 $u$ 相邻的顶点。

### 输入格式

输入第一行包含两个整数 $n$ 和 $u$（$1 \le n \le 1000$，$1 \le u \le n$），分别表示顶点数和给定的顶点编号。随后交互开始。

### 交互协议

要发起一次询问，输出一行，格式如下：

```text
? s1 s2
```

其中 $s_1$ 和 $s_2$ 是长度为 $n$、仅由字符 `0` 和 `1` 组成的字符串。对于每个 $j \in \{1, 2\}$，顶点 $i$ 属于 $S_j$ 当且仅当 $s_j$ 的第 $i$ 个字符为 `1`。集合可以为空，可以重叠，也可以相同。

作为询问的回复，你会读入单个字符 `<`、`=` 或 `>`，分别表示 $\operatorname{cut}(S_1)$ 小于、等于或大于 $\operatorname{cut}(S_2)$。你必须保证询问次数不超过 $n + 10$。

要报告答案，输出一行，格式如下：

```text
! k v1 v2 ... vk
```

其中 $k$（$0 \le k \le n - 1$）是与 $u$ 相邻的顶点数量，$v_1, v_2, \dots, v_k$ 是这些顶点互不相同的编号，顺序任意。如果 $k = 0$，则输出 `! 0`。报告答案不计入询问次数。报告答案后，你的程序必须立即终止。

在输出询问或报告答案后，不要忘记输出换行符并刷新输出缓冲区。如果你发起了非法询问或超过了询问次数限制，交互器将关闭输入流，你的程序必须终止。

在本题中，交互器是**自适应的（adaptive）**。这意味着图可能会根据你的询问动态改变，只要它不与之前的任何回复矛盾即可。你的答案必须对所有与你收到的全部回复一致的图都正确。

### 样例交互 1

| 读入（Read） | 输出（Write） |
| :--- | :--- |
| `4 1` | |
| | `? 0000 1000` |
| `<` | |
| | `? 0100 1100` |
| `=` | |
| | `? 0010 1010` |
| `<` | |
| | `? 0001 1001` |
| `=` | |
| | `! 2 2 4` |

#### 样例解释

与样例交互一致的一张图包含边 $(1, 2)$、$(1, 4)$ 和 $(2, 3)$。

**测试工具说明**：附件中提供了测试工具以帮助选手开发和测试解答。使用 `-h` 选项运行该工具可查看使用说明。该工具会检查交互过程和报告的答案，但不会强制限制时间或内存。测试工具在交互过程中使用输入文件中指定的固定图，而官方交互器是自适应的。通过测试工具的测试并不能保证你的解答能通过官方交互器。

---

## 题解

### 核心思路

记顶点集 $V = \{1, 2, \dots, n\}$，$N(u)$ 为与 $u$ 相邻的顶点集合，$d = |N(u)|$。对任意不包含 $u$ 的顶点子集 $S \subseteq V \setminus \{u\}$，定义询问 $Q(S)$ 为比较 $\operatorname{cut}(S)$ 与 $\operatorname{cut}(S \cup \{u\})$，即查询 $(S, S \cup \{u\})$。

将 $u$ 加入 $S$ 时，不与 $u$ 关联的边对割的贡献不变；与 $u$ 相连且另一端点在 $S$ 中的边从割中消失（贡献 $-1$）；与 $u$ 相连且另一端点不在 $S$ 中的边新进入割（贡献 $+1$）。因此：

$$\operatorname{cut}(S \cup \{u\}) - \operatorname{cut}(S) = (d - |N(u) \cap S|) - |N(u) \cap S| = d - 2|N(u) \cap S|$$

于是 $Q(S)$ 返回 `<`、`=`、`>` 分别等价于 $2|N(u) \cap S|$ **小于**、**等于**、**大于** $d$（注意：`cut(S) < cut(S \cup {u})` 即差值 $> 0 \iff 2|N(u) \cap S| < d$），且完全与不关联 $u$ 的边无关。

**算法步骤**：
1. 先询问 $Q(\emptyset)$：由于 $2|N(u) \cap \emptyset| = 0 \le d$，若返回 `=` 则 $d = 0$，直接输出 `! 0` 结束。
2. 否则返回 `<`，说明 $d \ge 1$。将 $V \setminus \{u\}$ 的 $m = n - 1$ 个顶点排成序列 $v_1, v_2, \dots, v_m$，记前缀 $P_i = \{v_1, \dots, v_i\}$。初始满足 $2|N(u) \cap P_0| = 0 < d < 2d = 2|N(u) \cap P_m|$。
3. 在 $[L, R] = [0, m]$ 上二分，维持不变式 $2|N(u) \cap P_L| < d < 2|N(u) \cap P_R|$：只要 $R - L > 1$，取 $\text{mid} = \lfloor (L + R) / 2 \rfloor$ 询问 $Q(P_{\text{mid}})$：
   - 返回 `<`：$L \leftarrow \text{mid}$；
   - 返回 `>`：$R \leftarrow \text{mid}$；
   - 返回 `=`：立刻停止二分。
4. 二分结束后分两种情况逐一判定每个点：
   - **情况 1（遇到 `=`）**：记 $S = P_{\text{mid}}$，满足 $2|N(u) \cap S| = d$。
     - 对每个 $v \in S$，询问 $Q(S \setminus \{v\})$：若 $v \in N(u)$ 则 $2|N(u) \cap (S \setminus \{v\})| - d = -2$（返回 `<`），否则为 $0$（返回 `=`）。
     - 对每个 $v \notin S$，询问 $Q(S \cup \{v\})$：若 $v \in N(u)$ 则差值为 $+2$（返回 `>`），否则为 $0$（返回 `=`）。
   - **情况 2（未遇到 `=`，结束于 $R = L + 1$）**：记 $S = P_L, w = v_{L+1}, S' = P_{L+1} = S \cup \{w\}$。由于相邻前缀交集大小最多增 $1$，必有 $w \in N(u)$ 且 $2|N(u) \cap S| = d - 1$、$2|N(u) \cap S'| = d + 1$。
     - 直接将 $w$ 加入答案；
     - 对每个 $v \in S$，询问 $Q(S' \setminus \{v\})$：若 $v \in N(u)$ 则差值为 $-1$（返回 `<`），否则为 $+1$（返回 `>`）。
     - 对每个 $v \notin S'$，询问 $Q(S \cup \{v\})$：若 $v \in N(u)$ 则差值为 $+1$（返回 `>`），否则为 $-1$（返回 `<`）。

所有推导仅依赖历史回复的代数关系，即使面对自适应交互器也严格成立。总询问次数不超过 $1 + \lceil \log_2(n - 1) \rceil + (n - 1) \le n + 10$（$n \le 1000$）。

### 复杂度分析
- **时间复杂度**：$O(n^2)$，共 $O(n)$ 次询问，每次构造长度为 $n$ 的字符串。
- **空间复杂度**：$O(n)$。

### 参考代码（C++）
```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, u;
    if (!(cin >> n >> u)) return 0;

    auto ask = [&](const vector<int>& in_s) -> char {
        string s1(n, '0'), s2(n, '0');
        for (int i = 1; i <= n; ++i) {
            if (in_s[i]) {
                s1[i - 1] = '1';
                s2[i - 1] = '1';
            }
        }
        s2[u - 1] = '1';
        cout << "? " << s1 << ' ' << s2 << endl;
        char res;
        cin >> res;
        return res;
    };

    vector<int> cur(n + 1, 0);
    if (ask(cur) == '=') {
        cout << "! 0" << endl;
        return 0;
    }

    vector<int> v;
    v.reserve(n - 1);
    for (int i = 1; i <= n; ++i) {
        if (i != u) v.push_back(i);
    }
    int m = (int)v.size();
    int L = 0, R = m, eq_pos = -1;

    while (R - L > 1) {
        int mid = (L + R) / 2;
        fill(cur.begin(), cur.end(), 0);
        for (int i = 0; i < mid; ++i) cur[v[i]] = 1;
        char res = ask(cur);
        if (res == '=') {
            eq_pos = mid;
            break;
        } else if (res == '<') {
            L = mid;
        } else {
            R = mid;
        }
    }

    vector<int> ans;
    if (eq_pos != -1) {
        fill(cur.begin(), cur.end(), 0);
        for (int i = 0; i < eq_pos; ++i) cur[v[i]] = 1;
        for (int i = 0; i < eq_pos; ++i) {
            cur[v[i]] = 0;
            if (ask(cur) == '<') ans.push_back(v[i]);
            cur[v[i]] = 1;
        }
        for (int i = eq_pos; i < m; ++i) {
            cur[v[i]] = 1;
            if (ask(cur) == '>') ans.push_back(v[i]);
            cur[v[i]] = 0;
        }
    } else {
        // S = P_L, w = v[L], S' = P_{L+1}
        ans.push_back(v[L]);
        fill(cur.begin(), cur.end(), 0);
        for (int i = 0; i <= L; ++i) cur[v[i]] = 1;
        for (int i = 0; i < L; ++i) {
            cur[v[i]] = 0;
            if (ask(cur) == '<') ans.push_back(v[i]);
            cur[v[i]] = 1;
        }
        cur[v[L]] = 0; // now cur = S
        for (int i = L + 1; i < m; ++i) {
            cur[v[i]] = 1;
            if (ask(cur) == '>') ans.push_back(v[i]);
            cur[v[i]] = 0;
        }
    }

    cout << "! " << ans.size();
    for (int x : ans) cout << ' ' << x;
    cout << endl;
    return 0;
}
```


