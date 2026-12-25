##### Part 0 写在题解之前

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ay3dzx2h.webp)

你很浪漫，但是我不接受这样的结局……

##### Part 1 题意分析

**注意几个重点：**

本题不保证 $nt$ 的范围，因此我们要预先离散化并剔除与终点不连通的点。

这个一次 dfs 即可。

```cpp
void init(int u) 
{         
    if(nid[u])return;
    nid[u]=++idc;
    for(int i=0;i<ra[u].size();i++)init(ra[u][i].first);
}
```

题目规定“不能反复在一条边上横跳”，因此考虑将无向边拆成两条有向边处理，搜索时禁用传递过来的一条。

因此，在新图的边上应保存它的“反向边”的编号。

```cpp
for(int i=0;i<(int)re.size();i++)
{
    int u=re[i].u,v=re[i].v,w=re[i].w;
    if(!nid[u]||!nid[v]) continue;//有不连通的点
    int nu=nid[u],nv=nid[v];
    int id1=edges.size();//正边编号
    edges.push_back({nu,nv,w,id1+1});
    adj[nu].push_back(id1);
    int id2=edges.size();//反边编号
    edges.push_back({nv,nu,w,id1});
    adj[nv].push_back(id2);
}
```

若起点至终点最短路大于 $t$，显然最短路即为最优。

```cpp
if(dt[S]>=t) 
{   
   printf("%lld\n", dt[S]-t);
   return 0;
}
```

小心处理出发第一步，不能被“不能横跳”的规则约束。这可以用一条“虚拟边”解决，它的 $rev=-1$。

```cpp
edges.push_back({0,S,0,-1});
```

##### Part 2 如何处理“差值绝对值”？

显然分层 BFS。但是直接搜复杂度会爆炸。

若考虑出题人的“分段拼接+预处理”，我们则不得不面对“当前点到起点最短路上有没有上一步走来而 ban 掉的边”这样的问题。所以我们不想那么多，直接剪枝优化朴素搜索。

既然要剪枝，那么显然要找性质：

以下定义状态 $(w,u)$ 表示一个在点 $u$ 时走来的总边权为 $w$ 的状态，$T$ 为初始化后终点编号。

**性质 1：下界剪枝**

忽略折返约束，$dist[u]$ 是 $u$ 到 $T$ 的最短路。

所以从状态 $(w,u)$ 出发，最终总权至少 $w + dist[u]$。

若 $w + dist[u] - t >= ans$，即使走最短路也无法改进答案，剪掉。

**性质 2：上界剪枝**

若当前 $w > t + ans$，任何后续路径的 $|w-t|$ 都 $> ans$，不可能更优。

由于 $w$ 递增，这个剪枝一旦触发就是永久的，直接砍掉。

**性质 3：答案 0 立即退出**

显而易见。

**剪枝 4：每层每节点最多两条入边**

对于固定 $(w,u)$，任意出边 $e\_out$ 是否可走，

只取决于 $e\_out$ 是否等于某条入边的反向边。

两条不同入边的反向边不同，所以两条入边足以覆盖所有情况。

第三条入边必然重复其中一种，不会产生新状态。

**四重剪枝后，朴素的 BFS 算法就可以通过本题了。**

