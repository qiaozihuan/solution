### 题意简述

工厂是一个带大小写字母标记的确定有限自动机。每条从初始站点 $1$ 到包装站点的路径都会产生一个字符串。若两个不同字符串删除全部小写字母后相同，就称它们无法区分。

需要判断是否存在这样的一对字符串；如果存在，求两者长度之和的最小值。

### 思路

把一个字符串按大写字母分段，可以写成

$$
l_0C_1l_1C_2\cdots C_kl_k,
$$

其中每个 $C_i$ 是大写字母，每个 $l_i$ 是只含小写字母的字符串。

两个字符串删除小写字母后相同，当且仅当它们的大写字母序列完全相同；它们作为原字符串也相同，当且仅当对应的每一段 $l_i$ 也相同。

因此，可以同时在自动机中走两条路径。遇到大写字母时，两边必须同时经过标记相同的大写字母；在相邻两个大写字母之间，则比较两边的小写字符串。

只记录“两条字符串是否已经不同”还不够。例如，左边先读取一个 `a`，右边随后也读取一个 `a`，此时两个小写块仍有可能相同，不能在第一次单边移动时就永久判定它们不同。

为此，最短路状态除了记录两边所在的站点 $u,v$，还记录下面四种模式：

- `SAME`：此前的字符串相同，当前小写块已经比较的部分也相同；
- `DIFF`：已经确认两个字符串不同；
- `LEND`：此前相同，但当前左侧小写块已经结束，右侧已经多出至少一个小写字母；
- `REND`：此前相同，但当前右侧小写块已经结束，左侧已经多出至少一个小写字母。

`LEND` 和 `REND` 中已经出现了长度差，但结束的一侧必须保持不动，直到两边同步读取下一个大写字母。否则，如果允许它继续读取小写字母，刚才用来证明长度不同的块划分就会失效。

状态 $(u,v,\text{mode})$ 的转移如下，边权等于这次给两个字符串增加的总长度：

- 两边都有同一个大写字母 $C$ 的转移时，可以同时经过它，代价为 $2$。`SAME` 仍为 `SAME`，其余三种模式都变为 `DIFF`。
- 在 `SAME` 中，两边可以同时读取一个小写字母。若字母相同，仍为 `SAME`；若不同，变为 `DIFF`。代价均为 $2$。
- 在 `SAME` 中，也可以只让一边读取一个小写字母。这表示另一边的小写块已经结束，分别进入 `REND` 或 `LEND`，代价为 $1$。
- 在 `LEND` 中只能让右边继续读取小写字母；在 `REND` 中只能让左边继续读取，代价为 $1$。
- 在 `DIFF` 中，两边的小写块不再需要比较，可以任选一边读取一个小写字母，代价为 $1$。两边都要读取时，依次走两条边即可。

初始状态是

$$
(1,1,\text{SAME}).
$$

当 $u,v$ 都是包装站点，并且模式不是 `SAME` 时，就得到了一对不同但无法区分的产品。注意 `LEND` 和 `REND` 也可以直接作为终点，因为最后一段小写字符串的长度已经不同。

下面说明这个状态图与题目中的字符串对完全对应。

对于状态图中的任意一条路径，所有大写字母都由两边同步读取且字母相同，因此两个字符串删除小写字母后的结果相同。到达非 `SAME` 模式时，要么某一对对应的小写字母不同，要么某个小写块出现了严格的长度差，所以两个原字符串不同。路径边权又恰好等于两个字符串的长度之和。

反过来，取任意一对不同但投影相同的产品，按照共同的大写字母序列逐块比较小写字符串。在出现第一个区别之前，相同字符同步经过 `SAME`：

- 若第一个区别是字符不同，就进入 `DIFF`；
- 若第一个区别是长度不同，就在较长的一侧读取第一个额外字符，进入 `LEND` 或 `REND`。

区别已经确定后，其余小写字母可以在 `DIFF` 中任意交错读取，大写字母仍同步读取。因此，每一对合法产品都能在状态图中找到一条代价等于其长度和的路径。

