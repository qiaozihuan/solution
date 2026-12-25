该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

每场比赛有两种结果。艾伦的每位朋友每天选一场比赛预测胜者，艾伦只在周六和周日各预测了一场。每猜对一次得一分。判断能否安排所有比赛的结果，使艾伦的分数严格高于每位朋友。

# 思路

艾伦最多得两分。可以直接把他预测的两场比赛都设成猜对。设原本有一组结果能让艾伦获胜。如果艾伦有一场猜错，就翻转这一场的胜者。艾伦多得一分，每位朋友的分数至多也只增加一分，所以原有的领先仍然成立。两场分别做这一步，就能把任意一组获胜方案变成艾伦拿满两分的方案。

艾伦得到两分后，每位朋友要至多猜对一次。这个限制可以拆成两两检查。同一个人如果猜对了不止一次，就一定能从他的预测中找到两条同时正确的。因此只要对每人枚举 $\binom{7}{2}=21$ 对预测，要求每一对至少错一条。

现在用一个布尔变量表示一场比赛的结果，两种胜者对应互为否定的两个文字。把「预测 $u$ 猜对」理解为文字 $u$ 为真，则对于朋友的一对预测 $u,v$，限制就是 2-SAT 子句 $\lnot u\lor\lnot v$。在蕴含图中加入 $u\to\lnot v$ 和 $v\to\lnot u$。艾伦的每条预测 $u$ 必须猜对，单独加边 $\lnot u\to u$ 即可。

对蕴含图求强连通分量。如果一个文字与它的否定在同一个强连通分量，任一方为真都会推出另一方也为真，所以无解。如果所有相反的文字都在不同的分量，可以按缩点图的拓扑序赋值。为每对相反的文字选拓扑序中靠后的那个为真。若某条蕴含 $u\to v$ 从真走到假，那么 $\lnot u$ 在 $u$ 前，$v$ 在 $\lnot v$ 前。边 $u\to v$ 又要求 $u$ 不晚于 $v$，反向否定得到的边 $\lnot v\to\lnot u$ 则要求 $\lnot v$ 不晚于 $\lnot u$，这几个顺序无法同时成立。因此这种赋值满足所有边。代码只需判断有无解，求出分量编号就够了。

读入时用每天的场数做前缀和，把「第几天的第几场」转换成全局比赛编号。对同一场比赛，正数预测用偶数编号，负数预测用相邻的奇数编号，于是异或 $1$ 就能得到相反的文字。

# 复杂度分析

设朋友数为 $n$，七天的总场数为 $m$。蕴涵图有 $2m$ 个顶点与 $42n+2$ 条边。比赛持续的天数固定为 $7$，时间复杂度和空间复杂度均为 $O(n+m)$。

# 参考代码

```cpp
#include <algorithm>
#include <array>
#include <cstdlib>
#include <iostream>
#include <vector>
using namespace std;

vector<vector<int>> adj;
vector<int> dfn, low, comp, stk;
vector<char> inStack;
int timer = 0, components = 0;

// 用 Tarjan 求强连通分量。栈里存已访问且分量还未确定的点。
void tarjan(int u) {
    dfn[u] = low[u] = ++timer;
    stk.push_back(u);
    inStack[u] = true;
    for (int v : adj[u]) {
        if (!dfn[v]) {
            tarjan(v);
            low[u] = min(low[u], low[v]);
        } else if (inStack[v]) {
            low[u] = min(low[u], dfn[v]);
        }
    }
    if (low[u] == dfn[u]) {
        ++components;
        while (true) {
            int v = stk.back();
            stk.pop_back();
            inStack[v] = false;
            comp[v] = components;
            if (u == v) break;
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    const int days = 7;
    int n;
    cin >> n;
    array<int, days + 1> offset{};
    for (int d = 0; d < days; ++d) {
        int count;
        cin >> count;
        offset[d + 1] = offset[d] + count;
    }
    int vertices = 2 * offset[days];
    adj.resize(vertices);
    dfn.resize(vertices);
    low.resize(vertices);
    comp.resize(vertices);
    inStack.resize(vertices);
    auto readLiteral = [&](int d) {
        int bet;
        cin >> bet;
        int match = offset[d] + abs(bet) - 1;
        return 2 * match + (bet < 0);
    };
    for (int k = 0; k < n; ++k) {
        array<int, days> lit;
        for (int d = 0; d < days; ++d) lit[d] = readLiteral(d);
        for (int i = 0; i < days; ++i) {
            for (int j = i + 1; j < days; ++j) {
                adj[lit[i]].push_back(lit[j] ^ 1);
                adj[lit[j]].push_back(lit[i] ^ 1);
            }
        }
    }
    for (int d = 5; d < days; ++d) {
        int lit = readLiteral(d);
        adj[lit ^ 1].push_back(lit);
    }
    for (int u = 0; u < vertices; ++u) {
        if (!dfn[u]) tarjan(u);
    }
    for (int u = 0; u < vertices; u += 2) {
        if (comp[u] == comp[u + 1]) {
            cout << "impossible\n";
            return 0;
        }
    }
    cout << "possible\n";
    return 0;
}
```
