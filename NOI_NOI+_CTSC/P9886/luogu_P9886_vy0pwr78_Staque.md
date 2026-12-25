不是很明白补集信息是怎么变成启发式合并板子的，于是自己研究了一个东西。

首先公式化地缩点建树，发现只有割边答案特殊，即为森林中其他树的答案和加上自己子树的答案和子树补集的答案，子树答案可以直接启发式合并和哈希表维护，这些其他题解都有涉及。

子树补集的答案考虑先重链剖分，我们一条一条链做，考虑先预处理出每一棵树的信息，维护最大值使用可删堆，每次取出一条重链，从下往上删轻子树和自己的节点即可处理出每个点的答案，一条链处理完之后，我们发现链顶子树为轻子树，于是直接加上链顶子树即可恢复整棵树原来的信息。

时间复杂度 $O(n\log^2 n)$，常数很小随便过。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>

bool Med;

#define u32 unsigned int
#define i64 long long
#define u64 unsigned long long
#define i128 __int128
#define ld long double
#define PII std::pair<int,int>
#define fi first
#define se second
#define il inline
#define pb push_back
#define mkp make_pair
#define inf 0x3f3f3f3f
#define inf64 0x3f3f3f3f3f3f3f3fll
#define SIZ(x) ((int)(x).size())
#define cl(x,y) memset((x),(y),sizeof((x)))
#define popcnt(x) __builtin_popcount(x)
#define rep(i,j,k) for(int (i)=(j);(i)<=(k);(i)++)
#define per(i,j,k) for(int (i)=(j);(i)>=(k);(i)--)
#define debug(...) fprintf(stderr,##__VA_ARGS__)

int mod=1e9+7;
template<typename T,typename U>il void add(T &x,const U &y){x+=y;if(x>=mod)x-=mod;}
template<typename T,typename U>il void sub(T &x,const U &y){x-=y;if(x<0)x+=mod;}
template<typename T,typename U>il void mul(T &x,const U &y){x=1ll*x*y%mod;}

template<typename T,typename U>il bool gmin(T &x,const U &y){return x>y?(x=y,1):0;}
template<typename T,typename U>il bool gmax(T &x,const U &y){return x<y?(x=y,1):0;}
void Freopen(){freopen("immortality.in","r",stdin);freopen("immortality.out","w",stdout);}

const int N=100005;

int n,m,a[N],b[N],col,cnt,buc[N],e[N][2],vis[N],rt[N];

std::vector<PII> G[N];

int dfn[N],low[N],stk[N],pos[N],top,tim;
void tarjan(int u,int lst){
  stk[++top]=u,dfn[u]=low[u]=++tim;
  for(auto v:G[u]){
    if(v.se==lst)continue;
    if(!dfn[v.fi]){
      tarjan(v.fi,v.se);
      gmin(low[u],low[v.fi]);
    }else gmin(low[u],dfn[v.fi]);
  }
  if(low[u]==dfn[u]){
    cnt++;
    while(1){
      int x=stk[top--];
      pos[x]=cnt;
      if(x==u)break;
    }
  }
}

using namespace __gnu_pbds;
int siz[N],ans[N],mx[N],res[N],dep[N],fa[N],id[N];
gp_hash_table<int,int> f[N],g[N],h[N];

struct Heap{
  std::priority_queue<int> pq,del;
  void init(){
    while(!pq.empty())pq.pop();
    while(!del.empty())del.pop();
    pq.push(0);
  }
  il void Add(int x){pq.push(x);}
  il void Del(int x){del.push(x);}
  il int top(){
    while(pq.size()&&del.size()&&pq.top()==del.top())
      pq.pop(),del.pop();
    return pq.top();
  }
}ds[N];

