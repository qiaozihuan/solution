## $\text{Task}$

题目链接：[Tourists / 乌托邦旅行团](https://www.luogu.com.cn/problem/P9320)。

给定一棵 $n$ 个节点的树和 $m$ 个可在树上移动的物品，物品有评分。有以下三种操作：

- `t f g c`，将编号在 $[f,g]$ 之间的物品移动到节点 $c$，每个物品的评分减少移动经过的边数。
- `e c d`，给当前处于节点 $c$ 的所有物品增加 $d$ 的评分。
- `q v`，询问编号为 $v$ 的物品当前评分。

## $\text{Solution}$

注意到 `t` 操作的本质是区间赋值，因此考虑使用 ODT 维护，每次操作至多增加一个颜色段，总势能为 $O(n)$。

对于移动消耗的评分，由于同一颜色段的所有物品处于同一位置，因此可以直接遍历 $[f,g]$ 内的所有颜色段，求出每个颜色段所处位置到节点 $c$ 的距离 $dis$，使用树状数组区间减去 $dis$ 即可。

（ODT 在 `perform` 操作后对相同区间进行 `assign` 操作，基于势能分析可得复杂度正确。）

`e` 操作完全在线地进行修改会相对较为麻烦，但很容易想到在一个物品由节点 $u$ 移动到 $v$ 时，再计算它处于 $u$ 的这段时间内 `e` 操作的总贡献。

具体地，可以记录 $sum_i$ 表示当前时刻及以前所有对节点 $i$ 进行的 `e` 操作的贡献 $d$ 之和。某一时刻对节点 $i$ 执行 `e` 操作时，只需将 $sum_i$ 加上 $d$ 即可。

当一件物品被移入节点 $i$ 时，其贡献减去 $sum_i$；当一件物品被移出节点 $i$ 时，其贡献加上 $sum_i$。同样的，ODT 上的颜色连续段内所有物品可统一计算贡献，因此依然使用树状数组区间修改即可。

`q` 操作直接在树状数组上单点查询，在加上 $sum_{pos_v}$ 即可（$pos$ 表示 $v$ 当前所处的节点编号）。

## $\text{Code}$

```c++
#include <bits/stdc++.h>
using namespace std;

typedef long long i64;
typedef __int128 i128;
#define I inline
#define reg register
typedef pair<int, int> Pint;
#define fi first
#define se second
#define mk_p make_pair

const int N = 2e5+5;

int n, m, q, a[N];
struct Edge { int to, next; } e[N<<1];
int head[N], cnt;
I void add(int u, int v) {
    e[cnt] = Edge{v, head[u]};
    head[u] = cnt++;
}

int dep[N], sz[N];
int anc[N], fa[N], son[N];
void dfs1(int u, int f) {
    dep[u] = dep[fa[u]=f]+1;
    sz[u] = 1;
    for (int i = head[u]; ~i; i = e[i].next) {
        int v = e[i].to;
        if (v != f) {
            dfs1(v, u);
            sz[u] += sz[v];
            if (!son[u] || sz[son[u]] < sz[v])
                son[u] = v;
        }
    }
}
void dfs2(int u, int g) {
    anc[u] = g;
    if (son[u]) dfs2(son[u], g);
    for (int i = head[u]; ~i; i = e[i].next) {
        int v = e[i].to;
        if (v != son[u] && v != fa[u]) dfs2(v, v);
    }
}
I int LCA(int u, int v) {
    while (anc[u] != anc[v]) {
        if (dep[anc[u]] >= dep[anc[v]]) u = fa[anc[u]];
        else v = fa[anc[v]];
    }
    return dep[u] > dep[v] ? v : u;
}
I int distance(int u, int v) {
    return dep[u]+dep[v]-2*dep[LCA(u, v)];
}

struct FenwickTree {
    i64 tree[N];
    #define lowbit(x) ((x)&(-x))
    I void update(int x, i64 v) {
        while (x <= m) { tree[x] += v; x += lowbit(x); }
    }
    I void update(int l, int r, i64 v) {
        update(l, v); update(r+1, -v);
    }
    I i64 query(int x) {
        i64 rst = 0;
        while (x) { rst += tree[x]; x -= lowbit(x); }
        return rst;
    }
} BIT;

i64 sum[N];

struct OldDriverTree {
    struct Node_t {
        int l, r;
        mutable int v;
        Node_t(const int& il, const int& ir, const int& iv): l(il), r(ir), v(iv) {}
        I bool operator < (const Node_t& object) const { return l < object.l; }
    };
    set<Node_t> odt;
    I void build() {
        for (int i = 1; i <= m; i++) odt.insert(Node_t(i, i, a[i]));
    }
    I set<Node_t>::iterator split(int x) {
        auto it = odt.lower_bound(Node_t(x, 0, 0));
        if (it != odt.end() && it->l == x) return it;
        --it;
        int l = it->l, r = it->r, v = it->v;
        odt.erase(it);
        odt.insert(Node_t(l, x-1, v));
        return odt.insert(Node_t(x, r, v)).first;
    }
    I void perform(int l, int r, int v) {
        auto itr = split(r+1), itl = split(l);
        for (; itl != itr; ++itl) {
            int il = itl->l, ir = itl->r, iv = itl->v;
            BIT.update(il, ir, sum[iv]-distance(iv, v));
        }
    }
    I void assign(int l, int r, int v) {
        auto itr = split(r+1), itl = split(l);
        odt.erase(itl, itr);
        odt.insert(Node_t(l, r, v));
        BIT.update(l, r, -sum[v]);
    }
	I int color(int x) {
		auto it = odt.lower_bound(Node_t(x, 0, 0));
		if (it != odt.end() && it->l == x) return it->v;
		--it;
		return it->v;
	}
} tree;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin >> n >> m >> q;
    for (int i = 1; i <= m; i++) cin >> a[i];
    tree.build();
    memset(head, -1, sizeof head);
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        add(u, v); add(v, u);
    }
    dfs1(1, 0); dfs2(1, 1);
    while (q--) {
        char opt;
        int x = 0, y = 0, z = 0;
        cin >> opt;
        if (opt == 't') {
            cin >> x >> y >> z;
            tree.perform(x, y, z);
            tree.assign(x, y, z);
        } else if (opt == 'e') {
            cin >> x >> y;
            sum[x] += y;
        } else {
            cin >> x;
            i64 rst = BIT.query(x)+sum[tree.color(x)];
            cout << rst << "\n";
        }
    }

    return 0;
}
```
