# P10044 [CCPC 2023 北京市赛] 最小环

引流：[已完成今日广义串并联图大学习。](https://www.cnblogs.com/Lucyna-Kushinada/p/19054179)

## 题意

给定一张 $n$ 个点 $m$ 条边的带权弱联通有向图。

求这张图的最小环。

$n\le 3\times 10^5$，$\color{#ee7959}{-1\le m-n \le 1500}$。

## 题解

好题。

知识点：~~广义串并联图~~，最短路。

$-1\le m-n \le 1500$，很难不让人联想到广义串并联图，但是这题并不是无向图，不能套用老一套的广义串并联图方法。

但是这个数据范围还是太色了，不妨根据题目的性质，尝试发明一套新的方法：

- 删除**只有**出度或者入度的点。因为题目要求最小环，而这样的点是不可能在环里的。

- 缩出度和入度均为 $1$ 的点。将到两端点的边权相加，合成一个不包含它的新边，再把这个点删掉。因为如果这个点在最小环中，那么一定会同时经过与它连接的两条边。

- 叠合重边。对于重边只保留边权最小的，在最小环的题设下，这是一个显然的支配关系。

一直操作直到不能进行任何上述操作，设此时图的边数为 $m$，点数为 $n$。

显然剩下的点一定存在入度和出度，且出入度之和 $\ge 3$，而一条边会贡献 $1$ 个入度和 $1$ 个出度共 $2$ 个度数，所以显然存在 $2m\ge 3n$。

联立题目条件 $m-n\le 1500$，解得 $n\le 3000,m\le 4500$。

此时就可以暴力求最小环了，具体地，枚举点 $u$ 作为环上一点，跑从它出边的点出发的最短路即可。

注意进行缩出度和入度均为 $1$ 的点的操作时，如果这个点出边和入边都指向一个点，那就直接跳过，不然会出一些奇奇怪怪的错误。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,l,r) for(int i=(r);i>=(l);--i)
#define pr pair<int,int>
#define fi first
#define se second
#define pb push_back
#define all(x) (x).begin(),(x).end()
#define sz(x) (int)(x).size()
#define bg(x) (x).begin()
#define ed(x) (x).end()

#define N 300010
#define int long long

int n,m,ans=1e18;
unordered_map<int,int>g[N],ig[N];

struct edge{
    int t,w;
};
vector<edge>e[N];

inline void add(int u,int v,int w){
    if(g[u].count(v)){
        g[u][v]=min(g[u][v],w);
        ig[v][u]=g[u][v];
        
        return;
    }

    g[u][v]=w;
    ig[v][u]=w;
}

vector<int>vec;

inline void build(){
    rep(i,1,n){
        if(!sz(g[i])){
            continue;
        }
        vec.pb(i);

        for(pr u:g[i]){
            vec.pb(u.fi);
            e[i].pb({u.fi,u.se});
            // cout<<i<<' '<<u.fi<<' '<<u.se<<"\n";
        }
    }

    sort(all(vec));
    vec.erase(unique(all(vec)),ed(vec));
}

int dis[N];
bitset<N>f;

inline int calc(int s){
    for(int i:vec){
        dis[i]=1e18;
        f[i]=0;
    }

    priority_queue<pr,vector<pr>,greater<pr>>q;

    for(edge x:e[s]){
        dis[x.t]=x.w;
        q.push({x.w,x.t});
    }

    while(!q.empty()){
        int u=q.top().se;
        q.pop();

        if(f[u]){
            continue;
        }
        f[u]=1;

        for(edge x:e[u]){
            if(dis[u]+x.w<dis[x.t]){
                dis[x.t]=dis[u]+x.w;
                q.push({dis[x.t],x.t});
            }
        }
    }

    return dis[s];
}

signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin>>n>>m;

    rep(i,1,m){
        int u,v,w;
        cin>>u>>v>>w;

        if(u==v){
            ans=min(ans,w);
            continue;
        }

        add(u,v,w);
    }

    queue<int>q;

    rep(i,1,n){
        if(!sz(ig[i])||!sz(g[i])||(sz(ig[i])==1&&sz(g[i])==1)){
            q.push(i);
        }
    }

    while(!q.empty()){
        int u=q.front();
        q.pop();

        // cout<<u<<" del\n";

        if(!sz(ig[u])||!sz(g[u])){
            ;//ok I see u r here, then go DIE :)
        }
        else if(sz(ig[u])==1&&sz(g[u])==1){
            pr tx=*ig[u].begin(),ty=*g[u].begin();
            int x=tx.fi,y=ty.fi;
            int wx=tx.se,wy=ty.se;

            if(x==y){
                continue;
            }

            // cout<<u<<' '<<x<<' '<<y<<' '<<wx+wy<<" two\n";

            add(x,y,wx+wy);
        }

        for(pr v:g[u]){
            int x=v.fi;

            ig[x].erase(u);
            g[x].erase(u);

            if(!sz(ig[x])||!sz(g[x])||(sz(ig[x])==1&&sz(g[x])==1)){
                q.push(x);
            }
        }
        for(pr v:ig[u]){
            int x=v.fi;

            ig[x].erase(u);
            g[x].erase(u);

            if(!sz(ig[x])||!sz(g[x])||(sz(ig[x])==1&&sz(g[x])==1)){
                q.push(x);
            }
        }

        g[u].clear();
        ig[u].clear();
    }

    build();

    // assert(sz(vec)<=5000);

    for(int i:vec){
        ans=min(ans,calc(i));
    }

    if(ans>=1e18){
        cout<<"-1";
        return 0;
    }

    cout<<ans;

    return 0;
}
```
