# [P12511 [集训队互测 2024] 树上简单求和](https://www.luogu.com.cn/problem/P12511)
## Description
有 $n$ 个节点，第 $x$ 个节点有点权 $a_x$，有两棵树分别独立地连接了这 $n$ 个点，两棵树点权是共用的。

你需要进行 $m$ 次操作，每次操作给定 $x,y,k$，进行以下两步：
1. 将第一棵树上 $x,y$ 之间最短路径上所有节点的点权增加 $k$；
2. 求第二棵树上 $x,y$ 之间最短路径上的点权和对 $2^{64}$ 取模的结果。

## Solution
这里介绍两种做法。  

第一种时间 $O(n\log n+m\sqrt {n \log n})$，空间 $O(n \log n)$。  
第二种时间 $O((n+m) \sqrt n)$，空间 $O(n\sqrt n)$。

但是第二种跑得很慢，可能是我实现问题。

### Sol 1
考虑用树剖把第一棵树的链加转到 dfs 序上变成 $O(\log n)$ 次区间加，然后维护第二棵树的到根路径点权和，查询时求出来 $\operatorname{lca}$ 然后树上差分。  

显然不太能 $\operatorname{polylog}$。

于是先考虑分块，比较自然的想法是对第一棵树的 dfs 序分块，记块长为 $B$。

那么一次链加最多涉及 $O(\frac{n}{B})$ 个整块，$O(\log n)$ 个散块。

对于散块可以直接暴力修改点的点权，使用分块即可做到 $O(1)$ 单点加 $O(\sqrt n)$ 查询到根路径和。  

所以散块的修改是 $O(B \log n)$，查询是 $O(\sqrt n)$。

整块直接打 tag，然后在查询时枚举每一个块计算贡献，复杂度 $O(\frac{n}{B})$。  

一个朴素的想法是记录第二棵树上每一个点到根路径上第一棵树的 dfs 序在第 $i$ 个块的点数，同样使用树上差分计算点数即可。  
这样查询是 $O(\frac{n}{B})$ 的，可以接受，但是预处理和空间都变成了 $O(\frac{n^2}{B})$，$B$ 只能取到 $O(\sqrt n)$ 左右，复杂度不够优秀。

由于每一个点所在的块是唯一的，可以在第二棵树上选取若干个关键点，只记录这些点到根路径上第一棵树的 dfs 序在第 $i$ 个块的点数。  
查询先差分成到根查询，可以先跳到祖先中的第一个关键点，把这段路径上的点的贡献统计了，然后利用关键点信息查询。

一个比较好的方案是按照第二棵树上每一个点的 $dep_u \bmod B$ 分组，取点数最小的一组和根作为关键点。  

由于只有 $B$ 组，最小的一组点数肯定是不超过 $\lfloor \frac{n}{B} \rfloor$ 的，这样预处理和空间都变成了 $O(\frac{n^2}{B^2})$。  
查询部分统计整块贡献变成了 $O(B+\frac{n}{B})$。

不考虑求 $\operatorname{lca}$，时间复杂度是 $O(\frac{n^2}{B^2}+m(B \log n+\frac{n}{B}+\sqrt n))$，空间复杂度是 $O(B+\frac{n^2}{B^2})$。

取 $B=\sqrt{\frac{n}{\log n}}$ 可以得到时间复杂度为 $O(n \log n+m \sqrt{n \log n})$，空间复杂度为 $O(n \log n)$。

### Sol 2
考虑维护第一棵树到根加和第二棵树到根和。

在第一棵树上取若干个关键点。  
可以采用与 Sol 1 类似的方法，取块长为 $B$，按照第一棵树上每一个点的 $dep_u \bmod B$ 分组，取点数最小的一组和根作为关键点。

修改可以先暴力跳到祖先中第一个关键点，路径上最多 $B$ 个点暴力修改，在第二棵树的 dfs 序上维护单点加到根和，用分块就可以做到 $O(1)$ 修改 $O(\sqrt n)$ 查询。   
祖先的关键点可以直接打上 tag。  

查询可以直接先差分出散块贡献，$O(\sqrt n)$ 查询到根和即可。  

然后枚举每一个整块，计算第二棵树到根路径和第一棵树第 $i$ 个关键点到根路径上点集的交的大小，可以直接预处理，复杂度 $O(\frac{n^2}{B})$。  
这里不能再找关键点是因为第二棵树上一个点可能在第一棵树上多个关键点到根路径上。

预处理之后可以 $O(1)$ 计算，复杂度 $O(\frac{n}{B})$。

总时间复杂度 $O(\frac{n^2}{B}+m(B+\frac{n}{B}))$，空间复杂度 $O(\frac{n^2}{B})$。

