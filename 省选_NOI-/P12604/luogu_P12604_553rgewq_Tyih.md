# solution

可以先跑一个 dfs 树出来，此时会有许多返祖边构成若干个环。

对于一个询问 $x\rightarrow y$，有一种路径是从 $x$ 沿着树边走到 $y$。

但是由于有环，可能通过环而不经过树上对应路径的一些边。

那要如何处理这些环？

对于一个环，可以通过绕 $z-1$ 次使数值上等价于只经过环的值，就是说将原路径上的边经过了 $z$ 次，模 $z$ 就为 $0$ 了。

再考虑非路径上的边和非在路径上的环，会发现：

1. 对于任意一条非路径上的边，一定需要经过偶数次，且一定能经过偶数次后回到原来的值，这相当于任意一条边和环都可以独立来看
2. 对于一个环，由于可以绕一圈回到原处，因此可以经过任意多次

因此对于所有两倍的边权和所有的环的长度都可以贡献到答案中。考虑怎么计算最小值。

众所周知，对于 $0,1,\dots,z-1$，每个点指向 $(i+x)\bmod z$，会形成 $\gcd(x,z)$ 个环，且对于一个数 $i$ 经过若干次操作得到的最小值是 $i\bmod \gcd(x,z)$。

因此先把所有两倍的边权和所有的环的长度求一个最大共约数设为 $gd$。

设 $x$ 到 $y$ 的树边的路径长度为 $d$，那么答案就是 $d \bmod \gcd(z,gd)$。

如果用树剖求 LCA 会 TLE，会发现 $dep_u+dep_v$ 就是 $u$ 走到 $v$，并从 LCA 处到根走了一个来回，与走路径是等价的，可以被消掉。

# Code

```
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e6+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
inline ll gcd(ll x,ll y){
    while(y) x%=y,swap(x,y);
    return x;
}    
int n,m,q,rt;
vector<PII> to[N];
ll dep[N];
bool vis[N];
int gd;
void init(){
    for(int i=1;i<=n;i++){
        vis[i]=0;dep[i]=0;to[i].clear();
    }
    rt=gd=0;
}
inline void dfs(int u,int fa){
    vis[u]=1;
    for(auto [v,w]:to[u]){
        if(v==fa) continue;
        if(!vis[v]) dep[v]=dep[u]+w,dfs(v,u);
        else gd=gcd(gd,abs(dep[u]-dep[v])+w);
    }
}
void Set(int _n,int _m,int _q,vector <int> _u,vector <int> _v,vector <int> _w){
    n=_n,m=_m,q=_q;
    init();
    for(int i=0,u,v,w;i<m;i++){
        u=_u[i],v=_v[i],w=_w[i];
        gd=gcd(gd,2*w);
        to[u].eb(v,w);
        to[v].eb(u,w);
    }
    if(n!=0) rt=rand()%n+1;
    dfs(rt,0);
}
int Go(int x,int y,int z){return 1ll*(dep[x]+dep[y])%gcd(gd,z);}
void Ready(int T,int subtask_id){}
```
