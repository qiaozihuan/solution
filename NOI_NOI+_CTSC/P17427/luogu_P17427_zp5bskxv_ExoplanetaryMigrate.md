参考了一下[这篇题解](https://www.luogu.com.cn/article/kg546cmj)。

首先它是个 DAG，这个 $k$ 当分层图处理。先考虑不堵的情况，设 $f_{i,j}$ 为从 $1$ 到 $i$ 层为 $j$ 的最大收益和方案数，$g_{i,j}$ 为反图上从 $n$ 到 $i$ 层为 $j$ 的最大收益和方案数，dp 是简单的。

然后求出 DAG 的一个 $1$ 开始 $n$ 结束的拓扑序（事实上由于是 DAG 且起点和终点固定，到 $1$ 的边和从 $n$ 出发的边都没用），方便之后处理。

设点 $i$ 的拓扑序为 $bfn_i$，由于 DAG 上所有边的两边拓扑序一定递增，考虑每条边对答案的影响。具体地说，对于有向边 $(u,v)$，走过这条边拓扑序可以从 $bfn_u$ 跳到 $bfn_v$，中间的点都没有经过。因此这条边覆盖拓扑序区间 $[bfn_u+1,bfn_v-1]$。

所以某个点被堵时，必然有唯一的一条边从这个点左侧直接跳到右侧。这条边 $(u,v)$ 的贡献是 $f_{u,r}g_{u,t-r \bmod k}$，这里乘法定义为最大值相加，方案数相乘。

由于每条边覆盖的是一个区间，因此挂扫描线后枚举每个点计算贡献即可。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define fr for

using namespace std;
inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
const int N=100007,md=1e9+7;
struct node{
  int mx,cnt;
  node(){
    mx=-1;cnt=0;
  }
  node(const int&mxx,const int&cntt):mx(mxx),cnt(cntt){}
  bool operator<(const node&rhs)const{
    return mx==rhs.mx?cnt<rhs.cnt:mx<rhs.mx;
  }
  node operator+(const node&rhs)const{
    node res;
    if(mx>rhs.mx){
      res.mx=mx;res.cnt=cnt;
    }
    else if(mx<rhs.mx){
      res.mx=rhs.mx;res.cnt=rhs.cnt;
    }
    else{
      res.mx=mx;res.cnt=(cnt+rhs.cnt)%md;
    }
    return res;
  }
  node operator+(const int&x)const{
    return node(mx+x,cnt);
  }
}f[N][107],g[N][107];
vector<int>G[N],T[N];
bitset<N>vis1,vis2;
int w[N],c[N];
int n,m,k,t;
void dp1(int u){
  if(vis1[u])return;vis1[u]=1;
  if(u==n){
    f[u][w[u]%k]=node(c[u],1);
    return;
  }
  fr(auto v:G[u]){
    dp1(v);
    fr(int i=0;i<k;i++){
      if(f[v][i].mx <0)continue;
      f[u][(i+w[u])%k]=f[u][(i+w[u])%k]+(f[v][i]+c[u]);
    }
  }
}
void dp2(int u){
  if(vis2[u])return;vis2[u]=1;
  if(u==1){
    g[u][w[u]%k]=node(c[u],1);
    return;
  }
  fr(auto v:T[u]){
    dp2(v);
    fr(int i=0;i<k;i++){
      if(g[v][i].mx <0)continue;
      g[u][(i+w[u])%k]=g[u][(i+w[u])%k]+(g[v][i]+c[u]);
    }
  }
}

int bfn[N],deg[N];node ans[N];

vector<node>add[N],del[N];

signed main(){
  int T_=read();
  while(T_--){
    n=read(),m=read();
    fr(int i=1;i<=n;i++){
      G[i].clear();
      T[i].clear();
      add[i].clear();del[i].clear();
      vis1[i]=0;vis2[i]=0;deg[i]=0;
      w[i]=read();c[i]=read();
    }
    fr(int i=1;i<=m;i++){
      int u=read(),v=read();
      if(u==n||v==1||u==v)continue;
      G[u].push_back(v);T[v].push_back(u);
      deg[v]++;
    }
    k=read(),t=read();
    fr(int i=1;i<=n;i++){
      fr(int j=0;j<k;j++){
        f[i][j]=g[i][j]=node(-1,0);
      }
    }
    fr(int i=1;i<=n;i++)if(!vis1[i])dp1(i);
    fr(int i=1;i<=n;i++)if(!vis2[i])dp2(i);
    queue<int>q;
    fr(int i=1;i<=n;i++)if(!deg[i])q.push(i);
    int tmr=0;
    while(q.size()){
      int u=q.front();q.pop();
      if(u==n&&q.size()){
        u=q.front();q.pop();q.push(n);
      }
      bfn[u]=++tmr;
      fr(auto v:G[u])if(--deg[v]==0)q.push(v);
    }

    fr(int u=1;u<=n;u++){
      fr(auto v:G[u]){
        node best;
        fr(int r=0;r<k;r++){
          int nr=(t-r+k)%k;
          if(f[v][r].mx<0||g[u][nr].mx<0)continue;
          node cand(f[v][r].mx+g[u][nr].mx, f[v][r].cnt*g[u][nr].cnt%md);
          best=best+cand;
        }
        if(best.mx <0)continue;
        int l=bfn[u]+1,r=bfn[v]-1;
        if(l>r)continue;
        add[l].push_back(best);
        del[r].push_back(best);
      }
    }
    multiset<node>s;
    unordered_map<int,int>mp;
    fr(int u=1;u<=n;u++){
      fr(auto p:add[u]){
        s.insert(p);
        (mp[p.mx]+=p.cnt)%=md;
      }
      if(s.size()){
        auto it=--s.end();
        ans[u]=node(it->mx,mp[it->mx]%md);
      }
      else ans[u]=node(-1,0);
      fr(auto p:del[u]){
        s.erase(s.find(p));
        mp[p.mx]=((mp[p.mx]-p.cnt)%md+md)%md;
      }
    }
    fr(int i=1;i<=n;i++){
      if(ans[bfn[i]].mx ==-1)puts("-1");
      else printf("%lld %lld\n",ans[bfn[i]].mx ,ans[bfn[i]].cnt );
    }
  }
	return 0;
}

```

:::
