# [P4416 [COCI 2017/2018 #1] Plahte](https://www.luogu.com.cn/problem/P4416#)
## Description
平面直角坐标系上有 $n$ 个矩形，保证矩形之间两两要么包含要么不交。  
有 $m$ 次染色操作，每次给一个点 $(x,y)$ 染上颜色 $c$。

求出所有操作完成之后，每个矩形内的颜色个数。
## Solution
首先注意到题目的特殊性质：矩形之间两两要么包含要么不交。  

那么矩形可以抽象成一个森林。

如果 $x$ 被 $y$ 包含，那么 $y$ 是 $x$ 的祖先。  

不被任何矩形包含的矩形是一个根。  
一个节点的父亲是其最小的祖先矩形。  
但是为了处理，可以添加一个虚拟矩形 $0$ 作为根把森林连接成一棵树。

每一个染色操作也可以挂到树的节点上。  
具体地，每一个操作 $(x,y,c)$ 会挂到包含点 $(x,y)$ 的最小矩形 $u$ 上。  
并且 $(x,y,c)$ 可以染到 $u$ 及其所有祖先。  

考虑如何建树和挂颜色。

可以使用扫描线。  

按 $y$ 坐标升序扫描，维护与 $x$ 轴平行的扫描线。  
同时使用数据结构维护覆盖扫描线上每个点的最小矩形的编号。  
由于值域比较大，需要使用离散化。

把每一个矩形拆成一次查询并加入和一次删除。  

矩形 $x$ 的查询并加入在线段 $(a,b),(c,b)$ 上，扫描到的时候先查询覆盖 $[a,c]$ 内任意一点的最小矩形编号作为 $x$ 的父亲，然后将区间 $[a,c]$ 的值全部修改为 $x$。  

矩形 $x$ 的删除在线段 $(a,d),(c,d)$ 上，处理完 $y=d$ 的所有查询和加入之后，将 $[a,c]$ 的值全部修改回 $fa_x$。  

一次染色可以直接挂到 $(x,y)$ 上，扫描到的时候查询 $(x,y)$ 的值就是该次染色对应的节点。  

根据上述过程，数据结构需要维护区间赋值和单点查询，使用线段树即可。

建完树之后，问题变成：  
给定一棵有根树，每个节点上挂了若干个颜色，求出每个子树内的颜色种类数。  

显然可以用 dfs 序转到区间上。  
注意这里的 dfs 序不是通常意义上的 dfs 序，维护的是染色操作而不是节点。

