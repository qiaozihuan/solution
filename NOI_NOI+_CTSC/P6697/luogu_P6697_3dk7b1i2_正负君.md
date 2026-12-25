贪心、构造、树的重心、树形 DP。

## 题意

一棵 $n$ 个点的树，每个点初始有一个元素。所有元素必须移动到其他点，且最终每个点恰好一个元素。求最大和最小的移动总距离以及方案。

## 思路

### $\min$

优先对邻居交换，也就是求树上的最大匹配。假设找出 $v$ 对点对，此时会剩出来 $n-2v$ 个单点，这些单点和最近的点对进行轮换，形成一个环状物，也只需要 $2$ 的代价，而且这个环只有 $3$ 个点。总代价为 $2(n-2v)+2v=2(n-v)$。

::::info[证明]

设 $v$ 为匹配数，则总代价为 $2(n-v)$，这是单调递减的函数，所以 $v$ 取 $\max$ 可得最小总代价。

::::

找最大匹配有树形 DP 和贪心两种方法，下面是贪心的证明与实现。

::::info[贪心证明]

设 $u$ 为叶子节点，则一定存在一个最大匹配 $M$，其中 $(u,v)\in M$。 

1. 若本来就 $(u,v)\in M$，必然满足；
2. 若 $(v,w)\in M$，则把 $(v,w)$ 替换成 $(u,v)$ 数量不变；
3. 若 $u,v$ 都未匹配，则添加 $(u,v)$ 进去会加 $1$，但是与最大匹配相矛盾。

故引理成立。

接下来就先找到一条边 $(u,v)$，然后直接匹配，删掉它后的树可以看成子问题，继续匹配，一定可以找到最大匹配。

::::

### $\max$

代价的上界是 $2\sum_{(u,v)\in e}\max(size_i,n-size_i)$，也就是所有的边，两头中较小的子树全部挪到较大的子树，实际上这个上界是可以达到的。

我们先处理出树的重心 $root$，然后将 $(i,i+\lfloor\frac n 2\rfloor)$ 配对，由于重心的子树的最大值不超过 $\frac n 2$，所以一定会挪到另一棵子树，所有边的代价达到极值。如果 $n$ 是奇数需要剩出来 $1,\lfloor\frac n 2\rfloor+1,n$，然后让它们形成环，不然会有单个点剩出来。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<cstring>
#include<vector>
#define int long long
using namespace std;
const int N=1e5+10,INF=1e18;
int n,edgecnt,dfncnt,root,minn,maxx,r,head[N],match[N],f[N],siz[N],dfn[N],rnk[N];
vector<int>ans1,ans2;
struct edge
{
  int from,to,nxt;
} e[N*2];
void add(int u,int v)
{
  e[++edgecnt]= {u,v,head[u]};
  head[u]=edgecnt;
  return;
}
void dfsmin1(int u,int fa)
{
  for(int i=head[u],v; i; i=e[i].nxt)
  {
    v=e[i].to;
    if(v==fa)continue;
    dfsmin1(v,u);
    if(match[v]==-1&&match[u]==-1)
    {
      match[v]=u;
      match[u]=v;
      ++r;
    }
  }
  return;
}
void dfsmin2(int u,int fa)
{
  if(match[u]==-1)
  {
    int p=fa;
    if(!p)p=e[head[u]].to;
    match[u]=match[p];
    match[p]=u;
  }
  for(int i=head[u],v; i; i=e[i].nxt)
  {
    v=e[i].to;
    if(v==fa)continue;
    dfsmin2(v,u);
  }
  return;
}
void dfsmax1(int u,int fa)
{
  siz[u]=1;
  for(int i=head[u],v; i; i=e[i].nxt)
  {
    v=e[i].to;
    if(v==fa)continue;
    dfsmax1(v,u);
    siz[u]+=siz[v];
  }
  f[u]=n-siz[u];
  for(int i=head[u],v; i; i=e[i].nxt)
  {
    v=e[i].to;
    if(v==fa)continue;
    f[u]=max(f[u],siz[v]);
  }
  return;
}
void dfsmax2(int u,int fa)
{
  dfn[u]=++dfncnt;
  rnk[dfncnt]=u;
  for(int i=head[u],v; i; i=e[i].nxt)
  {
    v=e[i].to;
    if(v==fa)continue;
    dfsmax2(v,u);
  }
  return;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>n;
  memset(match,-1,sizeof match);
  for(int i=1,u,v; i<n; ++i)
  {
    cin>>u>>v;
    add(u,v);
    add(v,u);
  }
  dfsmin1(1,0);
  dfsmin2(1,0);
  minn=2*(n-r);
  for(int i=1; i<=n; ++i)ans1.push_back(match[i]);
  dfsmax1(1,0);
  f[0]=INF;
  for(int i=1; i<=n; ++i)
  {
    if(f[root]>f[i])root=i;
    match[i]=i;
  }
  dfsmax2(root,0);
  for(int i=2; i<=n; ++i)maxx+=2*min(siz[i],n-siz[i]);
  if(!(n%2))for(int i=1; i<=n/2; ++i)swap(match[rnk[i]],match[rnk[i+n/2]]);
  else
  {
    for(int i=2; i<n/2+1; ++i)swap(match[rnk[i]],match[rnk[i+n/2]]);
    match[rnk[n]]=rnk[1];
    match[rnk[1]]=rnk[n/2+1];
    match[rnk[n/2+1]]=rnk[n];
  }
  for(int i=1; i<=n; ++i)ans2.push_back(match[i]);
  cout<<minn<<' '<<maxx<<'\n';
  for(int i=0; i<n; ++i)cout<<ans1[i]<<" \n"[i==n-1];
  for(int i=0; i<n; ++i)cout<<ans2[i]<<" \n"[i==n-1];
  return 0;
}
```

::::
