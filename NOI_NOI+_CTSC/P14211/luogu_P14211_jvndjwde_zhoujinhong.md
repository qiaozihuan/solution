前言：一年前我看这题时还是个蓝题，不会做。今年上半年同学教会了我怎么做。今天联考没调出来。

先考虑只有链怎么做。

相交的也是链，枚举交链底 $x$，即找链底在 $x$ 子树内，链顶深度最小的两个，容易 Dsu 加 `set` 做到两个老哥。

若不只有链，则只有两个 lca 相同的拐弯的相交成一个拐弯的不会考虑到。

依旧枚举交链底 $x$，对于一个过 $x$ 的拐弯链，设其 $a$ 外的端点和 lca 分别为 $y,z$，我们希望找到另一个拐弯链其一个端点在 $x$ 内，另一个端点和 $y$ 的 lca 的深度尽可能大，经典的就是 dfn 序上前后缀，同理 Dsu 做到两个老哥。

注意要用 dfn 序求 lca ，不然是三个老哥。

Dsu 的一个细节是 lca 比当前点还深的没影响，直接不管，不用删除。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pb push_back
#define pii pair<int,int>
#define fi first
#define se second
const int N=2e5+5;
int n,k,fa[N],a[N],b[N],c[N],l,id1,id2;
int dfn[N],dn,id[N],st[N][20],dep[N],siz[N],son[N];
vector<int>ve[N];
void dfs(int x,int fa){
  siz[x]=1,dfn[x]=++dn,id[dn]=x,st[dn][0]=fa,dep[x]=dep[fa]+1;
  for(auto y:ve[x]){
    dfs(y,x),siz[x]+=siz[y];
    if(siz[y]>siz[son[x]]) son[x]=y;
  }
  return ;
}
int get(int x,int y){
  return dfn[x]<dfn[y]?x:y;
}
int lca(int x,int y){
  if(x==y) return x;
  x=dfn[x],y=dfn[y];
  if(x>y) swap(x,y);
  ++x;
  int k=__lg(y-x+1);
  return get(st[x][k],st[y-(1<<k)+1][k]);
}
vector<int>ad[N];
set<pii>se;
void run(int x,int vs){
  for(auto y:ve[x]) if(y!=son[x]) run(y,0);
  if(son[x]) run(son[x],1);
  for(int _=dfn[x];_<dfn[x]+siz[x];_++){
    int i=id[_];
    if(i==son[x]) _+=siz[i]-1;
    else{
      for(auto p:ad[i]) se.insert({dep[c[p]],p});
    }
  }
  if(se.size()>=2){
    auto it=se.begin();
    int fd,fid,sd,sid;
    tie(fd,fid)=*it,tie(sd,sid)=*(++it);
    if(dep[x]-sd>l) l=dep[x]-sd,id1=fid,id2=sid;
  }
  if(!vs) se.clear();
  return ;
}
void run2(int x,int vs){
  for(auto y:ve[x]) if(y!=son[x]) run2(y,0);
  if(son[x]) run2(son[x],1);
  for(int _=dfn[x];_<dfn[x]+siz[x];_++){
    int i=id[_];
    if(i==son[x]) _+=siz[i]-1;
    else{
      for(auto __:ad[i]){
        int p=abs(__),pp=(__>0?b[p]:a[p]),np;
        if(dep[c[p]]>=dep[x]) continue;
        auto it=se.lower_bound({dfn[pp],0});
        if(it!=se.end()){
          np=lca(id[(*it).fi],pp);
          if(dep[np]>dep[c[p]] && dep[x]+dep[np]-2*dep[c[p]]>l){
            l=dep[x]+dep[np]-2*dep[c[p]],id1=p,id2=abs((*it).se);
          }
        }
        if(it!=se.begin()){
          --it,np=lca(id[(*it).fi],pp);
          if(dep[np]>dep[c[p]] && dep[x]+dep[np]-2*dep[c[p]]>l){
            l=dep[x]+dep[np]-2*dep[c[p]],id1=p,id2=abs((*it).se);
          }
        }
        se.insert({dfn[pp],p});
      }
    }
  }
  if(!vs) se.clear();
  return ;  
}
int main(){ 
  ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
  cin>>n>>k;
  for(int i=2;i<=n;i++) cin>>fa[i],ve[fa[i]].pb(i);
  for(int i=1;i<=k;i++) cin>>a[i]>>b[i];
  dfs(1,0);
  for(int j=1;j<=__lg(n);j++){
    for(int i=1;i+(1<<j)-1<=n;i++) st[i][j]=get(st[i][j-1],st[i+(1<<(j-1))][j-1]);
  }
  for(int i=1;i<=k;i++) c[i]=lca(a[i],b[i]);
  for(int i=1;i<=k;i++){
    if(a[i]!=c[i]) ad[a[i]].pb(i);
    if(b[i]!=c[i]) ad[b[i]].pb(i);
  }
  run(1,0);
  for(int i=1;i<=n;i++) ad[i].clear();
  for(int i=1;i<=k;i++){
    if(a[i]==c[i] || b[i]==c[i]) continue;
    ad[a[i]].pb(i),ad[b[i]].pb(-i);
  }
  run2(1,1);
  if(!l) id1=1,id2=2;
  cout<<l<<'\n'<<id1<<" "<<id2<<'\n';
  return 0;
}
```

洛谷上会随机 T 一个点，多交几发就过了。