同 [P1972 [SDOI2009] HH 的项链](https://www.luogu.com.cn/problem/P1972)，维护 dfs 序列上与第 $x$ 次操作染的颜色相同的上一次操作的编号 $pre_x$。  
特别地，如果不存在之前的操作与第 $x$ 次同色，则认为 $pre_x=0$。   
注意颜色值域比较大，也需要离散化。  
那么区间 $[l,r]$ 颜色种类数就是 $\sum_{i \in [l,r]} [pre_i<l]=\sum_{i \le r} [pre_i<l]-\sum_{i <l} [pre_i<l]$。  
由定义，显然有 $pre_x<x$，那么 $\forall i \in [1,l-1],pre_i<l$。  
所以答案就是 $\sum_{i \le r} [pre_i<l]-(l-1)$。

显然不用把 dfs 序求出来。  
记点 $u$ 对应的 dfs 序区间为 $(in_u,out_u]$。  

维护一个全局计数 $ct$ 表示现在已经加入的染色数。  

通过 dfs 统计答案。

显然访问到 $u$ 时的 $ct$ 就是 $in_u$，回溯时的 $ct$ 就是 $out_u$。  
每一个节点对应的查询区间就是 $[in_u+1,out_u]$（可能为空）。  

用一个 BIT 维护 $pre_x$ 的值，每到达一个点，先将答案减去 $ct$（对应 $-(l-1)$ 项）。  
然后加入这个点上所有的染色并维护 $pre_x$ 和 BIT。  
再访问所有子节点。  
访问完成之后将答案加上 $[0,in_u]$ 内的 $pre_x$ 数量（对应 $\sum_{i \le r} [pre_i<l]$ 项）。  

复杂度：  
离散化 $O((n+m)\log (n+m))$，扫描线 $O((n+m)\log(n+m))$，dfs 统计 $O((n+m) \log m)$。

所以时间复杂度 $O((n+m)\log (n+m))$。

空间复杂度为线性 $O(n+m)$。  

## Code
由于初始扫描线上所有的节点对应父节点都是 $0$ 以及全局数组初始化 $0$，可以不建树。  
由于 $pre_x$ 可能为 $0$，BIT 需要维护 $[0,m]$，为了方便将所有下标都 $+1$ 变成 $[1,m+1]$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N=8e4+5,M=24e4+5;
int n,m;
struct op{
  int y,xl,xr,typ,id;
  bool operator < (const op &x) const{return y==x.y?typ>x.typ:y<x.y;}
}a[M];
int cnt;
int val[M],tot,vc[N],totc;
void ins(int x){val[++tot]=x;}
void dc(int &x){x=lower_bound(val+1,val+tot+1,x)-val;}
int fa[N];
vector <int> g[N],col[N];
struct node{
  int val,tag;
  void cov(int x){val=x;tag=x;}
}tr[M<<2];
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define mid ((pl+pr)>>1)
void down(int p){
  if(tr[p].tag!=-1){
    tr[ls(p)].cov(tr[p].tag);
    tr[rs(p)].cov(tr[p].tag);
    tr[p].tag=-1;
  }
}
void upd(int p,int pl,int pr,int l,int r,int x){
  if(l<=pl&&pr<=r){tr[p].cov(x);return;}
  down(p);
  if(l<=mid) upd(ls(p),pl,mid,l,r,x);
  if(r>mid) upd(rs(p),mid+1,pr,l,r,x);
}
int qry(int x){
  int p=1,pl=1,pr=tot;
  while(pl!=pr) down(p),x<=mid?(p=ls(p),pr=mid):(p=rs(p),pl=mid+1);
  return tr[p].val;
}
int t[N];
void add(int p,int x){while(p<=m+1) t[p]+=x,p+=p&-p;}
int sum(int p){int res=0;while(p) res+=t[p],p&=p-1;return res;}
int pos[N];
int ans[N],ct;
void dfs(int u){
  ans[u]-=ct;
  int l=ct;
  for(int c:col[u]) add(pos[c]+1,1),pos[c]=++ct;
  for(int v:g[u]) dfs(v);
  ans[u]+=sum(l+1);
}
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0),cout.tie(0);
  cin>>n>>m;
  rep(i,1,n){
    int xl,yl,xr,yr;
    cin>>xl>>yl>>xr>>yr;
    a[++cnt]={yl,xl,xr,1,i};
    a[++cnt]={yr,xl,xr,-1,i};
    ins(xl),ins(xr);
  }
  rep(i,1,m){
    int x,y,c;
    cin>>x>>y>>c;
    a[++cnt]={y,x,x,0,c};
    ins(x),vc[++totc]=c;
  }
  sort(val+1,val+tot+1);
  sort(vc+1,vc+totc+1);
  tot=unique(val+1,val+tot+1)-(val+1);
  totc=unique(vc+1,vc+totc+1)-(vc+1);
  rep(i,1,cnt){
    dc(a[i].xl),dc(a[i].xr);
    if(!a[i].typ) a[i].id=lower_bound(vc+1,vc+totc+1,a[i].id)-vc;
  }
  sort(a+1,a+cnt+1);
  rep(i,1,cnt){
    int x=a[i].id;
    if(a[i].typ==1){
      fa[x]=qry(a[i].xl);
      g[fa[x]].push_back(x);
      upd(1,1,tot,a[i].xl,a[i].xr,x);
    }
    else if(!a[i].typ) col[qry(a[i].xl)].push_back(x);
    else upd(1,1,tot,a[i].xl,a[i].xr,fa[x]);
  }
  dfs(0);
  rep(i,1,n) cout<<ans[i]<<'\n';
  return 0;
}
```
