# P4083 题解

## 前言

看了题解才知道这题有那么多做法。`std::set`、平衡树……甚至还有并查集的神秘 $O(n)$ 做法。但是我想到的还是最直接的线段树做法。

## 分析

我们可以把该题建模成最短路问题，被送出派的序列就是最短路序列。那么有向边 $(u,v)$ 就代表着最短路序列中 $u$ 后面可以接 $v$，即把 $u$ 送过去后对面可以回赠 $v$。

令 $x = u$ 在对面眼中的美味度，$y = v$ 在对面眼中的美味度。这么一分析，我们便得到了 $(u,v)$ 之间连边的充要条件：$y \in [x,x+d]$。

但暴力建边是 $O(n^2)$ 的，注意到以上均是点向区间连边，这是线段树优化建图的模板。（不会线段树优化建图的去看[这道题](https://www.luogu.com.cn/problem/P6348)）于是边数被优化成了 $O(n\log n)$ 的。

因为边权 $\in [0,1]$，反向建图后跑多源 0/1 BFS 即可。

# 代码实现

不要像我一样忘了按输入的顺序输出，而不是排序后的顺序！

```cpp
#include <bits/stdc++.h>
#define int long long
#define loop(i, a, b) for(int i = (a) ; i <= (int)(b) ; i++)
#define rloop(i, a, b) for(int i = (a) ; i >= (int)(b) ; i--)
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
using namespace std;
const int N = 1e5 + 5;
int n, k, aa[N], ba[N], ida[N], ab[N], bb[N], idb[N], id[N], dis[N << 3];
struct node {int a, b, id;} tmp[N];
struct edge {int to, w;};
vector<edge> a[N << 3];
void addedge(int u, int v, int w) {
    a[v].push_back({u, w});
}
void build(int l, int r, int i, int offset) {
    if(l == r) return id[l] = i, void();
    build(l, mid, ls, offset);
    build(mid + 1, r, rs, offset);
    addedge(i + offset, ls + offset, 0);
    addedge(i + offset, rs + offset, 0);
}
void addedge_interval(int l, int r, int i, int offset, int u, int vl, int vr, int w) {
    if(vl <= l && r <= vr) return addedge(u, i + offset, w);
    if(vl <= mid) addedge_interval(l, mid, ls, offset, u, vl, vr, w);
    if(vr > mid) addedge_interval(mid + 1, r, rs, offset, u, vl, vr, w);
}
void build_graph(int uoffset, int voffset, int uarr[], int varr[]) {
    loop(i, 1, n) {
        int l = lower_bound(varr + 1, varr + n + 1, uarr[i]) - varr;
        int r = upper_bound(varr + 1, varr + n + 1, uarr[i] + k) - varr - 1;
        if(l <= n && l <= r) addedge_interval(1, n, 1, voffset, id[i] + uoffset, l, r, 1);
    }
}
void dijkstra(const vector<int>& svec) {
    deque<node> q;
    memset(dis, 0x3f, sizeof(dis));
    for(int s : svec) q.push_front({dis[s] = 0, s});
    while(q.size()) {
        int d = q.front().a, u = q.front().b; q.pop_front();
        if(d > dis[u]) continue;
        for(edge e : a[u]) {
            int v = e.to, w = e.w;
            if(dis[v] > dis[u] + w) {
                if(w == 0) q.push_front({dis[v] = dis[u] + w, v});
                else q.push_back({dis[v] = dis[u] + w, v});
            }
        }
    }
}
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    cin >> n >> k;
    loop(i, 1, n) cin >> tmp[i].a >> tmp[i].b, tmp[i].id = i;
    sort(tmp + 1, tmp + n + 1, [](node a, node b) {return a.a < b.a;});
    loop(i, 1, n) aa[i] = tmp[i].a, ba[i] = tmp[i].b, ida[tmp[i].id] = i;
    loop(i, 1, n) cin >> tmp[i].a >> tmp[i].b, tmp[i].id = i;
    sort(tmp + 1, tmp + n + 1, [](node a, node b) {return a.b < b.b;});
    loop(i, 1, n) ab[i] = tmp[i].a, bb[i] = tmp[i].b, idb[tmp[i].id] = i;
    build(1, n, 1, 0);
    build(1, n, 1, 4 * n);
    build_graph(0, 4 * n, ba, bb);
    build_graph(4 * n, 0, ab, aa);
    vector<int> svec;
    loop(i, 1, n) if(ba[i] == 0) svec.push_back(id[i]);
    loop(i, 1, n) if(ab[i] == 0) svec.push_back(id[i] + 4 * n);
    dijkstra(svec);
    loop(i, 1, n) {
        int res = dis[id[ida[i]]];
        cout << (res == dis[0] ? -1 : res + 1) << '\n';
    }
    return 0;
}
```
