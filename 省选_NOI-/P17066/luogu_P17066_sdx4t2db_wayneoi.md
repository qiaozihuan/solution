题目概括：给定一个网格图，包含所有相邻节点之间的边。每次操作会添加或删除相邻节点之间的边，求每次操作后当前图中桥（即删除后会使图不连通的边）的数量。

通过观察我们可以发现，在这个网格图中，所有的边可以分为两类，纵向边与横向边，因为每次操作后图保持连通，那么如果某列的纵向边被删除，且该列的上下两条横向边和至少有一条存在，那么这条纵向边就会成为桥，而如果某列的纵向边存在，但上下两条横向边都被删除，那么这条纵向边也会成为桥。

我们考虑连续的列，如果这些列之间的所有横向边都被删除，那么这些列内部如果还有纵向边，这些纵向边就会成为桥。所以桥数量为该区间内纵向边存在的数量。

我们可以用线段树来维护。每个叶子节点记录：纵向边是否存在，以及横向边是否连通。线段树节点维护：该区间内连续断开段的信息，以及这些断开段中包含的纵向边数量。

代码如下：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e5 + 5, INF = 0x3f3f3f3f3f3f3f3f;
struct node {
    int l, r, cnt, minn, maxn;
};
struct segment {
    node l, r;
    int res;
}tr[N << 2];
int n, m, op, x, y, u, v, cnt;
bool vis[N], in[2][N], use[N];
inline int calc(node w){
    if(!w.cnt) return (w.r - w.l) * 2;
    int res = 0;
    if(w.cnt == 1) res++;
    res += ((w.minn - w.l) + (w.r - w.maxn)) * 2;
    return res;
}
inline node Union(node a, node w){
    return {a.l, w.r, a.cnt + w.cnt, min(a.minn, w.minn), max(a.maxn, w.maxn)};
}
inline void update(int p, int l, int r){
    int mid = (l + r) >> 1;
    auto &ls = tr[p << 1], &rs = tr[p << 1 | 1];
    tr[p].res = ls.res + rs.res;
    if(use[mid]) tr[p].res -= calc(ls.r), tr[p].res -= calc(rs.l), tr[p].res += calc(Union(ls.r, rs.l));
    if(ls.l.r == mid && use[mid]) tr[p].l = Union(ls.l, rs.l);
    else tr[p].l = ls.l;
    if(rs.r.l == mid + 1 && use[mid]) tr[p].r = Union(ls.r, rs.r);
    else tr[p].r = rs.r;
    return ;
}
inline void build(int p, int l, int r){
    if(l == r){
        node w;
        w.l = w.r = l;
        if(vis[l]) w.cnt = 1, w.maxn = w.minn = l;
        else w.cnt = w.maxn = 0, w.minn = INF;
        tr[p].l = tr[p].r = w, tr[p].res = calc(w);
        return;
    }
    int mid = (l + r) >> 1;
    build(p << 1, l, mid);
    build(p << 1 | 1, mid + 1, r);
    update(p, l, r);
    return ;
}
inline void add(int p, int l, int r, int q){
    if(l == r){
        node w;
        w.l = w.r = l;
        if(vis[l]) w.cnt = 1, w.maxn = w.minn = l;
        else w.cnt = w.maxn = 0, w.minn = INF;
        tr[p].l = tr[p].r = w, tr[p].res = calc(w);
        return;
    }
    int mid = (l + r) >> 1;
    if(q <= mid) add(p << 1, l, mid, q);
    else add(p << 1 | 1, mid + 1, r, q);
    update(p, l, r);
    return ;
}
inline void init(){
    cnt = 0;
    for(int i = 1; i <= n; i++) vis[i] = use[i] = in[0][i] = in[1][i] = 1;
    build(1, 1, n);
    return ;
}
inline void solve(){
    cin >> n >> m;
    init();
    while(m--){
        cin >> op >> x >> y >> u >> v;
        if(y == v){
            vis[y] = !vis[y];
            add(1, 1, n, y);
        } else {
            int yy = min(y, v);
            bool flag = use[yy];
            in[x][yy] = !in[x][yy];
            if(in[0][yy] && in[1][yy]) use[yy] = 1;
            else use[yy] = 0;
            if(flag != use[yy]){
                if(use[yy]) cnt--;
                else cnt++;
                add(1, 1, n, yy);
            }
        }
        cout << tr[1].res + cnt << '\n';
    }
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int t = 1;
    cin >> t;
    while(t--) solve();
    return 0;
}
```