取 $B=\sqrt n$ 可以得到时间 $O((n+m) \sqrt n)$，空间 $O(n\sqrt n)$。
## Code
:::info[Sol 1]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N=2e5+5,B=2100,L=200;
int n,m;
ull a[N];
int len,num,pos[N],bl[B],br[B];
int kd,cnt[B][B],buc[L];
int idx[N],tot;
int lth,po[N],le[B],ri[B];
ull sum[B],val[N],tag[B];
inline void add(int p,ull x){
  val[p]+=x,sum[po[p]]+=x;
}
void pathadd(int l,int r,ull x);
ull psum(int u);
struct tree{
  vector <int> g[N];
  int fa[N],dep[N],sz[N],son[N];
  void dfs1(int u,int pr){
    fa[u]=pr;
    dep[u]=dep[pr]+1;
    sz[u]=1;
    for(int v:g[u]) if(v!=pr){
      dfs1(v,u);
      sz[u]+=sz[v];
      if(sz[son[u]]<sz[v]) son[u]=v;
    }
  }
  int top[N],dfn[N],nod[N],tot;
  void dfs2(int u,int tp){
    top[u]=tp;
    dfn[u]=++tot;
    nod[tot]=u;
    if(son[u]) dfs2(son[u],tp);
    for(int v:g[u]) if(v!=fa[u]&&v!=son[u]) dfs2(v,v);
  }
  int lca(int u,int v){
    while(top[u]!=top[v]) dep[top[u]]>dep[top[v]]?u=fa[top[u]]:v=fa[top[v]];
    return dep[u]<dep[v]?u:v;
  }
  void pre(){
    dfs1(1,0);
    dfs2(1,1);
  }
  void add(int u,int v,ull x){
    while(top[u]!=top[v]){
      if(dep[top[u]]<dep[top[v]]) swap(u,v);
      pathadd(dfn[top[u]],dfn[u],x);
      u=fa[top[u]];
    }
    if(dep[u]>dep[v]) swap(u,v);
    pathadd(dfn[u],dfn[v],x);
  }
}t1,t2;
void dfs(int u,int x){
  if(u==1||t2.dep[u]%len==kd){
    idx[u]=++tot;
    rep(i,1,num) cnt[tot][i]=cnt[idx[x]][i];
    for(int y=u;y!=x;y=t2.fa[y]) ++cnt[tot][pos[t1.dfn[y]]];
    x=u;
  }
  for(int v:t2.g[u]) if(v!=t2.fa[u]) dfs(v,x);
}
inline void nodeadd(int u,ull x){
  add(t2.dfn[u],x);
  if(t2.dfn[u]+t2.sz[u]<=n) add(t2.dfn[u]+t2.sz[u],-x);
}
void pathadd(int l,int r,ull x){
  int pl=pos[l],pr=pos[r];
  if(pl==pr){
    rep(i,l,r) nodeadd(t1.nod[i],x);
    return;
  }
  rep(i,l,br[pl]) nodeadd(t1.nod[i],x);
  rep(i,bl[pr],r) nodeadd(t1.nod[i],x);
  rep(i,pl+1,pr-1) tag[i]+=x;
}
ull psum(int u){
  int p=t2.dfn[u],q=po[p];
  ull res=0;
  rep(i,le[q],p) res+=val[i];
  rep(i,1,q-1) res+=sum[i];
  return res;
}
void qy(int u,int v){
  int x=t2.lca(u,v),y=t2.fa[x];
  ull res=psum(u)+psum(v)-psum(x)-psum(y);
  for(;!idx[u];u=t2.fa[u]) res+=tag[pos[t1.dfn[u]]];
  for(;!idx[v];v=t2.fa[v]) res+=tag[pos[t1.dfn[v]]];
  for(;!idx[x];x=t2.fa[x]) res-=tag[pos[t1.dfn[x]]];
  for(;y&&!idx[y];y=t2.fa[y]) res-=tag[pos[t1.dfn[y]]];
  rep(i,1,num) res+=tag[i]*(cnt[idx[u]][i]+cnt[idx[v]][i]-cnt[idx[x]][i]-cnt[idx[y]][i]);
  cout<<res<<'\n';
}
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>n>>m;
  rep(u,1,n) cin>>a[u];
  rep(i,2,n){
    int u,v;
    cin>>u>>v;
    t1.g[u].push_back(v);
    t1.g[v].push_back(u);
  }
  rep(i,2,n){
    int u,v;
    cin>>u>>v;
    t2.g[u].push_back(v);
    t2.g[v].push_back(u);
  }
  t1.pre(),t2.pre();
  len=sqrt(n/__lg(n+1)+1);
  rep(i,1,n) pos[i]=(i-1)/len+1;
  num=pos[n];
  rep(i,1,num) bl[i]=br[i-1]+1,br[i]=br[i-1]+len;
  br[num]=n;
  lth=sqrt(n);
  rep(i,1,n) po[i]=(i-1)/lth+1;
  rep(i,1,po[n]) le[i]=ri[i-1]+1,ri[i]=ri[i-1]+lth;
  ri[po[n]]=n;
  rep(u,1,n) nodeadd(u,a[u]);
  rep(u,1,n) ++buc[t2.dep[u]%len];
  rep(i,1,len-1) if(buc[i]<buc[kd]) kd=i;
  dfs(1,0);
  while(m--){
    int u,v;
    ull x;
    cin>>u>>v>>x;
    t1.add(u,v,x);
    qy(u,v);
  }
  return 0;
}


