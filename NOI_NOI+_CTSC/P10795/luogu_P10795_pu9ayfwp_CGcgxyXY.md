# [P10795 『SpOI - R1』Lamborghini (Demo)](https://www.luogu.com.cn/problem/P10795)
## Description
给定一棵 $n$ 个点的无向树，每个点有点权 $a_u,b_u$。

记有向路径 $(u,v)$ 上 $a_x$ 最小的节点为 $x$，那么路径 $(u,v)$ 的权值是 $f(u,v)=[b_u \leq b_x \leq b_v]x$。

求出 $\sum_{u=1}^n\sum_{v=1}^nf(u,v)$。

保证 $a_u$ 互不相同。
## Solution
考虑把贡献拆到 $x$ 上面。

维护一个森林 $T$，初始为空。  
将所有节点按照 $a_x$ 降序加入。  
记 $S_1,S_2,\dots,S_k$ 是加入 $x$ 之后连通的 $k$ 个树。  
那么 $\forall i,j \in[1,k] \land i \ne j\land u \in S_i \land v \in S_j$，$f(u,v)=[b_u \leq b_x \leq b_v]x$。

发现这样不好维护，于是考虑一条一条加边。  
显然当且仅当 $(u,v)$ 的两个端点都被加入到 $T$ 中之后，$(u,v)$ 才会被加入到 $T$ 中。

那么可以定义 $w(u,v)=\min(a_u,a_v)$，然后按边权降序加入。

每加入一条边，就统计将要连接的两个连通块之间产生的贡献。

以及需要统计所有 $f(u,u)=u$，即答案初始化为 $\frac{n(n+1)}{2}$。

对于每一个连通块维护一个平衡树，使用启发式合并即可做到 $O(n \log^2n)$ 的时间复杂度。  
如果使用 Splay 加上 Finger Search 性质就能做到 $O(n \log n)$。

这里写的是 FHQ-Treap。

时间复杂度 $O(n \log^2 n)$，空间复杂度 $O(n)$。

由于需要找到平衡树的根，需要额外维护平衡树上面的父节点。

当然也可以使用线段树合并同时用并查集维护连通性，做到时空 $O(n \log n)$。
## Code
时间最大点 209ms，空间最大点 4.79MB。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N=1e5+5;
int n;
int a[N],b[N];
ll ans;
struct edge{
  int u,v,w;
  bool operator < (const edge &e) const {return w>e.w;}
}edg[N];
mt19937 rd(chrono::steady_clock::now().time_since_epoch().count());
struct node{
  int fa,lson,rson;
  int sz,key;
  unsigned pri;
}t[N];
#define fa(p) (t[p].fa)
#define ls(p) (t[p].lson)
#define rs(p) (t[p].rson)
inline void setfa(int u,int v){if(u) fa(u)=v;}
inline void up(int p){
  t[p].sz=t[ls(p)].sz+t[rs(p)].sz+1;
  setfa(ls(p),p);
  setfa(rs(p),p);
}
inline void split(int p,int x,int &l,int &r){
  if(!p) return void(l=r=0);
  if(t[p].key<=x){
    l=p;
    split(rs(p),x,rs(p),r);
    fa(r)=0;
  }
  else{
    r=p;
    split(ls(p),x,l,ls(p));
    fa(l)=0;
  }
  up(p);
}
inline int merge(int l,int r){
  if(!l||!r) return setfa(l|r,0),l|r;
  if(t[l].pri>t[r].pri){
    rs(l)=merge(rs(l),r);
    fa(l)=0;
    up(l);
    return l;
  }
  else{
    ls(r)=merge(l,ls(r));
    fa(r)=0;
    up(r);
    return r;
  }
}
inline int getfa(int u){while(fa(u)) u=fa(u);return u;}
inline void Merge(int p,int &q){
  fa(p)=0;
  if(!p) return;
  Merge(ls(p),q);
  Merge(rs(p),q);
  ls(p)=rs(p)=0;
  t[p].sz=1;
  int L,R,x;
  split(q,b[p],L,R);
  split(L,b[p]-1,L,x);
  q=merge(merge(L,merge(x,p)),R);
}
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>n;
  rep(i,1,n) cin>>a[i];
  rep(i,1,n) cin>>b[i];
  rep(i,1,n-1){
    int u,v;
    cin>>u>>v;
    edg[i]={u,v,min(a[u],a[v])};
  }
  ans=1LL*n*(n+1)/2;
  sort(edg+1,edg+n);
  rep(u,1,n) t[u]={0,0,0,1,b[u],rd()};
  rep(i,1,n-1){
    int u=edg[i].u,v=edg[i].v,x=a[u]<a[v]?u:v;
    u=getfa(u),v=getfa(v);
    if(t[u].sz>t[v].sz) swap(u,v);
    int lu,ru,lv,rv;
    int y=b[x];
    split(u,y,lu,ru);
    split(v,y-1,lv,rv);
    ans+=1LL*x*t[lu].sz*t[rv].sz;
    u=merge(lu,ru);
    v=merge(lv,rv);
    split(u,y-1,lu,ru);
    split(v,y,lv,rv);
    ans+=1LL*x*t[ru].sz*t[lv].sz;
    u=merge(lu,ru);
    v=merge(lv,rv);
    Merge(u,v);
  }
  cout<<ans<<'\n';
  return 0;
}
```