这样，原问题就转化成了一个非负权最短路问题。所有边权都是 $1$ 或 $2$，使用 Dijkstra 算法即可。第一次从优先队列中取出的合法终点距离就是答案；如果没有任何合法终点可达，则输出 $-1$。

### 复杂度分析

共有 $4s^2$ 个状态。

对 `SAME` 状态，最多枚举 $26^2$ 对小写字母转移；其他模式每个状态只需枚举 $O(26)$ 条转移。因此边数为

$$
O(26^2s^2).
$$

使用优先队列实现 Dijkstra，时间复杂度为

$$
O(26^2s^2\log s).
$$

优先队列中最坏可能保留与边数同阶的待处理项，因此空间复杂度为

$$
O(26^2s^2+52s).
$$

字母表大小固定时，时间、空间复杂度也可以分别写成 $O(s^2\log s)$ 与 $O(s^2)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using pii = pair<int, int>;

const int INF = 1e9;
// LEND / REND 表示左侧 / 右侧的当前小写块已经结束。
enum { SAME, DIFF, LEND, REND };

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, p, t;
    cin >> n >> p >> t;
    vector<char> pack(n);
    while (p--) {
        int x;
        cin >> x;
        pack[x - 1] = true;
    }

    vector<array<int, 26>> up(n), low(n);
    for (auto &a : up) a.fill(-1);
    for (auto &a : low) a.fill(-1);
    while (t--) {
        int u, v;
        char c;
        cin >> u >> c >> v;
        --u, --v;
        if (c <= 'Z') up[u][c - 'A'] = v;
        else low[u][c - 'a'] = v;
    }

    int tot = 4 * n * n;
    vector<int> dis(tot, INF);
    auto id = [&](int u, int v, int mode) {
        return (mode * n + u) * n + v;
    };

    priority_queue<pii, vector<pii>, greater<pii>> q;
    dis[id(0, 0, SAME)] = 0;
    q.push({0, id(0, 0, SAME)});

    while (!q.empty()) {
        auto [d, z] = q.top();
        q.pop();
        if (d != dis[z]) continue;

        int v = z % n;
        z /= n;
        int u = z % n, mode = z / n;
        if (mode != SAME && pack[u] && pack[v]) {
            cout << d << '\n';
            return 0;
        }

        auto add = [&](int x, int y, int md, int w) {
            int to = id(x, y, md);
            if (dis[to] > d + w) {
                dis[to] = d + w;
                q.push({dis[to], to});
            }
        };

        // 大写字母必须由两边同步读取。
        for (int c = 0; c < 26; ++c) {
            int x = up[u][c], y = up[v][c];
            if (x != -1 && y != -1)
                add(x, y, mode == SAME ? SAME : DIFF, 2);
        }

        if (mode == SAME) {
            for (int a = 0; a < 26; ++a) if (low[u][a] != -1) {
                // 右侧当前小写块在这里结束。
                add(low[u][a], v, REND, 1);
                for (int b = 0; b < 26; ++b) if (low[v][b] != -1)
                    add(low[u][a], low[v][b],
                        a == b ? SAME : DIFF, 2);
            }
            // 左侧当前小写块在这里结束。
            for (int b = 0; b < 26; ++b)
                if (low[v][b] != -1)
                    add(u, low[v][b], LEND, 1);
        } else if (mode == LEND || mode == DIFF) {
            for (int b = 0; b < 26; ++b)
                if (low[v][b] != -1)
                    add(u, low[v][b], mode, 1);

            if (mode == DIFF)
                for (int a = 0; a < 26; ++a)
                    if (low[u][a] != -1)
                        add(low[u][a], v, DIFF, 1);
        } else {
            for (int a = 0; a < 26; ++a)
                if (low[u][a] != -1)
                    add(low[u][a], v, REND, 1);
        }
    }

    cout << -1 << '\n';
    return 0;
}
```
