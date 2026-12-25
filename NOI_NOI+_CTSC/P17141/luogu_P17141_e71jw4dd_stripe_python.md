> 给定一棵 $n$ 个节点的无根树。你需要在树上游走。设当前位于节点 $u$，可以选择下列策略之一：
>
> - 选定 $u$ 的邻居 $v$ 并走到节点 $v$。
> - 从 $1,2,\cdots,n$ 中等概率随机一个 $v$，走到节点 $v$。
>
> 两种策略均花费 $1$ 单位时间。
>
> 进行 $q$ 次询问，给定 $s,t$，最小化 $s$ 游走到 $t$ 的期望时间并回答。
>
> $n \le 5 \times 10^5$，$q \le 10^6$，5 秒，1024 MB。

取固定的终点 $t$ 进行分析。设 $E_u$ 为 $u \to t$ 的最短期望时间，由题意
$$
E_u=\min\left(1+\min_{(u,v) \in E} E_v,1+\dfrac{1}{n} \sum_{i=1}^n E_i\right)
$$
贪心地，取 $\min\limits_{(u,v) \in E} E_v$ 时 $v$ 一定是更接近 $t$ 的邻居，于是
$$
E_u=\min\left(\text{dis}(u,t),1+\dfrac{1}{n} \sum_{i=1}^n E_i\right)
$$
注意到右侧 $1+\dfrac{1}{n} \sum\limits_{i=1}^n E_i$ 是一个常数，我们将其记作 $C$。对 $\min$ 的取值进行讨论：

- 若 $\text{dis(u,t)} \le C$，则 $E_u=\text{dis}(u,t)$。
- 若 $\text{dis}(u,t) > C$，则 $E_u=C$。

这表明策略关于距离单调：

**性质 1** 对固定的 $t$，存在定值 $d$ 使得 $\text{dis}(u,t) \le d$ 的 $u$ 处策略为向 $v$ 走一步，$\text{dis}(u,t) > d$ 的 $u$ 处策略为随机跳跃。

取 $d=\lfloor C \rfloor$，记 $S=\{u \mid \text{dis}(u,t) \le d\}$，$S$ 的形态是 $t$ 的 $\textbf{d}$ **邻域**。

