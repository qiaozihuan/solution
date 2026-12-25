题目较长，可以简化一下题意。给你一颗树，即 $N$ 个点，$N - 1$ 条边。有若干个非树边，它们把本来不相连的两个点连起来，拆除它有相应的代价。可能图中构成偶环（有偶条边的环），要使它没有偶环，求最小代价。

- 肯定有些边是一定不能取的。如果 $u \to v$ 的距离是奇数，此时有一个非树边把他们连接起来，那么就构成了偶环。
- 如果有两个奇环有重复的部分，那么它们就构成了偶环，可以看图分析。
![](https://cdn.luogu.com.cn/upload/image_hosting/7zvyutfl.png)

- 设 $2 \to 3$ 的环为 $A$，设 $1 \to 4$ 的环为 $B$。那么它们新凑成的环长度为 $|A| + |B| - 2|A \cap B| + 2$，就是减去重复的部分，加上 $2$ 条非树边。我们发现 $|A| + |B|$ 是偶数，$2|A \cap B|$ 是偶数，$2$ 也是偶数。所以，总体的环就是偶环。
- 为了避免这样的情况，每条边最多只能属于一个环。由于两点确定一线，每个点只能属于一个环。观察每个点最多只有 $10$ 个出度，我们可以考虑每个点的儿子的状态。而且求最小的代价是不好处理的，正难则反，我们可以求出最大可以留下的价值，于是总减去最大，求出最小。
- 考虑 DP，一个 $u \to v$ 的环如果需要计算，我们要知道它们影响的地方。是的，就是 $\text{lca}(u, v)$ 的子树， 这个很好理解。我们设 $F_{i, S}$ 为 $i$ 的子树，在外部的限制 $S$ 下（每个儿子是否可以被占用的状态），最多能留下的价值。因为我们本身子树的儿子是可以随便属于一个环的，但是在其他子树的计算中，我们往往希望得到不用这个儿子的答案（因为这个儿子要属于我们希望属于的环）。
- 假如一个非树边 $u \to v$，我们要保留它，那么 $\text{lca}(u, v)$ 的子树收到了最大影响（其他的子树可能不能全部覆盖），那么 $u$ 和 $v$ 分别从下往上跳，（设 $t$ 为保留边获得的价值，$\text{fa}(x)$ 为 $x$ 的父亲），所以 $t \gets F_{\text{fa}(u), 2^u}, u \gets \text{fa}(u)$（占用 $u$ 节点可以获得的价值），$v$ 同理。同时也别忘了加上这条边本身的价值。最后 $u, v$ 跳到了 $\text{lca}(u, v)$ 的儿子，更新 $F_{\text{lca}(u,v), S} \gets \max(F_{\text{lca}(u, v), S | 2^u | 2^v} + t)$。我们从内部占用这两个儿子，我们希望它们在 $u \to v$ 这个环，看看能不能有更好的价值。
- 别忘了初始化，当我们的儿子在状态中没有被占用，加上 $F_{x, 0}$。

```cpp
#include <bits/stdc++.h>
constexpr int N = 5e3 + 10;
using namespace std;
struct edge {
    int from, to;
    int val;
}W[N];
int n, m;
int cnt, sum;
int f[N][1 << 11];
vector<int> g[N];
vector<edge> ed[N];
int st[N][13], dep[N];
int rid[N], id[N];
int fa(int i) {
    return st[i][0];
}
void dfs(int x) {
    int k = 1;
    while ((1 << k) <= n) {
        st[x][k] = st[st[x][k - 1]][k - 1];
        k += 1;
    }
    for (const auto &y : g[x]) {
        if (fa(x) == y) continue;
        st[y][0] = x;
        dep[y] = dep[x] + 1;
        dfs(y);
    }
}
int LCA(int x, int y) {
    if (dep[y] > dep[x]) swap(x, y);
    for (int i = 12; i >= 0; --i) {
        if (dep[st[x][i]] >= dep[y]) x = st[x][i];
    }
    if (x == y) return x;
    for (int i = 12; i >= 0; --i) {
        if (st[x][i] != st[y][i]) {
            x = st[x][i], y = st[y][i];
        }
    }
    return st[x][0];
}
void Solve(int x) {
    int son = 0;
    for (const auto &y : g[x]) {
        if (fa(x) == y) continue;
        Solve(y);
    }
    for (const auto &y : g[x]) {
        if (fa(x) == y) continue;
        id[y] = son;
        rid[y] = 1 << son;
        son += 1;
    }
    for (int S = 0; S < (1 << son); ++S) {
        int tem = 0;
        for (const auto &y : g[x]) {
            if (fa(x) == y) continue;
            if ((S >> id[y]) & 1) continue;
            tem += f[y][0];
        }
        f[x][S] = tem;
    }
    for (const auto &p : ed[x]) {
        int tem = p.val;
        if (p.from != x) tem += f[p.from][0];
        if (p.to != x) tem += f[p.to][0];
        int i = 0, j = 0;
        if (p.from != x) {
            for (i = p.from; fa(i) != x; i = fa(i)) {
                tem += f[fa(i)][rid[i]];
            }
        }
        if (p.to != x) {
            for (j = p.to; fa(j) != x; j = fa(j)) {
                tem += f[fa(j)][rid[j]];
            }
        }
        for (int S = (1 << son) - 1; S >= 0; --S) {
            if (S & rid[i]) continue;
            if (S & rid[j]) continue;
            f[x][S] = max(f[x][S], f[x][S | rid[i] | rid[j]] + tem);
        }
    }
}
int main() {
    cin >> n >> m;
    for (int i = 1; i <= m; ++i) {
        int a, b, c;
        cin >> a >> b >> c;
        if (c == 0) {
            g[a].push_back(b), g[b].push_back(a);
        }
        else {
            W[++cnt] = {a, b, c};
            sum += c;
        }
    }
    dep[1] = 1;
    dfs(1);
    for (int i = 1; i <= cnt; ++i) {
        int v = LCA(W[i].from, W[i].to);
        int dis = dep[W[i].from] + dep[W[i].to] - 2 * dep[v];
        if (dis % 2 == 0) {
            ed[v].push_back(W[i]);
        }
    }
    Solve(1);
    cout << sum - f[1][0] << '\n';
    return 0;
}
```
> [Link](https://www.luogu.com.cn/record/275777186)

感谢你用心看完。
