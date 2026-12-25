## [P13356 [GDCPC 2024] 图](https://www.luogu.com.cn/problem/P13356)

> 给出一个 $n$ 个点 $m$ 条边的无向图，你需要找到一个点对 $(u,v)$ 使得 $u \to v$ 存在 $k$ 条边不交路径，其中 $k=\lceil \frac{m}{n-1} \rceil$。输出构造或报告无解。
>
> 多测，$\sum n \le 10^5$，$\sum m \le 2 \times 10^5$，1 秒，512 MB。

注意到 $k$ 的实际意义可以被描述为：将 $m$ 条边划分为若干组，每组的边数为 $n-1$。于是考虑维护 $k$ 棵树。

严谨的说，由于图不连通，我们维护的其实是 $k$ 个森林。下面考虑如何用这些森林构造答案。

设最终的点对为 $(u,v)$，我们希望 $u \to v$ 在 $k$ 个森林上都存在一条路径。考虑采取增量构造的方法，每加入原图中的一条边 $(u,v)$，就二分出最小的 $p$ 使得 $u \to v$ 在第 $p$ 个森林上没有路径，然后将这条边加入该森林中。

另一个说法是叠重边之后直接暴力建森林就是对的，复杂度根号。

总之我们可以得到 $k$ 个森林，在第 $k$ 个森林上任意找一条边 $(u,v)$，将 $(u,v)$ 作为最终答案，然后在前 $k-1$ 个森林上 DFS 找路径即可。路径总长是 $O(m)$ 级别的。视 $n,m$ 同阶，上述做法的复杂度为 $O(n \alpha(n) \log n)$。

注意如果二分找不到森林，说明 $(u,v)$ 本身就是一组解。

```cpp line-numbers
const int N = 2e5 + 5;
int n, m, k;
vector<int> e[N];

struct uf {
    vector<int> fa;
    void init(int n) {fa.assign(n + 5, 0), iota(fa.begin(), fa.end(), 0);}
    int find(int x) {return x == fa[x] ? x : fa[x] = find(fa[x]);}
    void unite(int x, int y) {fa[find(x)] = find(y);}
    bool connected(int x, int y) {return find(x) == find(y);}
} d[N];
struct forest {
    vector<vector<int>> e;
    void init(int n) {e.assign(n + 5, vector<int>());}
    void add(int u, int v) {e[u].emplace_back(v), e[v].emplace_back(u);}
    void out(int u, int v) {
        vector<int> p = {u};
        function<bool(int, int)> dfs = [&](int u, int fa) -> bool {
            if (u == v) return true;
            for (int v : e[u]) {
                if (v == fa) continue;
                p.emplace_back(v);
                if (dfs(v, u)) return true;
                p.pop_back();
            }
            return false;
        };
        dfs(u, -1);
        cout << p.size() << ' ';
        for (int i : p) cout << i << ' ';
        cout << '\n';
    }
} f[N];

void work(int u, int v) {
    cout << u << ' ' << v << '\n';
    for (int i = 1; i < k; i++) f[i].out(u, v);
    cout << 2 << ' ' << u << ' ' << v << '\n';
}

void _main() {
    cin >> n >> m; k = (n + m - 2) / (n - 1);
    for (int i = 1; i <= k; i++) d[i].init(n), f[i].init(n);
    int au = -1, av = -1;
    for (int i = 1, u, v; i <= m; i++) {
        cin >> u >> v;
        e[u].emplace_back(v), e[v].emplace_back(u);
        int l = 1, r = k, p = -1;
        while (l <= r) {
            int mid = (l + r) >> 1;
            if (!d[mid].connected(u, v)) p = mid, r = mid - 1;
            else l = mid + 1;
        }
        if (p == -1) au = u, av = v;
        else d[p].unite(u, v), f[p].add(u, v);
    }
    if (au != -1) return work(au, av), void();
    for (int u = 1; u <= n; u++) 
        for (int v : f[k].e[u]) return work(u, v), void();
}
```
