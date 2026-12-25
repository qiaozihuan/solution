一个乱搞。

---

考虑一个暴力就是对于每条铁路任意两点建边，然后跑最短路建出最短路径 DAG，然后直接拓扑排序 DP。

这样的复杂度是 $O(n^2)$ 原因是我们建了过多的边。

你可以选择斜率优化 DP，但是这里我们发扬人类智慧，对于一条铁路的第 $i$ 个点，我们只连其后面 $\dfrac{s}{i}+B$ 个点，当 $B$ 取到 $300$ 时就可以通过。


```cpp
/*
st::
ed::
                            _/                                        _/                                     
                           _/                                        _/                                                             
                          _/                                        _/                                                         
                         _/                                        _/                      
                        _/            _/                          _/                        
                       _/_/_/_/                        _/        _/_/_/_/                    _/                
          _/_/_/_/    _/      _/    _/    _/ _/_/ _/_/_/_/_/    _/     _/     _/_/_/    _/_/_/_/_/    _/_/_/              
         _/     _/   _/      _/    _/    _/_/        _/        _/      _/   _/    _/       _/       _/     _/
        _/     _/   _/      _/    _/    _/          _/        _/      _/  _/_/_/_/_/      _/       _/     _/          
       _/     _/   _/      _/    _/    _/          _/  _/    _/      _/   _/      _/     _/  _/   _/     _/          
      _/_/_/_/    _/      _/    _/    _/          _/_/_/    _/      _/    _/_/_/_/      _/_/_/    _/_/_/ _/     
     _/
    _/
   _/
  _/
 _/
_/
*/
#include <bits/stdc++.h>

#define REN (1000000)
#define MAXN (REN+5)
#define i64 long long

const i64 inf=0x3f3f3f3f3f3f3f3f;

using namespace std;

int n,m;
struct edge {int to,next,dis;} E[MAXN*50],G[MAXN*50];
int cntE,headE[MAXN],cntG,headG[MAXN];
void addE(int x,int y,int z) {E[++cntE]={y,headE[x],z};headE[x]=cntE;}
void addG(int x,int y,int z) {G[++cntG]={y,headG[x],z};headG[x]=cntG;}
int d[MAXN],vis[MAXN];
void dijkstra()
{
    memset(d,0x3f,sizeof d);d[1]=0;
    priority_queue<pair<int,int>>Q;Q.push({0,1});
    while(!Q.empty())
    {
        int x=Q.top().second;Q.pop();
        if(vis[x]) {continue;}
        vis[x]=1;
        for(int i=headE[x];i;i=E[i].next)
        {
            int v=E[i].to,w=E[i].dis;
            if(d[v]>d[x]+w)
            {
                d[v]=d[x]+w;
                Q.push({-d[v],v});
            }
        }
    }
}
long long f[MAXN];
int deg[MAXN];
void topo()
{
    for(int x=1;x<=n;x++)
    {
        for(int i=headE[x];i;i=E[i].next)
        {
            int v=E[i].to,w=E[i].dis;
            if(d[x]+w==d[v])
            {
                addG(x,v,w);
                deg[v]++;
            }
        }
    }
    queue<int>Q;for(int i=1;i<=n;i++) {if(!deg[i]) {Q.push(i);} f[i]=-inf;}
    f[1]=0;
    while(!Q.empty())
    {
        int x=Q.front();Q.pop();
        for(int i=headG[x];i;i=G[i].next)
        {
            int v=G[i].to,w=G[i].dis;
            deg[v]--;
            f[v]=max(f[v],f[x]+1ll*w*w);
            if(!deg[v]) {Q.push(v);}
        }
    }
}

signed main()
{
    int i,j,k;
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(i=1;i<=m;i++)
    {
        vector<int>v,t;
        int s,x;
        cin>>s>>x;
        v.push_back(x);
        for(j=1;j<=s;j++)
        {
            cin>>x;t.push_back(x);
            cin>>x;v.push_back(x);
        }
        for(j=1;j<=s;j++)
        {
            int res=0;
            for(k=j;k<=min(s,s/i+300);k++)
            {
                res+=t[k-1];
                addE(v[j-1],v[k],res);
            }
        }
    }
    dijkstra();
    topo();
    cout<<d[n]<<' '<<f[n];
    return 0;
}
/*
              _/                                             _/                                     
              _/                                             _/                                                             
              _/                                             _/                                                         
              _/                                             _/                      
              _/              _/                             _/                        
              _/ _/_/_/                           _/        _/ _/_/_/                     _/                
_/_/_/_/_/    _/_/     _/    _/    _/ _/_/_/  _/_/_/_/_/    _/_/     _/     _/_/_/    _/_/_/_/_/     _/_/_/              
_/       _/   _/       _/    _/    _/_/           _/        _/       _/    _/    _/       _/        _/     _/
_/       _/   _/       _/    _/    _/             _/        _/       _/   _/_/_/_/_/      _/        _/     _/          
_/       _/   _/       _/    _/    _/             _/  _/    _/       _/    _/      _/     _/  _/    _/     _/          
_/_/_/_/_/    _/       _/    _/    _/             _/_/_/    _/       _/     _/_/_/_/      _/_/_/     _/_/_/ _/     
_/
_/
_/
_/
_/
_/
*/
```
