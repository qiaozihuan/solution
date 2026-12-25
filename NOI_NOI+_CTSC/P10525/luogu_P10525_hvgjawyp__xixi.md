提供一种可能不同的做法。首先因为每次把边权改小，所以对于每个点的 $ans$ 单调不升，又有值域很小，考虑算出满足 $ans_u\ge x$ 的最靠后的询问。对于每个 $x$，假设边 $(u,v)$ 最后 $\ge x$ 的时候是 $w$，那么建出 $(u,v,w)$。相当于求出这张图 $1$ 到所有点路径经过最小边权的最大值。此时直接 dijkstra 是带 $\log$ 的，但是边权 $\le q$，所以直接用队列模拟堆即可，可能常数挺大。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define fi first
#define se second
#define pb push_back
#define pii pair<int, int>
using namespace std;

const int maxn = 2e5 + 5;
const int mod = 998244353;
int n, m, q, ans[maxn], cur, head[maxn], w[maxn], pw[maxn], lst[maxn], dis[maxn];
pii e[maxn];
vector<pii> tmp[maxn];
struct edge{int v, nxt, w;}E[maxn << 1];
void add(int u, int v, int w){
    E[++cur] = {v, head[u], w};
    head[u] = cur;
}
queue<int> Q[maxn];
bool vis[maxn];

void Add(int &x, int y){((x += y) >= mod) && (x -= mod);}

void update(int l, int r, int x){
    if(l > r){
        return ;
    }
    Add(ans[l], x);
    Add(ans[r + 1], mod - x);
}

void init(){
    cur = 0;
    for(int i = 1; i <= n; i++){
        head[i] = 0;
    }
}

void solve(int w){
    for(int i = 1; i <= n; i++){
        dis[i] = vis[i] = 0;
    }
    dis[1] = q;
    Q[q].push(1);
    for(int _ = q; _ >= 1; _--){
        while(!Q[_].empty()){
            int u = Q[_].front(); Q[_].pop();
            if(vis[u]){
                continue;
            }
            vis[u] = 1;
            for(int i = head[u]; i; i = E[i].nxt){
                int w = min(dis[u], E[i].w), v = E[i].v;
                if(dis[v] < w){
                    dis[v] = w;
                    Q[dis[v]].push(v);
                }
            }
        }
    }
    for(int i = 2; i <= n; i++){
        update(lst[i] + 1, dis[i], 1ll * pw[i] * w % mod);
        lst[i] = dis[i];
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    cin >> n >> m >> q;
    for(int i = 1; i <= m; i++){
        cin >> e[i].fi >> e[i].se >> w[i];
    }
    for(int i = 1; i <= q; i++){
        int x, y;
        cin >> x >> y;
        int tt = w[x] - y;
        for(int k = tt + 1; k <= w[x]; k++){
            tmp[k].pb({x, i - 1});
        }
        w[x] = tt;
    }
    for(int i = 1; i <= m; i++){
        for(int k = 1; k <= w[i]; k++){
            tmp[k].pb({i, q});
        }
    }
    pw[0] = 1; for(int i = 1; i < maxn; i++) pw[i] = 1ll * pw[i - 1] * 2 % mod;
    memset(lst, 0, sizeof(lst));
    for(int i = 100; i >= 1; i--){
        init();
        for(pii x : tmp[i]){
            int id = x.fi, w = x.se;
            add(e[id].fi, e[id].se, w);
        }
        solve(i);
    }
    for(int i = 1; i <= q; i++){
        Add(ans[i], ans[i - 1]);
        cout << ans[i] << '\n';
    }

    return 0;
}

```
