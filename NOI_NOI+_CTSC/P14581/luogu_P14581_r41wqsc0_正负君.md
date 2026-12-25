二分图完美匹配、势能分析、图论建模。

## 题意

给定一个大小为 $n\times m$ 的网格，已知有 $n$ 只海鸥和 $n$ 份食物各自位于互不相同的一个格子。

您可以指挥海鸥觅食。在一步指挥中，您可以在网格中选择任意一只海鸥并且在上、下、左、右中选择任意一个方向，然后这只海鸥会往这个方向飞到最近的没有海鸥的格子。当海鸥飞到了有食物的格子时，这只海鸥会吃掉这份食物并且飞离这张网格，也即这只海鸥和这份食物会立即从这张网格中消失。

请您执行恰好 $n$ 步指挥，使得所有海鸥吃掉食物飞离网格，或者报告无解。

## 思路

考虑我们同时指挥海鸥，同时删除该怎么做。每个海鸥可以处理出上四个方向可以吃的食物，然后连边，我们要求找 $n$ 对，这就是二分图完美匹配问题。

接下来考虑时间。这很像鲁班锁。只有一个海鸥得吃之后才能下一个海鸥得吃，如果后面先吃，则前者不能再经过这个“桥”。所以海鸥之间形成压制关系。如果最终连的图没有环，则可以直接拓扑排序找到答案。

考虑如果存在长为 $len$ 的环也就是说 $a_i$ 吃 $b_i$，$a_{i+1}$ 在 $a_i,b_i$ 的中间，可以让 $a_{i+1}$ 改吃 $b_i$，$a_i$ 去吃 $b_{i-1}$，那么距离一定会减少 $\sum dis(a_i,a_{i\bmod len+1})$，而这个距离不能一直减少，总距离一定是非负数，所以总会到最后不存在环。

严谨证明一下。设势能函数 $\phi=\sum dis(a_i,b_i)$，来计算一下初始的 $\phi$，每个海鸥最多只被跨越 $4$ 次，一个方向最多一次，因为如果一个方向是两次的话，两只海鸥都会找最近的那个食物，所以矛盾，然后还有本来就有的 $n$ 只，所以初始 $\phi\le n+4n=5n$，是 $O(n)$ 级别的。然而每次调整时必然有 $\phi'=\phi-\sum dis(a_i,a_{i\bmod len+1})$，然而 $\phi$ 始终非负，所以最多调整 $O(n)$ 次。每次调整都要 $O(n)$ 重新建图，所以总时间复杂度为 $O(n^2)$。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<cstring>
#include<queue>
#include<vector>
#include<algorithm>
#include<functional>
using namespace std;
const int N=5e3+10;
const int C=5002;
int T,n,edgecnt,head[N],r1[N],c1[N],r2[N],c2[N],match[N],matchbird[N];
bool vis[N];
short g[C][C];   // 0 空, -1 海鸥, >0 食物编号

struct edge
{
  int from,to,nxt;
} e[N*4];
void add(int u,int v)
{
  e[++edgecnt]= {u,v,head[u]};
  head[u]=edgecnt;
  return;
}

vector<pair<int,int>> used;

void buildEdges()
{
  edgecnt=0;
  for(int i=1; i<=n; ++i)head[i]=0;
  used.clear();
  for(int i=1; i<=n; ++i)
  {
    g[r1[i]][c1[i]]=-1;
    used.push_back({r1[i],c1[i]});
  }
  for(int i=1; i<=n; ++i)
  {
    g[r2[i]][c2[i]]=(short)i;
    used.push_back({r2[i],c2[i]});
  }
  for(int u=1; u<=n; ++u)
  {
    int r=r1[u],c=c1[u];
    for(int cc=c+1; cc<C; ++cc)
    {
      short v=g[r][cc];
      if(v==0)break;
      if(v>0){add(u,(int)v);break;}
    }
    for(int cc=c-1; cc>=1; --cc)
    {
      short v=g[r][cc];
      if(v==0)break;
      if(v>0){add(u,(int)v);break;}
    }
    for(int rr=r+1; rr<C; ++rr)
    {
      short v=g[rr][c];
      if(v==0)break;
      if(v>0){add(u,(int)v);break;}
    }
    for(int rr=r-1; rr>=1; --rr)
    {
      short v=g[rr][c];
      if(v==0)break;
      if(v>0){add(u,(int)v);break;}
    }
  }
  for(auto &p:used)g[p.first][p.second]=0;
  return;
}

