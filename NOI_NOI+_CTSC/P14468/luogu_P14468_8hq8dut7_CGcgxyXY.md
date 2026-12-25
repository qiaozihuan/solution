# [P14468 [COCI 2025/2026 #1] 和谐 / Harmonija](https://www.luogu.com.cn/problem/P14468)
## Description
有一棵 $n$ 个结点的树。  

你需要回答 $q$ 次询问，每次给出两个节点 $u,v$。  
你需要给 $u$ 到 $v$ 路径上的节点染色，每个点为红色或者蓝色。  
需要保证从 $u$ 走到 $v$ 过程中的任意时刻，经过的红蓝两色点的数量之差不超过 $2$。  
求出合法方案的最大权值。

一个方案的权值是路径上所有点的权值之和，点 $u$ 被染成红色时权值为 $a_u$，染成蓝色时权值为 $b_u$。
## Solution
先考虑序列上怎么做。

由于差值不超过 $2$，这个值很小，可以考虑以红蓝差值作为状态进行 DP。

定义 $f_{i,x}$ 为走到第 $i$ 个点，红点比蓝点多走了 $x$ 个时的最大权值。  
其中 $x \in \{-2,-1,0,1,2\}$。  

有初始状态 $f_{0,0}=0,f_{0,x}=-\infty(x \ne 0)$。  

转移有 $f_{i,x}=\max(f_{i-1,x-1},f_{i-1,x+1})$，如果下标非法则认为 $f_{i-1,x}=-\infty$。

发现每个状态只和前一个有关，于是考虑使用矩阵加速。  
容易发现转移为 $(\max,+)$ 形式，所以使用 max-plus 矩阵。

将每个状态表示为矩阵 $\begin{bmatrix}f_{u,-2}&f_{u,-1}&f_{u,0}&f_{u,1}&f_{u,2}\end{bmatrix}$ 的形式。  

初始矩阵为 $\begin{bmatrix}-\infty&-\infty&0&-\infty&-\infty\end{bmatrix}$。

用矩阵刻画上述转移，得到转移矩阵为  
$\begin{bmatrix}-\infty&a_u&-\infty&-\infty&-\infty\\b_u&-\infty&a_u&-\infty&-\infty\\-\infty&b_u&-\infty&a_u&-\infty\\-\infty&-\infty&b_u&-\infty&a_u\\-\infty&-\infty&-\infty&b_u&-\infty\end{bmatrix}$。

询问时把初始矩阵和 $u$ 到 $v$ 路径上的转移矩阵乘起来就可以了。

由于不带修，可以使用倍增 / 线段树加数据结构维护。

这里我选择的是倍增。  

倍增的时间复杂度为 $O((n+q) a^3 \log n)$，空间复杂度为 $O(a^2(n\log n+q))$。  
其中 $a$ 为矩阵边长，值为 $5$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5;
const ll INF=1e18;
struct mat{
  ll a[5][5];
};
mat E(){
  mat res;
  rep(i,0,4) rep(j,0,4) res.a[i][j]=-INF;
  return res;
}
mat operator *(const mat &x,const mat &y){
  mat res=E();
  rep(i,0,4) rep(k,0,4) if(x.a[i][k]>-INF) rep(j,0,4) res.a[i][j]=max(res.a[i][j],x.a[i][k]+y.a[k][j]);
  return res;
}
mat I(){
  mat res=E();
  rep(i,0,4) res.a[i][i]=0;
  return res;
}
mat F0(){
  mat res=E();
  res.a[0][2]=0;
  return res;
}
int n,q;
int a[N],b[N];
int head[N],nxt[N<<1],to[N<<1],cnte;
void addedge(int u,int v){
  nxt[++cnte]=head[u];
  head[u]=cnte;
  to[cnte]=v;
}
mat up[17][N],dn[17][N];
int fa[17][N],dep[N];
mat get(int u){
  mat res=E();
  rep(i,0,3) res.a[i+1][i]=b[u],res.a[i][i+1]=a[u];
  return res;
}
void dfs(int u,int pr){
  dep[u]=dep[pr]+1;
  fa[0][u]=pr;
  up[0][u]=dn[0][u]=get(u);
  rep(i,1,16){
    fa[i][u]=fa[i-1][fa[i-1][u]];
    up[i][u]=up[i-1][u]*up[i-1][fa[i-1][u]];
    dn[i][u]=dn[i-1][fa[i-1][u]]*dn[i-1][u];
  }
  for(int i=head[u];i;i=nxt[i]) if(to[i]!=pr) dfs(to[i],u);
}
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>n>>q;
  rep(i,1,n) cin>>a[i];
  rep(i,1,n) cin>>b[i];
  rep(i,2,n){
    int u,v;
    cin>>u>>v;
    addedge(u,v);
    addedge(v,u);
  }
  rep(i,0,16) up[i][0]=dn[i][0]=I();
  dfs(1,0);
  while(q--){
    int u,v;
    cin>>u>>v;
    mat resu=F0(),resv=I();
    if(dep[u]>dep[v]) per(i,16,0) if(dep[u]-(1<<i)>=dep[v]) resu=resu*up[i][u],u=fa[i][u];
    if(dep[v]>dep[u]) per(i,16,0) if(dep[v]-(1<<i)>=dep[u]) resv=dn[i][v]*resv,v=fa[i][v];
    if(u==v) resu=resu*get(u)*resv;
    else{
      per(i,16,0) if(fa[i][u]!=fa[i][v]) resu=resu*up[i][u],resv=dn[i][v]*resv,u=fa[i][u],v=fa[i][v];
      if(u!=1) resu=resu*get(u)*get(fa[0][u])*get(v)*resv;
      else resu=resu*get(u)*resv;
    }
    ll res=-INF;
    rep(i,0,4) res=max(res,resu.a[0][i]);
    cout<<res<<'\n';
  }
  return 0;
}
```
