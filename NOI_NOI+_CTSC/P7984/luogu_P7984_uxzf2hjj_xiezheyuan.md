## 简要题意

有 $n$ 个景点和 $k$ 种门票，第 $i$ 种门票在景点 $c_i$ 内以 $p_i$ 元的价格售卖，可以进入 $[l_i,r_i]$ 的景点。输出从每一个景点内部出发，游玩第 $1$ 个景点和第 $n$ 个景点的最小费用。

$1\leq n,k\leq 10^5$。

## 思路

虽然是 trick 拼合题但是感觉还是挺有趣的。

首先考虑一个弱化版的问题，给出一个无向图，询问从一个点出发，走到 $1$ 和 $n$ 的最小代价，重复走过的代价只计算一次。

关于这类题目，有一个非常经典的 trick（[CF543B Destroying Roads](https://www.luogu.com.cn/problem/CF543B)），我们考虑求出每个点 $i$ 到 $1,n$ 两点的最短路（这个可以通过建立反图然后跑两遍最短路来实现），则一定存在一个点 $p$，使得 $i$ 至 $1$ 的最短路恰好由 $i$ 至 $p$ 的最短路和 $p$ 至 $1$ 的最短路构成，$i$ 至 $n$ 的最短路恰好由 $i$ 至 $p$ 的最短路和 $p$ 至 $n$ 的最短路构成，且 $p$ 至 $n$ 与 $p$ 至 $1$ 的最短路是无交的。

对于本题而言，可以考虑建立一个超级汇点 $T$，对于每一个点 $i$，建边 $(i,T,\mathrm{dis}(1,i)+\mathrm{dis}(n,i))$。答案就是每个点到 $T$ 的最短路（同样是建立反图）。原因也很简单，我们选择走到 $T$ 代表后面的路径无交了，之前的路径都是重合的。

回到本题。我们自然有一种暴力建边的方法，对于一种门票，建立一个点，将位置点向这个点连边，边权为费用，然后再将这个点向区间内的每个点连边，边权为 $0$。当然这种建图方法是难以通过的。

由于我们是将一个点连向区间的所有点，可以考虑线段树优化建图（[CF786B Legacy](https://www.luogu.com.cn/problem/CF786B)）。

时间复杂度 $O(n\log^2 n)$，假设 $m,n$ 同级。

最后放一张建出来的图吧：

![](https://cdn.luogu.com.cn/upload/image_hosting/9uav98jn.png)

## 代码

```cpp
#include <bits/stdc++.h>
//#define int long long
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
using namespace std;

using i64 = long long;
const int N = 1e5 + 5;
int n, m;
struct ticket{
    int c, p, l, r;
} a[N];

vector<pair<int,i64> > g[N << 4];
int bel[N];

void add(int u, int v, i64 w){ g[v].emplace_back(u, w); }

void build(int i, int l, int r){
    if(l == r) return (bel[l] = i), void();
    build(ls, l, mid), build(rs, mid + 1, r);
    add(i, ls, 0), add(i, rs, 0);
}

void update(int ql, int qr, int v, int i, int l, int r){
    if(ql <= l && r <= qr) return add(v, i, 0);
    if(ql <= mid) update(ql, qr, v, ls, l, mid);
    if(mid < qr) update(ql, qr, v, rs, mid + 1, r);
}

i64 dis[N << 4][3];
priority_queue<pair<i64,int>,vector<pair<i64,int>>,greater<pair<i64,int>>> q;
bool vis[N << 4];

void dijkstra(int s, int tag, int pt){
    for(int i=1;i<=pt;i++) dis[i][tag] = 1e18, vis[i] = false;
    q.emplace(dis[s][tag] = 0, s);
    while(!q.empty()){
        auto [d, u] = q.top(); q.pop();
        if(vis[u]) continue;
        vis[u] = true;
        for(auto [v, w] : g[u]){
            if(dis[v][tag] > d + w){
                dis[v][tag] = d + w;
                q.emplace(dis[v][tag] ,v);
            }
        }
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m;
    for(int i=1;i<=m;i++) cin >> a[i].c >> a[i].p >> a[i].l >> a[i].r;
    build(1, 1, n); int pt = *max_element(bel + 1, bel + n + 1);
    for(int i=1;i<=m;i++){
        add(bel[a[i].c], ++pt, a[i].p);
        update(a[i].l, a[i].r, pt, 1, 1, n);
    }
    dijkstra(bel[1], 0, pt);
    dijkstra(bel[n], 1, pt); pt++;
    for(int i=1;i<pt;i++) add(i, pt, dis[i][0] + dis[i][1]);
    dijkstra(pt, 2, pt);
    for(int i=1;i<=n;i++) cout << (dis[bel[i]][2] >= 1e18 ? -1ll : dis[bel[i]][2]) << '\n';
    return 0;
}

// Written by xiezheyuan
```
