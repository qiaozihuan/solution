首先可以 $O(n^4)$：枚举两个点集的权值，限制是一些边的两端不能同时出现在某个点集中，可以 2-SAT。

观察性质。枚举较大的一个权值，则边权大于这个权值的边的两端不能出现在同一个集合中。注意到若加入这条边后成环，则可以确定边的状态。若形成奇环，则之后的都不合法，可以退出；若形成偶环，这条边两端不在同一集合，可以跳过。拿个带权并查集维护，此时最多只用枚举最大生成树上的边，然后二分另一个点集的权值，$O(n^3\log n)$。

注意到如果只维护图上的边，可以维护两个指针暴力移动加边删边，每次二分的移动量是 $O(n^2)$ 的。考虑优化 2-SAT，使用比 Tarjan 结构更简单的 Kosaraju，只需要支持快速找下一个未访问的点。用 `bitset` 存邻接矩阵，每次 `i=(g[pos]&~vis)._Find_next(i)`。这样只会遍历 $O(n)$ 个点和边，每次找后继是 $O(\frac nw)$ 的。这样除了一个 $w$，复杂度 $O(n^3+\frac{n^3\log n}w)$，可以视为 $O(n^3)$。

进一步地，我们还可以发现一个剪枝，先求出需要二分的权值后从小往大枚举，二分上界改成 $\min(w,ans-w)$，如果取到上界不合法就不二分。考虑这样为什么快，在不刻意卡的情况下，每个点对应的答案可以视为随机序列，而我们知道前缀最大值的期望个数是 $O(\sum_{i=1}^n \frac 1{n-i+1})=O(\log n)$ 的。此时 2-SAT 的次数来到了 $O(n+\log^2 n)$ 次，$O(n^3+\frac{n^2\log^2n}w)$。如果要保证任意数据都是这个复杂度，将这 $n$ 个点 shuffle 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,f[205],num[405],l,r,st[405],top,cc,ans=0x3f3f3f3f;
bool w[205];
bitset<405>g[405],h[405],vis;
vector<int>q;
struct edge{
  int u,v,w;
  bool operator<(edge a)const{
    return w<a.w;
  }
}e[19905];
int find(int x){
  if(!f[x])return x;
  int y=find(f[x]);
  return w[x]^=w[f[x]],f[x]=y;
}
void dfs1(int pos){
  vis[pos]=1;
  for(int i=(g[pos]&~vis)._Find_first();i<g[pos].size();i=(g[pos]&~vis)._Find_next(i))dfs1(i);
  st[++top]=pos;
}
void dfs2(int pos){
  vis[pos]=1,num[pos]=cc;
  for(int i=(h[pos]&~vis)._Find_first();i<g[pos].size();i=(h[pos]&~vis)._Find_next(i))dfs2(i);
}
bool check(int llim,int rlim){
  vis=top=cc=0;
  while(l<llim)l++,g[e[l].u][n+e[l].v]=g[e[l].v][n+e[l].u]=h[n+e[l].v][e[l].u]=h[n+e[l].u][e[l].v]=0;
  while(l>llim)g[e[l].u][n+e[l].v]=g[e[l].v][n+e[l].u]=h[n+e[l].v][e[l].u]=h[n+e[l].u][e[l].v]=1,l--;
  while(r<rlim)r++,g[n+e[r].u][e[r].v]=g[n+e[r].v][e[r].u]=h[e[r].v][n+e[r].u]=h[e[r].u][n+e[r].v]=0;
  while(r>rlim)g[n+e[r].u][e[r].v]=g[n+e[r].v][e[r].u]=h[e[r].v][n+e[r].u]=h[e[r].u][n+e[r].v]=1,r--;
  for(int i=1;i<=2*n;i++)if(!vis[i])dfs1(i);
  vis=0;
  for(int i=top;i>=1;i--)if(!vis[st[i]])cc++,dfs2(st[i]);
  for(int i=1;i<=n;i++)if(num[i]==num[n+i])return 0;
  return 1;
}
int solve(int x){
  int l=0,r=min(x,(int)(upper_bound(e+1,e+m+1,(edge){0,0,ans-e[x].w})-e-1));
  if(!check(x,r))return 0x3f3f3f3f;
  while(l<r){
    int mid=(l+r)>>1;
    if(check(x,mid))r=mid;
    else l=mid+1;
  }
  return e[x].w+e[l].w;
}
int main(){
  ios::sync_with_stdio(0),cin.tie(0),cin>>n;
  for(int i=1;i<=n;i++)for(int j=i+1;j<=n;j++)m++,e[m].u=i,e[m].v=j,cin>>e[m].w;
  sort(e+1,e+m+1),l=r=m;
  for(int i=m;i>=0;i--){
    int u=find(e[i].u),v=find(e[i].v);
    if(u==v){
      if(w[e[i].u]^w[e[i].v])continue;
      else{
        q.push_back(i);
        break;
      }
    }
    q.push_back(i),f[v]=u,w[v]=w[e[i].u]^w[e[i].v]^1;
  }
  for(int i=q.size()-1;i>=0&&e[q[i]].w<ans;i--)ans=min(ans,solve(q[i]));
  return cout<<ans<<'\n',0;
}
```
