该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

第 $i$ 天先按后进先出的顺序解雇 $f_i$ 人，再招聘 $h_i$ 人。当天的解雇和招聘由同一名人事职员负责。每位被解雇的员工，入职和离职当天的负责人必须不同。求最少需要多少名人事职员，并安排每天的负责人。

# 思路

一名员工在第 $i$ 天入职、第 $j$ 天离职，就要求这两天的负责人不同。把每天作为一个顶点，把每条这样的约束作为一条无向边，任务就是找一种颜色数最少的合法染色。同一天招聘的人可以作为一个批次压栈，只记录招聘日期和剩余人数。每天从栈顶批次扣减人数，一次扣减对应一条边。扣减后，要么有一个批次被完全弹出，要么当天的解雇已经完成，所以总共只连 $O(n)$ 条边。一天内同一批次只会被扣减一次，图中也就没有重边。

后进先出还限制了边的形状。假设有两条边 $(a,b)$ 和 $(c,d)$，并且 $a<c<b<d$。第 $c$ 天招聘、第 $d$ 天离职的那位员工，在第 $b$ 天仍在职。由于他比第 $a$ 天入职的人更晚压入栈，第 $b$ 天无法越过他去解雇第 $a$ 天入职的人，这和边 $(a,b)$ 的存在矛盾。因此两条边的端点不会交错。

这个性质在删去任意若干顶点后仍成立，并且能保证剩下的图中总有一个度数至多为 $2$ 的顶点。把剩余顶点按日期排列，将连接非相邻顶点且不连接首尾的边称为弦。若没有弦，顶点只能有排序中紧邻两侧的邻居，首尾还可以相连，最大度数也是 $2$。若有弦，选一条夹着的顶点最少的弦，再看夹在其中的一个顶点。它连向这条弦外侧的顶点时会产生端点交错。如果它连向弦内部或端点上的一个非相邻顶点，新边就会是一条夹着更少顶点的弦。两种情形都不可能，故这个顶点至多连两个紧邻的点。

于是可以把当前度数至多为 $2$ 的顶点放进队列，逐个删除，并同步更新邻居的度数。上述结论保证最终能删完。逆序放回时，每个顶点已经染色的邻居，恰好是当初删它时仍留在图中的邻居，最多只有两个。三种颜色里总能选出一种与它们不同的颜色。

现在只需区分最少颜色数是 $1$、$2$ 还是 $3$。图没有边时，所有天可以由同一人负责。图有边时，先用 BFS 在每个连通块中试做二染色。用两种颜色时，一条边上两端的颜色必须相反，因此一个顶点定色后，连通块内所有传播出的颜色均被确定。整个连通块交换两种颜色也无法消除冲突。二染色成功就用两名职员，失败就按上述度数删除顺序回填三种颜色。

# 复杂度分析

设边数为 $m$。栈模拟、二染色、按度数删除和逆序回填合计耗时 $O(n+m)$，空间复杂度也是 $O(n+m)$。由 $m=O(n)$，两者都为 $O(n)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

bool colorTwo(const vector<vector<int>>& g, vector<int>& col) {
    for (int s = 0; s < static_cast<int>(g.size()); ++s) {
        if (col[s]) continue;
        queue<int> q;
        q.push(s);
        col[s] = 1;
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (int v : g[u]) {
                if (col[v] == col[u]) return false;
                if (!col[v]) {
                    col[v] = 3 - col[u];
                    q.push(v);
                }
            }
        }
    }
    return true;
}

void colorThree(const vector<vector<int>>& g, vector<int>& col) {
    int n = static_cast<int>(g.size());
    vector<int> deg(n), order;
    queue<int> q;
    for (int u = 0; u < n; ++u) {
        deg[u] = static_cast<int>(g[u].size());
        if (deg[u] <= 2) q.push(u);
    }
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        deg[u] = -1;
        order.push_back(u);
        for (int v : g[u]) {
            if (deg[v] >= 0 && --deg[v] == 2) q.push(v);
        }
    }

    // 逆序回填时，已染色邻居正是删除时仍存在的邻居。
    fill(col.begin(), col.end(), 0);
    for (auto it = order.rbegin(); it != order.rend(); ++it) {
        int u = *it;
        bool used[4] = {};
        for (int v : g[u]) used[col[v]] = true;
        for (int c = 1; c <= 3; ++c) {
            if (!used[c]) {
                col[u] = c;
                break;
            }
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<vector<int>> g(n);
    vector<pair<int, int>> batches;
    bool hasEdge = false;
    for (int i = 0; i < n; ++i) {
        int f, h;
        cin >> f >> h;
        while (f > 0) {
            auto& [j, left] = batches.back();
            g[i].push_back(j);
            g[j].push_back(i);
            hasEdge = true;
            int take = min(f, left);
            f -= take;
            left -= take;
            if (left == 0) batches.pop_back();
        }
        if (h > 0) batches.emplace_back(i, h);
    }

    int ans = 1;
    vector<int> col(n);
    if (!hasEdge) {
        fill(col.begin(), col.end(), 1);
    } else if (colorTwo(g, col)) {
        ans = 2;
    } else {
        ans = 3;
        colorThree(g, col);
    }
    cout << ans << '\n';
    for (int i = 0; i < n; ++i) {
        cout << col[i] << (i + 1 == n ? '\n' : ' ');
    }
}
```
