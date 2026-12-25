首先观察复制的过程，若每次复制整棵树，复制 $10^5$ 次，总结点数可到达 $10^{10}$ 的级别，因此肯定不能将整棵树存下。

考虑每次复制的都为原树（模板树）的一棵子树，可以将复制出来的子树作为一个结点，记录子树的根，使得整棵树结构为“树套树”。然后在求两点之间距离时，大部分路径可以直接在大树上面倍增，边界位置（即 $u$ 和 $v$ 所在的大结点内部以及 $\operatorname{LCA}$ 内部）的距离可以在模板树上求解。

对于每个大树的结点，记录该结点对应的子树的 $\operatorname{dfn}$ 范围，这样就可以通过二分求出任意结点对应的大树结点。另外还要记录每个结点对应的子树中的根结点编号和最小结点的 $\operatorname{dfn}$，便于求出最终树中某个结点对应的模板树结点编号。

至于如何求出某个结点对应的模板树结点编号，注意到一个子树中的结点编号与模板树中对应子树中的结点编号顺序一致。考虑以 $\operatorname{dfn}$ 为版本，结点编号作为值域建立**可持久化平衡树**，可以利用前面记录的信息求出子树内（$\operatorname{dfn}$ 连续的一段）的第 $k$ 小值，也就是对应模板树结点编号。

另外还有很多细节需要进行特判（也可能是我写的太乱），例如当倍增时 $u$ 为 $v$ 的祖先时的情况，以及当两个大树结点为祖孙关系时是否都要计算到内部根节点的路径 等。

代码实现的很混乱，去掉注释写了 8.3 kb。

