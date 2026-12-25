询问已经指出了 mst 模型，按照 $h$ 从大到小遍历起点连边，求连通性变化信息。

考虑一条路径 $h_1,\dots,h_k$，$w=\sum(h_i-h_{i-1}+1)\le p_s$ 时合法。

对于每个点维护 $dis_u=\max_{h_k=u}p_s-w$，则相当于对着 $dis$ 跑 spfa。

由于 $dis=O(p)$，总共只需要 $O(nmp)$ 的时间。

在 mst 上😈倍增，总时间复杂度 $O(nmp+q\log nm)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define fir first
#define sec second
using namespace std;
typedef pair<int,int> pii;
constexpr int dx[4]={-1,0,1,0},dy[4]={0,1,0,-1};
constexpr int N=305,M=N*N,intinf=1e9;
struct DSU{
    struct node{int fa,sz;}a[M];
    void Init(int n){rep(i,1,n)a[i]={i,1};}
    int find(int x){return a[x].fa==x?x:a[x].fa=find(a[x].fa);}
    bool meg(int x,int y){
        if((x=find(x))==(y=find(y)))return 0;if(a[x].sz<a[y].sz)swap(x,y);
        a[y].fa=x,a[x].sz+=a[y].sz;return 1;
    }
}dsu;
int n,m,q,h[M],p[M];
inline int id(int x,int y){return (x-1)*m+y;}
int cur,dis[M];queue<pii>que;vector<pii>g[M];
void chk(int x,int y){
    int z=dis[id(x,y)];rep(d,0,3){
        int xx=x+dx[d],yy=y+dy[d];if(xx<1||n<xx||yy<1||m<yy)continue;
        int w=z-(h[id(xx,yy)]-h[id(x,y)]+1);
        if(w>dis[id(xx,yy)])dis[id(xx,yy)]=w,que.push({xx,yy});
        if(w>=0){
            int p=id(x,y),q=id(xx,yy);if(dsu.meg(p,q))
            g[p].pb({q,cur}),g[q].pb({p,cur});
        }
    }
}
int fa[M],de[M],lt[M],tf[M],mn[M];
void dfs(int u){
    const int x=lt[u],y=lt[x],t=de[u]+de[y]==de[x]<<1?y:u;
    for(auto e:g[u]){
        int v=e.fir,w=e.sec;if(v==fa[u])continue;
        fa[v]=u,de[v]=de[u]+1,lt[v]=t,tf[v]=w;
        mn[v]=t==u?tf[v]:min({mn[u],mn[x],tf[v]});
        dfs(v);
    }
}
int ask(int x,int y){
    int z=intinf;if(de[x]>de[y])swap(x,y);
    while(de[x]<de[y])de[x]<=de[lt[y]]?(z=min(z,mn[y]),y=lt[y]):(z=min(z,tf[y]),y=fa[y]);
    while(x!=y)lt[x]==lt[y]?(z=min({z,tf[x],tf[y]}),x=fa[x],y=fa[y]):(z=min({z,mn[x],mn[y]}),x=lt[x],y=lt[y]);
    return x?z:-1;
}
int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>m>>q;vector<pair<int,pii> >vec;
    rep(i,1,n)rep(j,1,m)cin>>h[id(i,j)],vec.pb({-h[id(i,j)],{i,j}});
    rep(i,1,n*m)cin>>p[i],dis[i]=-1;sort(vec.begin(),vec.end());
    dsu.Init(n*m);for(auto t:vec){
        cur=-t.fir;int x=t.sec.fir,y=t.sec.sec,i=id(x,y);
        if(dis[i]<p[i])dis[i]=p[i],chk(x,y);
        while(!que.empty()){pii u=que.front();que.pop(),chk(u.fir,u.sec);}
    }
    rep(i,1,n*m)if(!fa[i])de[i]=1,dfs(i);
    while(q--){
        int a,b,c,d;cin>>a>>b>>c>>d;
        cout<<ask(id(a,b),id(c,d))<<'\n';
    }
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./% < A.in > A.out
*/
```
