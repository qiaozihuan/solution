本题不用树上差分，直接暴力即可。

对于路径查询，考虑树剖。对于查第 $k$ 小，考虑离散化+主席树。

但是如果像普通线段树那样做的话，会发现这里的每个区间都不是连续的，直接上主席树做不了。所以不能像模板那样直接在线段树内查询第 $k$ 小。

但是可以在主席树外面求呀！模板其实还用了“主席树上二分”这个技巧，但是现在只能把它剥掉，在外面二分。

二分需要支持查询“在 $u \rightarrow v$ 的路径上 $\le m$ 的点权有多少个”，这个就很好办了，可以直接像树剖板子那样，只需要把普通线段树改成主席树即可。具体看代码，作者语文不好说不清。

时间复杂度是 $O(n \log^3 n)$，最慢点是 $450$ ms。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define MAXN 100001

int n, m, u, v, k, las, cnt;
int a[MAXN], id[MAXN], b[MAXN], rt[MAXN];
int fa[MAXN], dep[MAXN], siz[MAXN], son[MAXN], top[MAXN];
vector<int> vec;
vector<int> e[MAXN];

void init(){
    for (int i(1); i<=n; ++i) vec.push_back(a[i]);
    sort(vec.begin(), vec.end());
    auto it(unique(vec.begin(), vec.end()));
    for (int i(1); i<=n; ++i) a[i] = lower_bound(vec.begin(), it, a[i])-vec.begin()+1;
}

void dfs1(int x, int f){
    siz[x] = 1;
    fa[x] = f;
    dep[x] = dep[f] + 1;
    for (auto i: e[x]){
        if (i ^ f){
            dfs1(i, x);
            siz[x] += siz[i];
            if (siz[son[x]] < siz[i]) son[x] = i;
        }
    }
}

void dfs2(int x, int tp){
    top[x] = tp;
    b[id[x]=++cnt] = a[x];
    if (son[x]) dfs2(son[x], tp);
    for (auto i: e[x]){
        if (i != son[x] && i != fa[x]) dfs2(i, i);
    }
}

namespace Seg{
    int cnt;
    struct Node{int lson, rson, sum;}tree[MAXN<<5];
    void build(int &p, int l, int r){
        p = ++cnt;
        if (l == r) return;
        int mid((l+r)>>1);
        build(tree[p].lson, l, mid);
        build(tree[p].rson, mid+1, r);
    }

    void modify(int &p, int l, int r, int k){
        tree[++cnt] = tree[p];
        ++tree[p=cnt].sum;
        if (l == r) return;
        int mid((l+r)>>1);
        if (k <= mid) modify(tree[p].lson, l, mid, k);
        else modify(tree[p].rson, mid+1, r, k);
    }

    int query(int u, int v, int l, int r, int L, int R){
        if (l >= L && r <= R) return tree[v].sum-tree[u].sum;
        int mid((l+r)>>1), res(0);
        if (L <= mid) res += query(tree[u].lson, tree[v].lson, l, mid, L, R);
        if (R > mid) res += query(tree[u].rson, tree[v].rson, mid+1, r, L, R);
        return res;
    }
    int query(int l, int r, int k){return query(rt[l-1], rt[r], 1, n, 1, k);};
}

int query(int x, int y, int k){
    int res(0);
    while (top[x] ^ top[y]){
        if (dep[top[x]] < dep[top[y]]) swap(x, y);
        res += Seg::query(id[top[x]], id[x], k);
        x = fa[top[x]];
    }
    if (dep[x] > dep[y]) swap(x, y);
    return res + Seg::query(id[x], id[y], k);
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    cin >> n >> m;
    for (int i(1); i<=n; ++i) cin >> a[i];
    for (int i(1); i<n; ++i){
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    init();
    dfs1(1, 0);
    dfs2(1, 1);

    Seg::build(rt[0], 1, n);
    for (int i(1); i<=n; ++i) Seg::modify(rt[i]=rt[i-1], 1, n, b[i]);

    while (m--){
        cin >> u >> v >> k;
        u ^= las;
        // cout << u << ' ' << v << ' ' << k << '\n';
        // assert(1 <= u && u <= n);

        int l(1), r(n), mid;
        while (l < r){
            mid = (l+r)>>1;
            // cout << mid << ' ' << query(u, v, mid) << '\n';
            if (query(u, v, mid) >= k) r = mid;
            else l = mid+1;
        }
        cout << (las = vec[l-1]) << '\n';
    }

    return 0;
}
```