bool Hungarian(int u)
{
  for(int i=head[u],v; i; i=e[i].nxt)
  {
    v=e[i].to;
    if(vis[v])continue;
    vis[v]=true;
    if(!match[v]||Hungarian(match[v]))
    {
      match[v]=u;
      matchbird[u]=v;
      return true;
    }
  }
  return false;
}
bool perfectMatching()
{
  for(int i=1; i<=n; ++i)match[i]=0;
  for(int i=1; i<=n; ++i)matchbird[i]=0;
  for(int i=1; i<=n; ++i)
  {
    for(int j=1; j<=n; ++j)vis[j]=false;
    if(!Hungarian(i))return false;
  }
  return true;
}

vector<int> dep[N];
int indeg[N];
void addDepEdge(int u,int v)
{
  dep[u].push_back(v);
  ++indeg[v];
  return;
}
void clearDepEdge(int u)
{
  for(int v:dep[u])--indeg[v];
  dep[u].clear();
  return;
}
void rebuildOne(int u)
{
  clearDepEdge(u);
  int f=matchbird[u];
  int ur=r1[u],uc=c1[u];
  int fr=r2[f],fc=c2[f];
  if(ur==fr)
  {
    int l=min(uc,fc),r=max(uc,fc);
    for(int v=1; v<=n; ++v)
    {
      if(v==u)continue;
      if(r1[v]==ur&&c1[v]>l&&c1[v]<r)addDepEdge(u,v);
    }
  }
  else
  {
    int l=min(ur,fr),r=max(ur,fr);
    for(int v=1; v<=n; ++v)
    {
      if(v==u)continue;
      if(c1[v]==uc&&r1[v]>l&&r1[v]<r)addDepEdge(u,v);
    }
  }
  return;
}
void buildDep()
{
  for(int i=1; i<=n; ++i)dep[i].clear();
  for(int i=1; i<=n; ++i)indeg[i]=0;
  for(int u=1; u<=n; ++u)rebuildOne(u);
  return;
}

bool topoSort(vector<int>&order)
{
  order.clear();
  queue<int>q;
  static int deg[N];
  for(int i=1; i<=n; ++i)deg[i]=indeg[i];
  for(int i=1; i<=n; ++i)
    if(deg[i]==0)q.push(i);
  while(!q.empty())
  {
    int u=q.front();
    q.pop();
    order.push_back(u);
    for(int v:dep[u])
    {
      --deg[v];
      if(deg[v]==0)q.push(v);
    }
  }
  return (int)order.size()==n;
}

vector<int> findCycle()
{
  vector<int> state(n+1,0),parent(n+1,-1),cycle;
  function<bool(int)> dfs=[&](int u)->bool
  {
    state[u]=1;
    for(int v:dep[u])
    {
      if(state[v]==1)
      {
        cycle.clear();
        cycle.push_back(v);
        int cur=u;
        while(cur!=v)
        {
          cycle.push_back(cur);
          cur=parent[cur];
        }
        cycle.push_back(v);
        reverse(cycle.begin(),cycle.end());
        return true;
      }
      if(state[v]==0)
      {
        parent[v]=u;
        if(dfs(v))return true;
      }
    }
    state[u]=2;
    return false;
  };
  for(int i=1; i<=n; ++i)
    if(state[i]==0&&dfs(i))return cycle;
  return {};
}

void adjustCycle(const vector<int>&cyc)
{
  int t=(int)cyc.size()-1;
  vector<int> oldFood(t);
  for(int i=0; i<t; ++i)oldFood[i]=matchbird[cyc[i]];
  for(int i=0; i<t; ++i)
  {
    int u=cyc[(i+1)%t];
    int f=oldFood[i];
    matchbird[u]=f;
    match[f]=u;
  }
  for(int i=0; i<t; ++i)rebuildOne(cyc[i]);
  return;
}

char getDir(int u,int f)
{
  if(r1[u]==r2[f])return c1[u]<c2[f]?'R':'L';
  return r1[u]<r2[f]?'D':'U';
}

signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>T;
  while(T--)
  {
    cin>>n;
    for(int i=1; i<=n; ++i)cin>>r1[i]>>c1[i];
    for(int i=1; i<=n; ++i)cin>>r2[i]>>c2[i];
    buildEdges();
    if(!perfectMatching())
    {
      cout<<"No\n";
      continue;
    }
    buildDep();
    while(true)
    {
      vector<int> order;
      if(topoSort(order))
      {
        cout<<"Yes\n";
        for(int u:order)
        {
          int f=matchbird[u];
          cout<<u<<' '<<getDir(u,f)<<'\n';
        }
        break;
      }
      vector<int> cyc=findCycle();
      if(cyc.empty())
      {
        cout<<"No\n";
        break;
      }
      adjustCycle(cyc);
    }
  }
  return 0;
}
```

::::