```cpp
#include <bits/stdc++.h>
#define int long long
#define println(x) print(x), putchar('\n')
#define printsp(x) print(x), putchar(' ')
#define printpa(x, y) printsp(x), println(y)
#define debug(x) printf(#x" = %d\n", x)
using namespace std;
const int N = 1e6 + 10, mod = 1e9 + 7, pid = 3248;
inline int read() {
    int x = 0, f = 1; char c = getchar();
    while (!isdigit(c)) { if (c == '-') f = -1; c = getchar(); }
    while (isdigit(c)) x = x * 10 + c - '0', c = getchar();
    return x * f;
}
inline void readstr(char *s) {
    char c = getchar(); int pt = 0;
    while (c != ' ' && c != '\n') s[pt++] = c, c = getchar();
}
void print(int x) {
    if (x < 0) putchar('-'), x = -x;
    if (x > 9) print(x / 10);
    putchar(x % 10 + '0');
}
int n, m, q;
vector<int> G[N];
namespace inner {
    struct node {
        int l, r, sum;
    } t[N << 2]; int tot = 0;
    int clone(int id) {
        t[++tot] = t[id];
        return tot;
    }
    void push_up(int id) {
        t[id].sum = t[t[id].l].sum + t[t[id].r].sum;
    }
    int build(int l, int r) {
        int id = ++tot;
        if (l == r) {
            t[id].sum = 0;
            return id;
        }
        int mid = (l + r) >> 1;
        t[id].l = build(l, mid);
        t[id].r = build(mid + 1, r);
        push_up(id);
        return id;
    }
    int update(int id, int l, int r, int x, int v) {
        id = clone(id);
        if (l == r) {
            t[id].sum += v;
            return id;
        }
        int mid = (l + r) >> 1;
        if (x <= mid) t[id].l = update(t[id].l, l, mid, x, v);
        else t[id].r = update(t[id].r, mid + 1, r, x, v);
        push_up(id);
        return id;
    }
    int query(int id, int l, int r, int x, int y) {
        if (x <= l && r <= y) {
            return t[id].sum;
        }
        int mid = (l + r) >> 1, res = 0;
        if (x <= mid) res += query(t[id].l, l, mid, x, y);
        if (mid < y) res += query(t[id].r, mid + 1, r, x, y);
        return res;
    }
    int querykth(int idx, int idy, int l, int r, int k) {
        if (l == r) return l;
        int mid = (l + r) >> 1;
        int sum = t[t[idy].l].sum - t[t[idx].l].sum;
        if (k <= sum) {
            return querykth(t[idx].l, t[idy].l, l, mid, k);
        } else {
            return querykth(t[idx].r, t[idy].r, mid + 1, r, k - sum);
        }
    }

    int f[N][31], d[N], siz[N];
    int dfn[N], idfn[N], dfns;
    int root[N];
    void make_ptree() {
        root[0] = build(1, n); // ?
        for (int i = 1; i <= n; i++) {
            root[i] = update(root[i - 1], 1, n, idfn[i], 1);
        }
    }

    void dfs(int u, int fa) {
        f[u][0] = fa; d[u] = d[fa] + 1; siz[u] = 1;
        dfn[u] = ++dfns; idfn[dfns] = u;
        for (int i = 0; i < G[u].size(); i++) {
            int v = G[u][i];
            if (v == fa) continue;
            dfs(v, u);
            siz[u] += siz[v];
        }
    }
    void init_lca() {
        for (int j = 1; j <= 20; j++) {
            for (int i = 1; i <= n; i++) {
                f[i][j] = f[f[i][j - 1]][j - 1];
            }
        }
    }
    int lca(int u, int v) {
        if (d[u] < d[v]) swap(u, v);
        for (int i = 20; i >= 0; i--) {
            if (d[f[u][i]] >= d[v]) {
                u = f[u][i];
            }
        }
        if (u == v) return u;
        for (int i = 20; i >= 0; i--) {
            if (f[u][i] != f[v][i]) {
                u = f[u][i];
                v = f[v][i];
            }
        }
        return f[u][0];
    }
    int get_dis(int u, int v) {
        int l = lca(u, v);
        return d[u] + d[v] - d[l] * 2;
    }

    int query_subtree_kth(int u, int k) {
        return querykth(root[dfn[u] - 1], root[dfn[u] + siz[u] - 1], 1, n, k);
    }
}

pair<int, int> dfn_range[N]; int cnt;
namespace outer {
    struct node {
        int v, w;
    };
    vector<node> H[N];
    void add_edge(int u, int v, int w) {
        H[u].push_back((node){v, w});
        H[v].push_back((node){u, w});
    }
    int f[N][31], d[N], dis[N];

    void dfs(int u, int fa, int fw) {
        f[u][0] = fa; d[u] = d[fa] + 1; dis[u] = dis[fa] + fw;
        for (int i = 0; i < H[u].size(); i++) {
            int v = H[u][i].v;
            if (v == fa) continue;
            dfs(v, u, H[u][i].w);
        }
    }
    void init_lca() {
        for (int j = 1; j <= 20; j++) {
            for (int i = 1; i <= cnt; i++) {
                f[i][j] = f[f[i][j - 1]][j - 1];
            }
        }
    }
    pair<int, pair<int, int> > lca(int u, int v) {
        bool flag = 0;
        if (d[u] < d[v]) swap(u, v), flag = 1;
        for (int i = 20; i >= 0; i--) {
            if (d[f[u][i]] > d[v]) {
                u = f[u][i];
            }
        }
        if (f[u][0] == v) return make_pair(v, (flag ? make_pair(-1ll, u) : make_pair(u, -1ll)));
        if (d[u] != d[v]) u = f[u][0];
        for (int i = 20; i >= 0; i--) {
            if (f[u][i] != f[v][i]) {
                u = f[u][i];
                v = f[v][i];
            }
        }
        return make_pair(f[u][0], make_pair(u, v));
    }
}

int fa[N], rtdfn[N], rtdfnt[N], rtminid[N], rtidt[N]; int mxn;
int get_ru(int dfn) {
    int l = 1, r = cnt;
    while (l <= r) {
        int mid = (l + r) >> 1;
        int ml = dfn_range[mid].first, mr = dfn_range[mid].second;
        if (mr < dfn) l = mid + 1;
        else if (dfn < ml) r = mid - 1;
        else return mid;
    }
    assert(0);
    return -1;
}
pair<int, int> id2t(int u) {
    int fu = get_ru(u);
    int rti = rtminid[fu], rtit = rtidt[fu]; int k = u - rti + 1;
    int xu = inner::query_subtree_kth(rtit, k);
    return make_pair(xu, rtit);
}

int get_dis(int u, int v) {
    int fu = get_ru(u), fv = get_ru(v);
    if (fu == fv) return 0;
    pair<int, pair<int, int> > p = outer::lca(fu, fv);
    int u0 = p.second.first, v0 = p.second.second;
    if (u0 == -1) swap(u0, v0), swap(fu, fv), swap(u, v);
    if (v0 == -1) {
        int d = outer::dis[fu] - outer::dis[u0] + 1;
        int uu = id2t(fa[u0]).first;
        int vv = id2t(v).first;
        d += inner::get_dis(uu, vv);
        int ll = inner::lca(uu, vv);
        return d;
    } else {
        int d = outer::dis[fu] - outer::dis[u0] + 1 + outer::dis[fv] - outer::dis[v0] + 1;
        int uu = id2t(fa[u0]).first, vv = id2t(fa[v0]).first;
        d += inner::get_dis(uu, vv);
        return d;
    }
}

signed main() {
    n = read(), m = read(), q = read();
    for (int i = 1; i < n; i++) {
        int u = read(), v = read();
        G[u].push_back(v);
        G[v].push_back(u);
    }
    inner::dfs(1, 0);
    inner::init_lca();
    inner::make_ptree();
    dfn_range[++cnt] = make_pair(1, n); mxn = n;
    rtdfn[cnt] = rtdfnt[cnt] = inner::dfn[1];
    rtminid[cnt] = rtidt[cnt] = 1;
    for (int i = 1; i <= m; i++) {
        int u = read(), v = read();
        int siz = inner::siz[u];
        int fu = get_ru(v);
        dfn_range[++cnt] = make_pair(mxn + 1, mxn + siz);
        fa[cnt] = v;
        rtidt[cnt] = u;
        rtminid[cnt] = 1 + mxn;
        rtdfn[cnt] = (rtdfnt[cnt] = inner::dfn[u]) + mxn;
        mxn += siz;

        int rti = rtminid[fu], rtit = rtidt[fu]; int k = v - rti + 1;
        
        int xv = inner::query_subtree_kth(rtit, k);
        int w = inner::get_dis(rtit, xv) + 1;
        outer::add_edge(fu, cnt, w);
    }
    outer::dfs(1, 0, 0);
    outer::init_lca();
    for (int i = 1; i <= q; i++) {
        int u = read(), v = read();
        int fu = get_ru(u), fv = get_ru(v);
        int dis = get_dis(u, v);
        if (fu != fv) {
            pair<int, int> pu = id2t(u), pv = id2t(v);
            int wu = inner::get_dis(pu.first, pu.second);
            int wv = inner::get_dis(pv.first, pv.second);
            if (outer::lca(fu, fv).first == fu) wu = 0;
            if (outer::lca(fu, fv).first == fv) wv = 0;
            dis += wu + wv;
        } else {
            int xu = id2t(u).first; // inner::query_subtree_kth(rtit, u - rti + 1);
            int xv = id2t(v).first; // inner::query_subtree_kth(rtit, v - rti + 1);
            int w = inner::get_dis(xu, xv);
            dis += w;
        }
        println(dis);
    }
    return 0;
}
```
