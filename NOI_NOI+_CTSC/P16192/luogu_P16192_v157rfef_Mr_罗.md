考虑到限制条件会连成一个 DAG 且可以传递，从小到大确定这些限制。

偷看一眼限制，$5000$ 次查询刚好是 $\frac12n^2$。

大概做法是：考虑当前数 $i$，尝试确定它的所有前驱：从大到小枚举 $j<i$，如果交换之后爆了说明有连边，从 $i$ 这里继承一下所有能到 $j$ 的点。

现在已经有跑完传递闭包的限制图了，随手拓扑两下就完了。时间复杂度 $\mathcal O(n^3)$。

```cpp
int n;
vi G[N];
int a[N];
int b[N];
int d[N];
bitset<N> f[N];

void add(int u, int v) {
    u = a[u], v = a[v];
    G[u].eb(v), d[v]++;
}

void mslv() {
    cin >> n;
    rep(i, 1, n) { int x; cin >> x, a[x] = i; }
    rep(i, 1, n) {
        f[i].set(i);
        per(j, i - 1, 1) if (!f[i].test(j)) {
            int t = 0;
            req(k, 1, j) b[a[k]] = ++t;
            rep(k, j, i) if (f[i].test(k)) b[a[k]] = ++t;
            rep(k, j, i) if (!f[i].test(k)) b[a[k]] = ++t;
            rep(k, i + 1, n) b[a[k]] = ++t;
            cout << "query";
            rep(k, 1, n) cout << ' ' << b[k];
            cout << endl;
            cin >> t; if (!t) f[i] |= f[j];
        }
    } cout << "end\n";
    priority_queue<int> pq;
    rep(j, 1, n) req(i, 1, j) if (f[j].test(i)) add(j, i);
    rep(i, 1, n) if (!d[i]) pq.ep(i);
    per(i, n, 1) {
        int u = pq.top(); pq.pop(), b[u] = i;
        for (auto v : G[u]) if (!--d[v]) pq.ep(v);
    }
    rep(i, 1, n) cout << b[i] << ' ';
    cout << endl;
    rep(i, 1, n) G[i].clear();
    rep(j, 1, n) req(i, 1, j) if (f[j].test(i)) add(i, j);
    rep(i, 1, n) if (!d[i]) pq.ep(i);
    rep(i, 1, n) {
        int u = pq.top(); pq.pop(), b[u] = i;
        for (auto v : G[u]) if (!--d[v]) pq.ep(v);
    }
    rep(i, 1, n) cout << b[i] << ' ';
    cout << endl;
}
```
