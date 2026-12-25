## [P12692 BZOJ3784 树上的路径](https://www.luogu.com.cn/problem/P12692)

### 思路

考虑点分治。对于每一个根 $rt$，求出此时所有点到根的距离 $dis_x$，不难发现我们要两两匹配这些 $dis$ 并取其中较大的值。

我们可以将 $rt$ 的一个子树的所有节点去匹配前面其他子树的节点。具体地，假设目前 $rt$ 中，节点 $x$ 的编号为 $id_x$，我们遍历 $rt$ 的所有儿子的子树，给他们分配一个 $id$，并把他们的 $dis$ 按 $id$ 放到一个连续的区间中，且遍历 $rt$ 的一个儿子 $y$ 的子树前时总结点数为 $tot$，那么该子树的所有节点都可以和区间 $[id_{rt},tot]$ 匹配。这个时候我们发现，所有点可匹配的都是连续的区间，这时候就可以用分治的思想取 $m$ 个最大值了。

### 实现

首先进行点分治。遍历 $rt$ 的儿子的子树时维护每个点可匹配的区间。用 st 表预处理一段区间内的 $dis$ 的最大值的位置，将每一个匹配区间扔到大根堆中维护，记录该区间的匹配点 $i$、左端点 $l$、右端点 $r$，最大位置 $pos$，最大值，每次取出时加到答案上 $dis_{pos}+dis_i$，再将区间 $[l,pos-1]$ 和 $[pos+1,r]$ 扔到堆中维护。

### 代码

:::success[代码]
```c++ line-numbers
#include <bits/stdc++.h>
#define ll long long

using namespace std;

ll n, m, dis[1000010], idx, str, sz[1000010], lg[1000010];

class Edge {
public: ll y, z;
};

class Block {
public: ll id, l, r;
};

ll st[1000010][30];

vector<Edge> E[50010];
vector<Block> bl;

bool rem[1000010];

void dfs1(ll x, ll f) {
    sz[x] = 1;
    for (auto & e : E[x]) {
        if (e.y == f || rem[e.y]) continue;
        dfs1(e.y, x);
        sz[x] += sz[e.y];
    }
}

void dfs2(ll x, ll f, ll w) {
    dis[++idx] = w;
    for (auto & e : E[x])
        if (!rem[e.y] && e.y != f) dfs2(e.y, x, w + e.z);
}

ll getRoot(ll x, ll f, ll tot) {
    for (auto & e : E[x])
        if (e.y != f && sz[e.y] > tot / 2 && !rem[e.y]) return getRoot(e.y, x, tot);
    return x;
}

void CD(ll x) {
    str = ++idx;
    dfs1(x, 0);
    ll rt = getRoot(x, 0, sz[x]);

    dis[str] = 0;

    for (auto & e : E[rt]) {
        ll y = e.y, z = e.z;
        if (rem[y]) continue;
        ll l = idx + 1;
        dfs2(y, rt, z);
        ll r = idx;
        for (ll i = l; i <= r; i++)
            bl.push_back({i, str, l - 1});
    }

    rem[rt] = true;

    for (auto & e : E[rt])
        if (!rem[e.y]) CD(e.y);
}

void init() {
    for (ll i = 2; i <= idx; i++) lg[i] = lg[i >> 1] + 1;
    for (ll i = 1; i <= idx; i++) st[i][0] = i;
    for (ll k = 1; 1ll << k <= idx; k++)
        for (ll i = 1; i + (1ll << k) - 1 <= idx; i++) {
            ll x = st[i][k - 1], y = st[i + (1ll << (k - 1))][k - 1];
            if (dis[x] > dis[y]) st[i][k] = x;
            else st[i][k] = y;
        }
}

class Node {
public: ll id, mx, l, r, pos;
    bool operator < (const Node & _x) const { return mx < _x.mx; }
};

priority_queue<Node> q;

ll query(ll l, ll r) {
    ll d = lg[r - l + 1];
    ll x = st[l][d], y = st[r - (1ll << d) + 1][d];
    return dis[x] > dis[y] ? x : y;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m;

    for (ll i = 1; i < n; i++) {
        ll x, y, z;
        cin >> x >> y >> z;
        E[x].push_back({y, z});
        E[y].push_back({x, z});
    }

    CD(1);

    init();

    for (auto & b : bl) {
        ll l = b.l, r = b.r;
        ll pos = query(l, r);
        q.push({b.id, dis[b.id] + dis[pos], l, r, pos});
    }

    for (ll i = 1; i <= m; i++) {
        Node h = q.top();
        q.pop();
        cout << h.mx << '\n';
        ll id = h.id, l = h.l, r = h.r, pos = h.pos;
        if (l < pos) {
            ll np = query(l, pos - 1);
            q.push({id, dis[id] + dis[np], l, pos - 1, np});
        }
        if (r > pos) {
            ll np = query(pos + 1, r);
            q.push({id, dis[id] + dis[np], pos + 1, r, np});
        }
    }

    return 0;
}
```
:::