若起点不在 $S$ 中，则需要跳进 $S$，一次跳跃的成功概率为 $\dfrac{|S|}{n}$。由几何分布，期望步数为 $E_1=\dfrac{n}{|S|}$。进入 $S$ 后，只要走向 $t$，期望步数为 $E_0=\dfrac{1}{|S|} \sum \limits_{u \in S}\text{dis}(u,t)$。于是，从 $S$ 外部到达 $t$ 的期望步数
$$
E=E_0+E_1=\dfrac{1}{|S|} \left(n+\sum \limits_{u \in S}\text{dis}(u,t)\right)
$$
对所有 $t$ 枚举 $d$ 求 $E_{\min}$，询问时对 $\text{dis}(s,t)$ 做 chkmin，复杂度 $O(n^2+q)$，获得 [45pts](https://qoj.ac/submission/2699478)。

观察 $E_0+E_1$ 随 $d$ 的变化规律，通过打表得

**性质 2** 对固定的 $t$，$E$ 关于 $d$ **下凸**。

于是我们对导数二分得到最优的 $d$。问题瓶颈为：给定 $t,d$，求 $|S|$ 和 $\sum \limits_{u \in S}\text{dis}(u,t)$，要求在线。

这是点分树的经典应用。具体地，我们对点分树上每个节点 $x$ 维护 $u \in \text{subtree}(x) \land \text{dis}(u,x) \le k$ 的 $u$ 的数目 $c_{x,k}$，再记录 $u \in \text{subtree}(x) \land \text{dis}(u,\text{fa}_x) \le k$ 的 $u$ 的数目 $c'_{x,k}$ 用于容斥。查询 $t$ 时向上跳根链即可得到 $|S|$，$\sum \limits_{u \in S}\text{dis}(u,t)$ 的处理类似。数组 $c$ 的空间为点分树的深度和 $O(n \log n)$。

正确实现的复杂度为 $O(n\log^2 n+q)$。获得 [75pts](https://qoj.ac/submission/2700130)。

进一步优化是一个神秘观察：

**性质 3** 对原树上相邻的点 $u,v$，节点 $u$ 和 $v$ 的最优 $d$ 值至多相差 $1$。

这是因为，我们得到 $u$ 的策略后可以走一步 $u \to v$ 来得到 $v$ 的策略，反之同理。

我们自顶向下 DFS，对根做一次 2log 的二分导数，其余点通过父亲的 $d$ 值计算答案。具体地，设父亲的决策点为 $d_0$，则当前决策点必然 $\in \{d_0-1,d_0,d_0+1\}$，直接用 1log 的点分树查询求出 $\max$ 即可。

总复杂度 $O(n \log n+q)$。

:::::info[代码]

```cpp
const int N = 5e5 + 5;
int n;
vector<int> e[N];

int dn, dfn[N], dep[N], st[20][N];
int chk(int u, int v) {return dfn[u] < dfn[v] ? u : v;} 
void dfs1(int u, int fa) {
    dfn[u] = ++dn, st[0][dn] = fa;
    for (int v : e[u]) {
        if (v == fa) continue;
        dep[v] = dep[u] + 1, dfs1(v, u);
    }
}
int lca(int u, int v) {
    if (u == v) return u;
    u = dfn[u], v = dfn[v];
    if (u > v) swap(u, v);
    int k = lg(v - u++);
    return chk(st[k][u], st[k][v - (1 << k) + 1]);
}
int dis(int u, int v) {return dep[u] + dep[v] - 2 * dep[lca(u, v)];}

vector<i64> c[N], c2[N], s[N], s2[N];
int del[N], sz[N];
void dfs2(int u, int fa) {
    sz[u] = 1;
    for (int v : e[u])
        if (v != fa && !del[v]) dfs2(v, u), sz[u] += sz[v]; 
}
int dfs3(int u, int fa, int tot) {
    for (int v : e[u])
        if (v != fa && !del[v] && sz[v] > tot / 2) return dfs3(v, u, tot);
    return u;
}
void dfs4(int u, int fa, vector<int>& p) {
    p.emplace_back(u);
    for (int v : e[u]) 
        if (v != fa && !del[v]) dfs4(v, u, p);
}

int pa[N];
void build(int u, int p) {
    dfs2(u, -1);
    int x = dfs3(u, -1, sz[u]);
    pa[x] = p;
    vector<int> cur; dfs4(u, -1, cur);
    int lim = -1, lim2 = -1;
    for (int v : cur) chkmax(lim, dis(x, v));
    if (p != -1) for (int v : cur) chkmax(lim2, dis(p, v));
    c[x].resize(lim + 1), s[x].resize(lim + 1);
    c2[x].resize(lim2 + 1), s2[x].resize(lim2 + 1);
    for (int v : cur) {
        int d = dis(x, v);
        c[x][d]++, s[x][d] += d;
        if (p != -1) {
            int d2 = dis(p, v);
            c2[x][d2]++, s2[x][d2] += d2;
        }
    }
    for (int i = 1; i <= lim; i++) 
        c[x][i] += c[x][i - 1], s[x][i] += s[x][i - 1];
    if (p != -1) for (int i = 1; i <= lim2; i++) 
        c2[x][i] += c2[x][i - 1], s2[x][i] += s2[x][i - 1];
    del[x] = true;
    for (int y : e[x]) if (!del[y]) build(y, x);
}

pair<i64, i64> ask(int t, int d) {
    auto val = [](vector<i64>& v, int k) -> i64 {
        if (k < 0 || v.empty()) return 0;
        if (k >= (int)v.size()) return v.back();
        return v[k];
    };
    i64 cnt = val(c[t], d), sum = val(s[t], d);
    for (int x = t, f = pa[x]; f != -1; x = f, f = pa[x]) {
        int w = dis(t, f), k = d - w;
        if (k < 0) continue;
        cnt += val(c[f], k), sum += val(s[f], k) + val(c[f], k) * w;
        cnt -= val(c2[x], k), sum -= val(s2[x], k) + val(c2[x], k) * w;
    }
    return {cnt, sum};
}

frac64 f(int t, int d) {
    auto [cnt, sum] = ask(t, d);
    return frac64(n + sum, cnt);
}
pair<frac64, int> solve(int t) {
    int l = 0, r = n - 1, p = n;
    while (l <= r) {
        int mid = (l + r) >> 1;
        if (f(t, mid) <= f(t, mid + 1)) p = mid, r = mid - 1;
        else l = mid + 1;
    }
    return {f(t, p), p};
}

frac64 w[N];
void dfs5(int u, int fa, int op) {
    for (int v : e[u]) {
        if (v == fa) continue;
        int p = -1; 
        for (int i = op-1; i <= op+1; i++) {
            if (i < 0 || i > n) continue;
            auto c = f(v, i);
            if (p == -1 || c < w[v]) w[v] = c, p = i;
        }
        dfs5(v, u, p);
    }
}

vector<pair<i64, int>> teleport(int c, int n, int m, vector<int> u, vector<int> v, vector<int> x, vector<int> y) {
    ::n = n;
    for (int i = 0; i < n-1; i++) {
        u[i]++, v[i]++;
        e[u[i]].emplace_back(v[i]), e[v[i]].emplace_back(u[i]);
    }
    dfs1(1, 0);
    for (int i = 1; (1 << i) <= n; i++)
        for (int j = 1; j + (1 << i) - 1 <= n; j++)
            st[i][j] = chk(st[i - 1][j], st[i - 1][j + (1 << (i - 1))]);
    build(1, -1);
    vector<pair<i64, int>> vec;
    auto [w1, op] = solve(1);
    w[1] = w1, dfs5(1, -1, op);
    for (int i = 0; i < m; i++) {
        int s = x[i]+1, t = y[i]+1;
        frac64 f = min<frac64>(dis(s, t), w[t]);
        vec.emplace_back(f.ratio());
    } return vec;
}
```

:::::