```
:::
:::info[Sol 2]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N=2e5+5,B=500;
int n,m;
ull a[N];
struct tree{
  vector <int> g[N];
  int fa[N],dep[N],sz[N],son[N],top[N];
  int dfn[N],nod[N],tot;
  void dfs1(int u,int pr){
    fa[u]=pr;
    dep[u]=dep[pr]+1;
    sz[u]=1;
    dfn[u]=++tot;
    nod[tot]=u;
    for(int v:g[u]) if(v!=pr){
      dfs1(v,u);
      sz[u]+=sz[v];
      if(sz[son[u]]<sz[v]) son[u]=v;
    }
  }
  void dfs2(int u,int tp){
    top[u]=tp;
    for(int v:g[u]) if(v!=fa[u]) dfs2(v,v==son[u]?tp:v);
  }
  int lca(int u,int v){
    while(top[u]!=top[v]) dep[top[u]]>dep[top[v]]?u=fa[top[u]]:v=fa[top[v]];
    return dep[u]<dep[v]?u:v;
  }
  void pre(){
    dfs1(1,0);
    dfs2(1,1);
  }
}t1,t2;
int len,idx[N],tot;
int buc[B],dep;
int b[N],cnt[N][B];
ull tag[B];
void dfs1(int u){
  ++b[u];
  if(t1.dep[u]%len==dep||u==1){
    idx[u]=++tot;
    rep(i,1,n) cnt[t2.nod[i]][tot]=cnt[t2.fa[t2.nod[i]]][tot]+b[t2.nod[i]];
  }
  for(int v:t1.g[u]) if(v!=t1.fa[u]) dfs1(v);
  --b[u];
}
int num,pos[N],bl[B],br[B];
ull val[N],sum[B];
inline void add(int p,ull x){val[p]+=x,sum[pos[p]]+=x;}
inline void node_add(int u,ull x){add(t2.dfn[u],x);add(t2.dfn[u]+t2.sz[u],-x);}
inline void rp_add(int u,ull x){
  if(!u) return;
  for(;!idx[u];u=t1.fa[u]) node_add(u,x);
  tag[idx[u]]+=x;
}
inline ull rp_sum(int u){
  if(!u) return 0;
  int p=t2.dfn[u],q=pos[p];
  ull res=0;
  rep(i,bl[q],p) res+=val[i];
  rep(i,1,q-1) res+=sum[i];
  return res;
}
void add(int u,int v,ull d){
  int x=t1.lca(u,v),y=t1.fa[x];
  rp_add(u,d),rp_add(v,d);
  rp_add(x,-d),rp_add(y,-d);
}
void qry(int u,int v){
  int x=t2.lca(u,v),y=t2.fa[x];
  ull res=rp_sum(u)+rp_sum(v)-rp_sum(x)-rp_sum(y);
  rep(i,1,tot) res+=tag[i]*(cnt[u][i]+cnt[v][i]-cnt[x][i]-cnt[y][i]);
  cout<<res<<'\n';
}
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>n>>m;
  rep(u,1,n) cin>>a[u];
  rep(i,2,n){
    int u,v;
    cin>>u>>v;
    t1.g[u].push_back(v);
    t1.g[v].push_back(u);
  }
  rep(i,2,n){
    int u,v;
    cin>>u>>v;
    t2.g[u].push_back(v);
    t2.g[v].push_back(u);
  }
  t1.pre(),t2.pre();
  len=sqrt(n);
  rep(u,1,n) ++buc[t1.dep[u]%len];
  rep(i,1,len-1) if(buc[i]<buc[dep]) dep=i;
  dfs1(1);
  rep(i,1,n) pos[i]=(i-1)/len+1;
  num=pos[n];
  rep(i,1,num) bl[i]=br[i-1]+1,br[i]=min(n,br[i-1]+len);
  rep(u,1,n) node_add(u,a[u]);
  while(m--){
    int u,v;
    ull d;
    cin>>u>>v>>d;
    add(u,v,d);
    qry(u,v);
  }
  return 0;
}

```
:::
