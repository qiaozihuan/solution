发现我根本不会欧拉回路的构造题，怎么回事呢。

> 现有 $n$ 个人头上戴着红色或白色的帽子，每个人只能看到别人的帽子颜色，他们会根据别人的帽子颜色猜测自己头上帽子的颜色。
>
> 你需要为每个人构造一组猜测策略，使得对于所有 $2^n$ 种情况都满足以下条件：
>
> - 设有 $b$ 人戴了白色帽子，其中至少有 $\lfloor\frac{b}{2}\rfloor$ 人猜对自己帽子的颜色。
> - 设有 $c$ 人戴了红色帽子，其中至少有 $\lfloor\frac{c}{2}\rfloor$ 人猜对自己帽子的颜色。
>
> 输出构造。
>
> $n \le 18$，3 秒，500 MB。

对于所有 $2^n$ 种情况中的其中一种状态 $S$，我们只改变第 $i$ 个人戴的帽子颜色得到状态 $T$。那么第 $i$ 个人在 $S,T$ 中获得的信息完全一致，猜测策略也必然一致。

更直观的说，对第 $i$ 个人的决策就是一个二选一：让 $S$ 增加一个猜对的人，还是让 $T$ 增加一个猜对的人。

考虑图论建模，连无向边 $S \leftrightarrow T$，然后**用边的方向表示决策**。如果定向为 $S \to T$，则令 $T$ 增加一个猜对的人，反之同理。另一种理解是，一条边表示了一种冲突关系，两个端点必然一个满足一个不满足。

一个状态下猜对的人就是这个节点的入度。弱化题目的限制，即要求猜对的人数至少为 $\lfloor\frac{n}{2}\rfloor$。那么建一个虚点向所有奇度数点连边，然后跑出一条欧拉回路，根据边的方向即可得到答案。

回到原题，我们将一个状态拆成两个点 $S_0,S_1$，用 $S_0$ 的入度表示状态 $S$ 下白帽猜对的人数，$S_1$ 的入度表示红帽猜对的人数。枚举状态对 $(S,T)$，记 $S$ 中第 $i$ 个人为白帽，$T$ 中第 $i$ 个人为红帽，连边 $S_0 \leftrightarrow T_1$ 然后仿照上面的做法跑欧拉回路即可。

复杂度 $O(n2^n)$。

```cpp line-numbers
const int N = 4e6 + 5;
int n, m, cnt, hd[N], vis[N];
vector<pair<int, int>> e[N];
string a[20];
void add(int u, int v) {e[u].emplace_back(v, ++cnt), e[v].emplace_back(u, cnt);}
void dfs(int u) {
    for (int& i = hd[u]; i < (int)e[u].size(); ) {
        auto [v, id] = e[u][i++];
        if (vis[id]) continue;
        vis[id] = true, dfs(v);
        if (u >= 2 * m || v >= 2 * m) continue;
        int s = min(u, v), t = max(u, v), d = ctz(s ^ (t - m));
        int mask = (s >> (d + 1) << d) | (s & ((1 << d) - 1));
        if (u < m) a[n - 1 - d][mask] = 'C';
        else a[n - 1 - d][mask] = 'B';
    }
}

void _main() {
    cin >> n; m = 1 << n;
    for (int i = 0; i < n; i++) a[i].resize(1 << (n - 1));
    for (int s = 0; s < m; s++) 
        for (int i = 0; i < n; i++) 
            if (!(s >> i & 1)) add(s, (s ^ (1 << i)) + m);
    for (int s = 0; s < 2 * m; s++) 
        if (e[s].size() & 1) add(2 * m, s);
    for (int s = 0; s <= 2 * m; s++) dfs(s);
    for (int i = 0; i < n; i++) cout << a[i] << '\n';
}
```
