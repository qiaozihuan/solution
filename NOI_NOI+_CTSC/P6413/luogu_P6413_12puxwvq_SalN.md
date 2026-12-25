### 题目描述 

有一个含 $n$ 个点，$m$ 条边的有向图。

对于每一条边，求出它被任意两点的最短路径经过的次数对 $10^9+7$ 取模的值。

$n\leq1500,m\leq 5000$

### 题目解法

首先，我们枚举路径的起始 $s$，那么我们现在考虑固定源点的答案啦！

先跑一边最短路，求 $d[x]$ 表示 $s$ 到 $x$ 的最短路径长度，那么对于一条边  $(u,v,w)$ 如果 $d[u]+w=d[v]$，那么祂在 $s$ 当源的时候有用。我们整理出这些有用的边，这会是一个 DAG 图，有着可以拓扑的优秀性质！！！

我们考虑计算一条边 $(u,v)$ 在这里的方案数，那么就是 $f[u]*g[v]$。其中 $f[u]$ 是 $s$ 到 $u$ 的方案数，$g[v]$ 是 $v$ 到随便的方案数。这两个显然可以拓扑然后 dp 啦！具体而言，初始化 $f[s]=1$ 以及 $g[i]=1$，然后有 $(u,v)$ 的偏序就把 $u$ 的往 $v$ 里面加一遍 qwq

### lsy 的代码

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int> 
#define N 1510
#define M 5010
#define pb push_back
#define pi make_pair

using namespace std;

const int P=1e9+7;
int n, m, vis[N], d[N], u[M], v[M], w[M];
int inz[N], inf[N], ans[M], f[N], g[N];
vector<int> to[N], eg[N], ez[N], ef[N];
priority_queue<pii> q;
queue<int> qwq, awa;

void solve(int s) {
	for(int i=1; i<=n; ++i) {
		inz[i]=inf[i]=f[i]=g[i]=0;
		vis[i]=0, d[i]=1<<30;
        ez[i].clear(), ef[i].clear();
	}
    d[s]=0, q.push(pi(0,s));
    while(q.size()) {
        int x=q.top().second; q.pop();
        if(vis[x]) continue;
        vis[x]=1;
        for(int i=0; i<to[x].size(); ++i) {
            int y=to[x][i], v=eg[x][i];
            if(vis[y]) continue;
            if(d[x]+v<d[y]) {
                d[y]=d[x]+v;
                q.push(pi(-d[y],y));
            }
        }
    }
    for(int i=1; i<=m; ++i)
        if(d[u[i]]+w[i]==d[v[i]]) {
            ez[u[i]].pb(v[i]);
            ef[v[i]].pb(u[i]);
            inz[v[i]]++, inf[u[i]]++;
        }
    for(int i=1; i<=n; ++i) {
        if(inz[i]==0) qwq.push(i);
        if(inf[i]==0) awa.push(i); 
    }
    f[s]=1;
    while(qwq.size()) {
        int x=qwq.front(); qwq.pop();
        for(int i=0; i<ez[x].size(); ++i) {
            int y=ez[x][i];
            f[y]=(f[x]+f[y])%P;
            if(--inz[y]==0) qwq.push(y);
        }
    }
    for(int i=1; i<=n; ++i) g[i]=1;
    while(awa.size()) {
        int x=awa.front(); awa.pop();
        for(int i=0; i<ef[x].size(); ++i) {
            int y=ef[x][i];
            g[y]=(g[x]+g[y])%P;
            if(--inf[y]==0) awa.push(y);
        }
    }
    for(int i=1; i<=m; ++i)
        if(d[u[i]]+w[i]==d[v[i]]) {
            int lsy=f[u[i]]*g[v[i]]%P;
            ans[i]=(ans[i]+lsy)%P;
        }
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for(int i=1; i<=m; ++i) {
        cin >> u[i] >> v[i] >> w[i];
        to[u[i]].pb(v[i]);
        eg[u[i]].pb(w[i]);
    }
    for(int i=1; i<=n; ++i) solve(i);
    for(int i=1; i<=m; ++i)
        cout << ans[i] << endl;
    return 0;
}
```
