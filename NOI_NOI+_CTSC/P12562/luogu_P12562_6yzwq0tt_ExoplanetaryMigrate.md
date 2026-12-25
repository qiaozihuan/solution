气死我了模拟赛 T3 调了一整场，然后赛后发现这题 T4 是操作分块水题。

首先考虑不带修改怎么做。首先树形 dp 求出最近的启用点的距离，记作 $f_u$。设 $x$ 为叶子 $w$ 离路径 $(u,v)$ 最近的点，那么答案可以转化为 $dis_{u,w}+dis_{v,w}+1=dis_{u,v}+2dis_{w,x}+1$。然后把 $f$ 当点权查路径最小值即可，用线性预处理的数据结构维护即可。

带修改的话，把修改的点记录一下，这些点直接暴力，没修改的点按照上面的算法做，然后每根号次暴力重构一遍。

使用 RMQ LCA 即可做到根号复杂度。时间复杂度 $O(n \sqrt q+n \operatorname{poly}( \log n))$

卡常建议：

- 树形 dp 不要递归 dfs，在 dfn 上 dp 会快一些。

- 不要用 `unordered_set` 存修改点，常数巨大，拿静态数组存。

- 树剖部分记录链顶到它的信息，这样每次查询只要查一次线段树，查树链 $\min$ 复杂度优化到单老哥。

- 暴力查修改点时答案达到下界就停。

- 乱调块长，或者带权分块，最优块长视实现而定，由于重构常数较大建议调大一点，我这边最优块长大概是五六千。

注意**本题极度卡常**。放一个被卡了的代码，仅供参考：

:::info[代码]
```cpp
#include <bits/stdc++.h>
//#define int long long
#define fr for

using namespace std;

inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);ch=getchar();
	}
	return f?-x:x;
}

const int N=2e5+7,B=1754;
int n,q;
int d[N],f[N],s[N],hson[N],top[N];
int tmr,dfn[N],nfd[N];
vector<int>G[N];
unordered_set<int>leaf;
int st[20][N];
void dfs1(int u,int fa){
  f[u]=fa;s[u]=1;d[u]=d[fa]+1;
  fr(auto v:G[u]){
    if(v==fa)continue;
    dfs1(v,u);
    s[u]+=s[v];
    if(s[v]>s[hson[u]]||!hson[u])hson[u]=v;
  }
}

void dfs2(int u,int t){
  st[0][dfn[u]=++tmr]=f[u];
  nfd[tmr]=u;
  top[u]=t;
  if(hson[u])dfs2(hson[u],t);
  fr(auto v:G[u]){
    if(v==f[u]||v==hson[u])continue;
    dfs2(v,v);
  }
}

int lca(int u,int v){
  if(u==v)return u;
  u=dfn[u];v=dfn[v];
  if(u>v)swap(u,v);
  u++;
  int k=__lg(v-u+1);
  int x=st[k][u],y=st[k][v-(1<<k)+1];
  return dfn[x]<dfn[y]?x:y;
}

int dis(int x,int y){
  return d[x]+d[y]-2*d[lca(x,y)];
}

unordered_set<int>upds,active;
int up[N],down[N];
int vis[N],tmp[N];

int op[N],tx[N],ty[N],L[N],R[N];

void dp(int u){
  if(vis[u]&&(upds.find(u)==upds.end()))up[u]=down[u]=0;
  else up[u]=down[u]=0x3f3f3f3f;
  
//  up[u]=min(up[u],up[f[u]]+1);
  fr(auto v:G[u]){
    if(v!=f[u]){
      dp(v);
      down[u]=min(down[u],down[v]+1);
    }
  }
}
void dp2(int u){
  up[u]=min(up[u],down[u]);
  fr(auto v:G[u]){
    if(v==f[u])continue;
    up[v]=min(up[v],up[u]+1);
    dp2(v);
  }
}
namespace sgt{
  int mn[N<<2];
  #define mid ((l+r)>>1)
  #define lc (u<<1)
  #define rc ((u<<1|1))
  void up(int u){
    mn[u]= min(mn[lc],mn[rc]);
  }
  void build(int u,int l,int r){
    if(l==r)return void( (mn[u]=min(::up[nfd[l]],down[nfd[l]]))   );
    build(lc,l,mid);
    build(rc,mid+1,r);
    up(u);
  }
  int qry(int u,int l,int r,int ql,int qr){
    int res=0x3f3f3f3f;
    if(ql<=l&&r<=qr)return mn[u];
    if(ql<=mid)res=min(res,qry(lc,l,mid,ql,qr));
    if(qr>mid)res=min(res,qry(rc,mid+1,r,ql,qr));
    return res;
  }
}
using sgt::qry;

int qpath(int x,int y){
  int res=0x3f3f3f3f;
  while(top[x]!=top[y]){
    if(d[top[x]]<d[top[y]])swap(x,y);
    res=min(res,qry(1,1,n,dfn[top[x]],dfn[x]));
    x=f[top[x]];
  }
  if(d[x]>d[y])swap(x,y);
  res=min(res,qry(1,1,n,dfn[x],dfn[y]));
  return res;
}
signed main(){
//  freopen("bridge7.in","r",stdin);
//  freopen("bridge.out","w",stdout);
   n=read(),q=read();
   up[0]=0x3f3f3f3f;
  fr(int i=1;i<n;i++){
    int u=read(),v=read();
    G[u].push_back(v);
    G[v].push_back(u);
  }
  dfs1(1,0);dfs2(1,1);
  fr(int i=1;i<=__lg(n);i++){
    fr(int j=1;j+(1<<i)-1<=n;j++){
      int x=st[i-1][j],y=st[i-1][j+(1<<(i-1))];
      st[i][j]=(dfn[x]<dfn[y]?x:y);
    }
  }
  int num=q/B+(q%B!=0);
//  cerr<<num;
  fr(int i=1;i<=num;i++){
    L[i]=R[i-1]+1;R[i]=L[i]+B-1;
  }
  R[num]=q;
  fr(int j=1;j<=num;j++){
    fr(int i=1;i<=n;i++){
      vis[i]=tmp[i];
    }
    active.clear();
    
    fr(int i=L[j];i<=R[j];i++){
      op[i]=read();
      switch(op[i]){
        case 1:{
          tx[i]=read();
          upds.insert(tx[i]);
          break;
        }
        case 2:{
          tx[i]=read();ty[i]=read();
          break;
        }
      }
    }
    fr(auto x:upds){
      if(vis[x])active.insert(x);
    }
    dp(1);dp2(1);
    sgt::build(1,1,n);
    upds.clear();
    fr(int i=L[j];i<=R[j];i++){
      switch(op[i]){
        case 1:{
          int u=tx[i];
          if(active.find(u)==active.end())active.insert(u);
          else active.erase(u);
          tmp[u]^=1;
          break;
        }
        case 2:{
          int u=tx[i],v=ty[i];
          int ans=2*qpath(u,v)+dis(u,v);
          fr(auto x:active){
            ans=min(ans,dis(x,u)+dis(x,v));
          }
          if(ans>=0x3f3f3f3f)puts("-1");
          else printf("%d\n",ans);
          break;
        }
      }
    }
  }
	return 0;
}
/*
7 11
 1 2
 2 3
 1 4
 2 5
 4 6
 4 7
 1 6
 1 3
 2 1 6
 2 1 2
 1 7
 2 5 4
 2 6 3
 1 6
 1 3
 1 5
 2 6 3
 
 3 2
1 2
 1 3
 1 3
 2 1 2

*/
```

:::
