线段树优化建图 + 李超树模板。

原来线段树优化建图时，两棵线段树之间只有叶子结点需要连边。

对于区间向区间连边，建立两棵线段树，一棵入树、一棵出树。对于每组边，新建一个虚点，分别两棵树的区间分别连边即可。一边的边权是 $0$，另一边是 $w$。

考虑 dijkstra 的过程。维护一个堆，跑正常的最短路；同时，使用一棵李超树，做第二种边，维护如下操作：

- 每次从堆顶中取出一个最小值，再从李超树中取出最小值，取两者较小者进行更新，设该点为 $x$。如果是从堆中取出，则弹出；否则，从李超树上删去该点。
- 用线段树优化建图的边更新 $dis$。
- 若 $x$ 是单点，则将其对应的两个一次函数插入李超树，李超树上对应更新信息。

为了维护删除，李超树上要额外维护每个区间还存在的最左点和最右点——显然一次函数的最值一定在两者之一取到。

由于要输出方案，李超树上维护最优线段编号才是最好的选择。由于刚开始没想清楚，导致写得不太好。不过整体来说还是相当好写的，约 4k。

空间复杂度 $\mathcal O(m\log n)$，来自线段树优化建图；时间复杂度 $\mathcal O(n\log^2 n+m\log n\log (m\log n))$，来自于区间插入的李超线段树。

[AC record](https://www.luogu.com.cn/record/207299619)

```cpp
int n, m, tot, id[MAXN], vis[MAXN], val[MAXN], to[MAXN], pre[MAXN];
vector <pii> lnk[MAXN];
vector <int> now; ll dis[MAXN];
priority_queue <pll> q;
const ll inf = ~0Ull >> 2;
const int _inf = ~0U >> 2;

il void init(int x, int l, int r) {
    if (l == r) return lnk[x].eb(x + 4 * n, 0), to[x] = l, id[l] = x, void();
    lnk[x].eb(ls(x), 0); lnk[x].eb(rs(x), 0);
    lnk[ls(x) + 4 * n].eb(x + 4 * n, 0);
    lnk[rs(x) + 4 * n].eb(x + 4 * n, 0);
    int mid = l + r >> 1;
    init(ls(x), l, mid); init(rs(x), mid + 1, r);
}

il void get(int x, int l, int r, int ql, int qr) {
    if (l > qr || r < ql) return;
    if (l >= ql && r <= qr) return now.eb(x), void();
    int mid = l + r >> 1;
    get(ls(x), l, mid, ql, qr); get(rs(x), mid + 1, r, ql, qr);
}

struct setr {
    struct segment {
        ll k, b; int id;

        il ll calc(int x) {
            if (abs(x) == _inf) return inf;
            return k * x + b;
        }
    } tg[MAXN];
    struct node {
        int lmst, rmst, mip, miid; ll mii;

        il node operator + (const node &q) {
            node ans;
            ans.lmst = min(lmst, q.lmst);
            ans.rmst = max(rmst, q.rmst);
            if (mii < q.mii) ans.mip = mip, ans.mii = mii, ans.miid = miid;
            else ans.mip = q.mip, ans.mii = q.mii, ans.miid = q.miid;
            return ans;
        }
    } t[MAXN];

    il void pushup(int x) {
        t[x] = t[ls(x)] + t[rs(x)]; ll k;
        if ((k = tg[x].calc(t[x].lmst)) < t[x].mii) t[x].mii = k, t[x].mip = t[x].lmst, t[x].miid = tg[x].id;
        if ((k = tg[x].calc(t[x].rmst)) < t[x].mii) t[x].mii = k, t[x].mip = t[x].rmst, t[x].miid = tg[x].id;
    }

    il void _insert(int x, int l, int r, segment p) {
        int mid = l + r >> 1;
        if (tg[x].calc(mid) > p.calc(mid)) swap(tg[x], p);
        if (l == r) return t[x].mii = tg[x].calc(t[x].mip), t[x].miid = tg[x].id, void();
        if (tg[x].k < p.k) _insert(ls(x), l, mid, p);
        else _insert(rs(x), mid + 1, r, p);
        pushup(x);
    }

    il void insert(int x, int l, int r, int ql, int qr, segment p) {
        if (l > qr || r < ql) return;
        if (l >= ql && r <= qr) return _insert(x, l, r, p);
        int mid = l + r >> 1;
        insert(ls(x), l, mid, ql, qr, p); insert(rs(x), mid + 1, r, ql, qr, p);
        pushup(x);
    }

    il void delt(int x, int l, int r, int k) {
        if (l == r) return t[x].lmst = _inf, t[x].rmst = -_inf, t[x].mii = inf, t[x].mip = _inf, void();
        int mid = l + r >> 1;
        k <= mid ? delt(ls(x), l, mid, k) : delt(rs(x), mid + 1, r, k);
        pushup(x);
    }

    il void build(int x, int l, int r) {
        t[x] = {l, r, l, 0, inf}; tg[x] = {0, inf, 0};
        if (l == r) return;
        int mid = l + r >> 1;
        build(ls(x), l, mid); build(rs(x), mid + 1, r);
    }
} T;

int main() {
    read(n, m); tot = n << 3;
    rer(i, 1, n, val); init(1, 1, n);
    rep1(i, 1, m) {
        int a, b, c, d, w; read(a, b, c, d, w); ++tot;
        now.clear(); get(1, 1, n, c, d);
        for (auto v : now) lnk[tot].eb(v, 0);
        now.clear(); get(1, 1, n, a, b);
        for (auto v : now) lnk[v + 4 * n].eb(tot, w);
    } T.build(1, 1, n);
    rep1(i, 0, tot) dis[i] = inf;
    dis[id[1]] = 0; q.emplace(0, id[1]);
    while (true) {
        int x = q.size() ? q.top().snd : 0; auto t = T.t[1];
        if (t.mii < dis[x]) dis[x = id[t.mip]] = t.mii, pre[x] = id[t.miid];
        else q.pop();
        if (!x) break;
        if (vis[x]) continue;
        vis[x] = 1;
        if (to[x]) T.delt(1, 1, n, to[x]);
        for (auto [v, w] : lnk[x]) {
        	if (dis[v] > dis[x] + w) dis[v] = dis[x] + w, pre[v] = x, q.emplace(-dis[v], v);
		} ll pre = dis[x];
        if (val[x = to[x]]) {
            T.insert(1, 1, n, x + 1, n, {val[x], pre - 1ll * x * val[x], x});
            T.insert(1, 1, n, 1, x - 1, {-val[x], pre + 1ll * x * val[x], x});
        }
    } printf("%lld\n", dis[id[n]]);
    vector <int> route; int x = id[n];
    while (x) {
    	if (to[x]) route.eb(to[x]);
    	x = pre[x];
	} reverse(begin(route), end(route));
	cout << route.size() << '\n';
	for (auto v : route) printf("%d ", v);
    return 0;
}
```
