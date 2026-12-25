先考虑只有一种车。当存在不同的 $i,j,k$ 使 $\min(B_{i,k},B_{k,j})>B_{i,k}$ 显然无解。限制是一个最小瓶颈路的形式，考虑建出邻接矩阵 $B$ 的最大生成树。此时根据最大生成树，有 $B_{i,j}$ 小于等于 $i\rightsquigarrow j$ 路径上的最小值。又因为 $\min(B_{i,k},B_{k,j})\leq B_{i,k}$，所以 $B_{i,j}$ 等于 $i\rightsquigarrow j$ 路径上的最小值，满足条件。

对于 $C$ 也建出最大生成树，然后考虑将两棵树叠加起来。此时，若 $B_{i,j}+C_{i,j}<w$，则边 $(i,j)$ 不可能在最终的图出现，跑最大生成树时在 $B,C$ 的邻接矩阵中去掉。若 $B$ 或 $C$ 的图不再连通则无解。否则，直接叠加两棵树并且保留叠加后的重边，并对每条边补齐相反边。比如当 $(i,j)$ 在 $B$ 的最小生成树中出现时，会多出边 $C'_{i,j}=W-B_{i,j}$。此时因为 $B_{i,j}+C_{i,j}\geq W$，有 $C'_{i,j}\leq C_{i,j}$，因此不影响最小瓶颈路。

精细实现可以 $O(n^2)$。MST 可以 Prim，判无解可以建出最大生成树后求出两两的最小瓶颈路，根据题目要求判定。

```cpp
#include<bits/stdc++.h
using namespace std;
int n,m,x,a[505][505],b[505][505],dis[505],pre[505],cnt,f[505],u[1005],v[1005],w[1005],da[505][505],db[505][505];
bool vis[505],visa[505][505],visb[505][505];
vector<pair<int,int> >e[505],g[505];
template<int maxn>bool prim(int n,int d[maxn][maxn],bool f[maxn][maxn],vector<pair<int,int> >e[]){
  for(int i=0;i<=n;i++)dis[i]=-0x3f3f3f3f,pre[i]=vis[i]=0;
  cnt=dis[1]=0;
  while(1){
    int now=0;
    for(int i=1;i<=n;i++)if(!vis[i]&&dis[i]>dis[now])now=i;
    if(!now)break;
    cnt++,vis[now]=f[pre[now]][now]=f[now][pre[now]]=1,e[pre[now]].push_back(make_pair(now,dis[now])),e[now].push_back(make_pair(pre[now],dis[now]));
    for(int i=1;i<=n;i++)if(a[now][i]+b[now][i]>=x&&dis[i]<d[now][i])dis[i]=d[now][i],pre[i]=now;
  }
  return cnt==n;
}
void dfs1(int pos,int fa,int rt){
  for(int i=0;i<e[pos].size();i++)if(e[pos][i].first!=fa)da[rt][e[pos][i].first]=min(da[rt][pos],e[pos][i].second),dfs1(e[pos][i].first,pos,rt);
}
void dfs2(int pos,int fa,int rt){
  for(int i=0;i<g[pos].size();i++)if(g[pos][i].first!=fa)db[rt][g[pos][i].first]=min(db[rt][pos],g[pos][i].second),dfs2(g[pos][i].first,pos,rt);
}
int main(){
  memset(a,0x3f,sizeof(a)),memset(b,0x3f,sizeof(b)),cin>>n>>x;
  for(int j=2;j<=n;j++)for(int i=1;i<j;i++)cin>>a[i][j],a[j][i]=a[i][j];
  for(int j=2;j<=n;j++)for(int i=1;i<j;i++)cin>>b[i][j],b[j][i]=b[i][j];
  if(!prim(n,a,visa,e)||!prim(n,b,visb,g))return puts("NO"),0;
  for(int i=1;i<=n;i++)da[i][i]=db[i][i]=0x3f3f3f3f,dfs1(i,0,i),dfs2(i,0,i);
  for(int i=1;i<=n;i++)for(int j=i+1;j<=n;j++)if(a[i][j]<da[i][j]||b[i][j]<db[i][j])return puts("NO"),0;
  for(int i=1;i<=n;i++){
    for(int j=i+1;j<=n;j++){
      if(visa[i][j])u[++m]=i,v[m]=j,w[m]=x-a[i][j];
      if(visb[i][j])u[++m]=i,v[m]=j,w[m]=b[i][j];
    }
  }
  cout<<m<<'\n';
  for(int i=1;i<=m;i++)cout<<u[i]-1<<' '<<v[i]-1<<' '<<w[i]<<'\n';
  return 0;
}
```