void dfs1(int u,int ff,int rtt){
  int mxs=0;vis[u]=1,dep[u]=dep[ff]+1,fa[u]=ff,rt[u]=rtt;
  for(auto v:f[u])gmax(mx[u],v.se);
  
  for(auto v:G[u]){
    if(v.fi==ff)continue;
    id[v.fi]=v.se,dfs1(v.fi,u,rtt);
    if(f[mxs].size()<f[v.fi].size())mxs=v.fi;
  }mx[u]=mxs;
  
  for(auto v:f[u])gmax(res[u],v.se);
  if(!mxs){ans[id[u]]=res[u];return;}
  
  f[u].swap(f[mxs]),gmax(res[u],res[mxs]);
  for(auto v:f[mxs]){
    f[u][v.fi]+=v.se;
    gmax(res[u],f[u][v.fi]);
  }

  for(auto v:G[u]){
    if(v.fi==ff||v.fi==mxs)continue;
    gmax(res[u],res[v.fi]);
    for(auto s:f[v.fi]){
      f[u][s.fi]+=s.se;
      gmax(res[u],f[u][s.fi]);
    }
  }

  ans[id[u]]=res[u];
}

void Del(int z,gp_hash_table<int,int> &x){
  for(auto v:x){
    ds[z].Del(g[z][v.fi]);
    g[z][v.fi]-=v.se;ds[z].Add(g[z][v.fi]);
  }
}
void Add(int z,gp_hash_table<int,int> &x){
  for(auto v:x){
    ds[z].Del(g[z][v.fi]);
    g[z][v.fi]+=v.se;ds[z].Add(g[z][v.fi]);
  }
}

int ord[N];
void soldown(){
  rep(i,1,n)vis[i]=0,h[pos[i]][a[i]]++;
  rep(i,1,n)g[rt[pos[i]]][a[i]]++;
  rep(i,1,cnt)for(auto v:g[i])ds[i].Add(v.se);
  rep(i,1,cnt)ord[i]=i;
  std::sort(ord+1,ord+1+cnt,[&](int x,int y){
    return dep[x]>dep[y];
  });
  
  rep(p,1,cnt){
    int u=ord[p];
    if(vis[u])continue;

    int x=u,lst=0;
    while(mx[x]==lst){
      for(auto v:G[x]){
        if(v.fi==fa[x]||v.fi==mx[x])continue;
        Del(rt[u],f[v.fi]);
      }
      Del(rt[u],h[x]);
      ans[id[x]]+=ds[rt[u]].top();
      vis[x]=1,lst=x,x=fa[x];
    }
    Add(rt[u],f[lst]);
  }
}

bool Mbg;
signed main(){
  std::cin.tie(0)->std::ios::sync_with_stdio(0);

  int TC;std::cin>>TC;

  while(TC--){
    std::cin>>n>>m;
    rep(i,1,n)std::cin>>a[i],b[i]=a[i];
    rep(i,1,m){
      int x,y;std::cin>>x>>y;
      G[x].pb({y,i}),G[y].pb({x,i});
      e[i][0]=x,e[i][1]=y;
    }

    std::sort(b+1,b+1+n),col=std::unique(b+1,b+1+n)-b-1;
    rep(i,1,n)a[i]=std::lower_bound(b+1,b+1+col,a[i])-b;

    rep(i,1,n)if(!dfn[i])tarjan(i,0);
    rep(i,1,n)buc[a[i]]++,f[pos[i]][a[i]]++,G[i].clear();
    rep(i,1,cnt)ds[i].init();

    rep(i,1,m){
      int x=e[i][0],y=e[i][1];
      if(pos[x]!=pos[y])G[pos[x]].pb({pos[y],i}),G[pos[y]].pb({pos[x],i});
    }
    rep(i,1,cnt)if(!vis[i])dfs1(i,0,i);
    soldown();

    int num=0;
    rep(i,1,cnt)num+=ds[i].top();
    rep(i,1,cnt)ans[id[i]]+=num-ds[rt[i]].top();


    rep(i,1,m)if(!ans[i])ans[i]=num;
    rep(i,1,m)std::cout<<ans[i]<<' ';
    std::cout<<"\n";

    rep(i,1,std::max(n,m)){
      G[i].clear();
      gp_hash_table<int,int>().swap(f[i]);
      gp_hash_table<int,int>().swap(h[i]);
      gp_hash_table<int,int>().swap(g[i]);
      siz[i]=ans[i]=res[i]=mx[i]=vis[i]=dfn[i]=low[i]=dep[i]=fa[i]=id[i]=buc[i]=0;
    }
    tim=top=cnt=0;
  }

  debug("MEMORY:%.3lfMB\n",(&Med-&Mbg)/1048576.0);
  debug("TIME:%.3Lfs\n",(ld)(clock())/CLOCKS_PER_SEC);
}
/*
*/
```
