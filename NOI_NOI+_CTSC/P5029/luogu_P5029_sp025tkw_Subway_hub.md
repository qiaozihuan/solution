最大流好题！

这道题最大的难点就在于如何去处理这一堆限制条件。。

我们可以把蜈蚣抽象成成无差别的流量，关注光明度来建图。源点 $S$ 连向 $1$ 节点，容量为 $n$，表示到光明度为 $1$ 的节数有 $n$ 个，那汇点也就简单了 $k$ 向 $T$ 连容量为 $+\infty$ 的边。这么建完，最大流就是最多能净化的数量。

那如何处理限制用次数 $l$ 呢？我们考虑建两个虚拟点 $u$ 和 $v$，限制容量为 $l$，所有起始状态连向 $u$，$v$ 连向所有终止状态即可（意义可以参考上面理解）。

最后出现了区间连单点，单点连区间，区间连区间，显然就是线段树优化建图，将所有点都加入到网络流维护即可。其中按照线段树优化建图中**树边权值定义**，我们设置容量都为 $+\infty$ 即可。

```cpp
    constexpr int N = 1e5 + 5, M = 6e6 + 5, inf = INT_MAX - 10;
    struct Node {
        int to, nxt, val;
    } e[M];
    int tot, rt_in, rt_out;
    int head[N * 10], cnt;
    void add(int u, int v, int w) {
        e[cnt] = {v, head[u], w};
        head[u] = cnt++;
        e[cnt] = {u, head[v], 0};
        head[v] = cnt++;
    }
    int n, m, s, t, k;
    int cur[N * 10], dep[N * 10];
    int ls[N * 10], rs[N * 10];
    void build_in(int &rt, int l, int r) {
        if (l == r) {
            rt = l;
            return;
        }
        rt = ++tot;
        int mid = (l + r) >> 1;
        build_in(ls[rt], l, mid);
        build_in(rs[rt], mid + 1, r);
        add(ls[rt], rt, inf);
        add(rs[rt], rt, inf);
    }
    void build_out(int &rt, int l, int r) {
        if (l == r) {
            rt = l;
            return;
        }
        rt = ++tot;
        int mid = (l + r) >> 1;
        build_out(ls[rt], l, mid);
        build_out(rs[rt], mid + 1, r);
        add(rt, ls[rt], inf);
        add(rt, rs[rt], inf);
    }
    void update_in(int rt, int l, int r, int x, int y, int u) {
        if (x <= l && r <= y) {
            add(rt, u, inf);
            return;
        }
        int mid = (l + r) >> 1;
        if (x <= mid)
            update_in(ls[rt], l, mid, x, y, u);
        if (y > mid)
            update_in(rs[rt], mid + 1, r, x, y, u);
    }
    void update_out(int rt, int l, int r, int x, int y, int u) {
        if (x <= l && r <= y) {
            add(u, rt, inf);
            return;
        }
        int mid = (l + r) >> 1;
        if (x <= mid)
            update_out(ls[rt], l, mid, x, y, u);
        if (y > mid)
            update_out(rs[rt], mid + 1, r, x, y, u);
    }
    bool bfs() {
        for (int i = 1; i <= tot; ++i)
            dep[i] = -1;
        queue<int> q;
        q.push(s);
        cur[s] = head[s], dep[s] = 0;
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (int i = head[u]; ~i; i = e[i].nxt) {
                int v = e[i].to;
                if (dep[v] == -1 && e[i].val) {
                    dep[v] = dep[u] + 1;
                    cur[v] = head[v];
                    q.push(v);
                }
            }
        }
        return dep[t] != -1;
    }
    int find(int u, int lim) {
        if (u == t)
            return lim;
        int flow = 0;
        for (int &i = cur[u]; ~i; i = e[i].nxt) {
            int v = e[i].to;
            if (dep[v] == dep[u] + 1 && e[i].val) {
                int tmp = find(v, min(e[i].val, lim - flow));
                if (!tmp)
                    dep[v] = -1;
                e[i].val -= tmp, e[i ^ 1].val += tmp, flow += tmp;
                if (lim <= flow)
                    break;//这个 break 要注意加上，不然时间复杂度会爆炸。
            }
        }
        return flow;
    }
    int Dinic() {
        int Flow = 0;
        while (bfs()) {
            // for (int i = 1; i <= tot; ++i)
            //     cur[i] = head[i];
            while (int tmp = find(s, inf)) {
                Flow += tmp;
            }
        }
        return Flow;
    }
    void Main() {
        memset(head, -1, sizeof head);
        n = read(), m = read(), k = read();
        tot = k;
        build_in(rt_in, 1, k);
        build_out(rt_out, 1, k);
        s = ++tot;
        t = ++tot;
        add(s, 1, n);
        add(k, t, inf);
        for (int i = 1; i <= m; ++i) {
            int op = read(), lim = read();
            int ui = ++tot;
            int vi = ++tot;
            add(ui, vi, lim);
            if (op == 1) {
                int a = read(), b = read();
                update_in(rt_in, 1, k, a, a, ui);
                update_out(rt_out, 1, k, b, b, vi);
            } else if (op == 2) {
                int a1 = read(), a2 = read(), b = read();
                update_in(rt_in, 1, k, a1, a2, ui);
                update_out(rt_out, 1, k, b, b, vi);
            } else if (op == 3) {
                int a = read(), b1 = read(), b2 = read();
                update_in(rt_in, 1, k, a, a, ui);
                update_out(rt_out, 1, k, b1, b2, vi);
            } else {
                int a1 = read(), a2 = read(), b1 = read(), b2 = read();
                update_in(rt_in, 1, k, a1, a2, ui);
                update_out(rt_out, 1, k, b1, b2, vi);
            }
        }
        cout << Dinic();
    }
```
