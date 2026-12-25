该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定一个长度为 $n$ 的标签序列。一次操作选出若干互不相同的位置，并让每个位置取来下一个位置的原标签，最后一个位置取第一个位置的原标签。求把标签排成非递减顺序所需的最少操作数，并给出操作序列。

# 思路

要整理错位的位置 $i$，就得让它在操作序列中的下一个位置持有它所需的标签。设当前序列为 $a$，排序后为 $b$。对每个错位的位置 $i$，从 $a_i$ 向 $b_i$ 连一条编号为 $i$ 的有向边。一旦把几条边首尾接成一个环，边的终点就等于下一条边的起点，照着边的编号做一次操作，环上的位置都能拿到所需的花。

初始和目标序列里，每种标签的总数一致。去掉已经正确的位置时，又各去掉一个相同的标签。因此图中每种标签的入度等于出度，每个含边的弱连通块都有欧拉回路，可以用一次操作整理其中的全部位置。如果只有一个这样的块，一次就能完成。如果有多个块，一次操作无法整理所有位置，因为这次操作的所有位置对应的边必须首尾相接，必然落在同一块里。已经正确的位置对应自环，加入操作也无法把两个块接起来。

设共有 $r$ 个含边的块，用欧拉回路为每块得到一个位置序列，第 $i$ 块的首位置记为 $s_i$。当 $r\ge 2$ 时，先仅对 $s_1,\ldots,s_r$ 做一次操作。原来在 $s_i$ 的花会移到 $s_{i-1}$，其中令 $s_0=s_r$。接着按块号从大到小，把各块原有的位置序列拼接起来，作为第二次操作。

在拼接后的序列中，块内每个非尾位置仍从自己原来的下一位置取花。取花的下一个位置位于块内第二个位置或更靠后，第一次操作只移动了块首的花。第 $i$ 块的尾位置原本要从 $s_i$ 取花，现在要从 $s_{i-1}$ 取。恰好拼接的下一个位置就是 $s_{i-1}$，所以尾位置也能获得所需标签。这样多个块时两次足够。图中没有边时，原序列已经有序，直接输出 $0$。

实现时先统计各标签的数量，再按标签升序扫描目标序列并建图。对每个含边的块，用 Hierholzer 算法不断沿未使用的边递归，回溯时记录边对应的位置，记录倒过来就是欧拉回路的位置序列。

# 复杂度分析

标签均在 $[1,n]$，统计与还原目标顺序可以线性完成。图里至多有 $n$ 条边，递归遍历和序列拼接也只需线性时间。时间复杂度为 $O(n)$，空间复杂度为 $O(n)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Edge {
    int to, pos;
};

// 沿每条边走一次，回溯时倒序收集欧拉回路上的位置。
void dfs(int u, vector<vector<Edge>>& adj, vector<int>& cycle) {
    while (!adj[u].empty()) {
        auto [v, pos] = adj[u].back();
        adj[u].pop_back();
        dfs(v, adj, cycle);
        cycle.push_back(pos);
    }
}

void print(const vector<int>& v) {
    cout << v.size() << '\n';
    for (int i = 0; i < int(v.size()); ++i) {
        cout << v[i] << (i + 1 == int(v.size()) ? '\n' : ' ');
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> a(n + 1), cnt(n + 1);
    for (int i = 1; i <= n; ++i) {
        cin >> a[i];
        ++cnt[a[i]];
    }

    vector<vector<Edge>> adj(n + 1);
    int pos = 1;
    for (int tag = 1; tag <= n; ++tag) {
        for (int j = 0; j < cnt[tag]; ++j, ++pos) {
            if (a[pos] != tag) {
                adj[a[pos]].push_back({tag, pos});
            }
        }
    }

    vector<vector<int>> cycles;
    for (int tag = 1; tag <= n; ++tag) {
        if (!adj[tag].empty()) {
            cycles.emplace_back();
            dfs(tag, adj, cycles.back());
            reverse(cycles.back().begin(), cycles.back().end());
        }
    }

    int r = int(cycles.size());
    cout << min(r, 2) << '\n';
    if (r == 1) {
        print(cycles[0]);
    }
    if (r >= 2) {
        vector<int> reps, merged;
        for (const auto& cycle : cycles) {
            reps.push_back(cycle.front());
        }
        // 首位置的花向前移动一组，所以沿相反的组序拼接各段。
        for (int i = r - 1; i >= 0; --i) {
            merged.insert(merged.end(), cycles[i].begin(), cycles[i].end());
        }
        print(reps);
        print(merged);
    }
    return 0;
}
```