代码示例：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=200005;
const long long INF=1e18;
int n0,m0,t;
struct RawEdge{int u,v,w;};
vector<RawEdge> re;
vector<pair<int,int>> ra[N];
int nid[N],idc=0;
int rd()
{
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9')
    {
        if(c=='-') f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9')
    {
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}
void init(int u)
{
    if(nid[u]) return;
    nid[u]=++idc;
    for(int i=0;i<(int)ra[u].size();i++) init(ra[u][i].first);
}
struct DirEdge{int v,w,rev;};
vector<DirEdge> edges;
vector<int> adj[N];
long long dt[N];
bool vis_dij[N];
void dijkstra(int s,int n)
{
    for(int i=1;i<=n;i++) dt[i]=INF,vis_dij[i]=false;
    priority_queue<pair<long long,int>,vector<pair<long long,int>>,greater<>> pq;
    dt[s]=0;
    pq.push({0,s});
    while(!pq.empty())
    {
        auto [d,u]=pq.top();
        pq.pop();
        if(vis_dij[u]) continue;
        vis_dij[u]=true;
        for(int i=0;i<(int)adj[u].size();i++)
        {
            int id=adj[u][i];
            int v=edges[id].v,w=edges[id].w;
            if(dt[v]>dt[u]+w)
            {
                dt[v]=dt[u]+w;
                pq.push({dt[v],v});
            }
        }
    }
}
int main()
{
    n0=rd();
    m0=rd();
    t=rd();
    if(n0==1)
    {
        printf("%d\n",t);
        return 0;
    }
    re.resize(m0);
    for(int i=0;i<m0;i++)
    {
        int u=rd(),v=rd(),w=rd();
        re[i]={u,v,w};
        ra[u].push_back({v,w});
        ra[v].push_back({u,w});
    }
    init(1);
    int n=idc;
    for(int i=0;i<(int)re.size();i++)
    {
        int u=re[i].u,v=re[i].v,w=re[i].w;
        if(!nid[u]||!nid[v]) continue;
        int nu=nid[u],nv=nid[v];
        int id1=edges.size();
        edges.push_back({nv,w,id1+1});
        adj[nu].push_back(id1);
        int id2=edges.size();
        edges.push_back({nu,w,id1});
        adj[nv].push_back(id2);
    }
    int m=edges.size();
    int S=nid[n0];
    int T=nid[1];
    dijkstra(T,n);
    if(dt[S]>=t)
    {
        printf("%lld\n",dt[S]-t);
        return 0;
    }
    int max_w=2*t;
    long long ans=t-dt[S];
    int virt_id=edges.size();
    edges.push_back({S,0,-1});
    int total_e=m+1;
    vector<char> vis((size_t)(max_w+1)*total_e,0);
    int tot[N]={0};
    vector<int> used;
    vector<int> q;
    q.reserve(total_e+5);
    vis[virt_id]=1;
    for(int w=0;w<=max_w;w++)
    {
        // 剪枝2：上界剪枝
        if(w>t+ans) break;
        for(int i=0;i<(int)used.size();i++) tot[used[i]]=0;
        used.clear();
        int base=w*total_e;
        q.clear();
        for(int e=0;e<total_e;e++)
        {
            if(vis[base+e]) q.push_back(e);
        }
        int l=0;
        while(l<(int)q.size())
        {
            int e=q[l++];
            int u=edges[e].v;
            if(u==T)
            {
                long long cand=abs((long long)w-t);
                if(cand<ans)
                {
                    ans=cand;
                    // 剪枝3：答案 0 立即退出
                    if(ans==0)
                    {
                        printf("0\n");
                        return 0;
                    }
                }
                continue;
            }
            // 剪枝1：下界剪枝
            if(w+dt[u]-t>=ans) continue;
            // 剪枝4：每层每节点最多两条入边
            if(++tot[u]>2) continue;
            if(tot[u]==1) used.push_back(u);
            for(int i=0;i<(int)adj[u].size();i++)
            {
                int e_out=adj[u][i];
                if(e_out==edges[e].rev) continue;
                int nw=w+edges[e_out].w;
                if(nw>t+ans) continue;
                int nbase=nw*total_e;
                if(vis[nbase+e_out]) continue;
                vis[nbase+e_out]=1;
                if(nw==w) q.push_back(e_out);
            }
        }
    }
    printf("%lld\n",ans);
    return 0;
}
```

最后附上一组数据：

```cpp
input:
10 12 1000
10 1 1000
10 2 200
2 3 200
3 1 400
10 4 0
4 5 500
5 1 500
2 8 100
8 10 100
2 6 100
6 7 100
7 1 100
output:
0
```

跨越 1000 光年，回溯 1000 载时间，只想在这一瞬间，与你相见……
