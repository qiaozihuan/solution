谁家好人上来第二题开流啊（

给定一张有向无环图，入度为 $0$ 的点初始时可能属于类别 A 或类别 B。将入度为 $0$ 的点 $u$ 的类别切换的代价为 $a_u$，每个同时可以被至少一个类别 A 的点和至少一个类别 B 的点到达的点 $x$ 会产生 $a_x$ 的代价。最小化代价和。

两个类别选一个，加上如此复杂的决策，基本上第一反应就是最小割。

由于要让一个发电站不能同时属于两类，所以考虑让所有类别源点连向它表示类别 A，它连向汇点表示类别 B。为了表示一个同时被 A 和 B 到达的点，我们将图分为两层：上层为原图，表示源点经过 A 类点抵达目标节点，而下层为反向图，表示目标节点经过 B 类点抵达汇点。中间用隔断代价等于其点权的有向边连接。

考虑发电站本身的连接。首先，为防止其同时属于两种类型，我们需要给它上层与下层对应的点之间连一条边权为无穷的边。接着，一种朴素的想法是让其原先类型对应的那条边权值为 $a_i$，另一条为 $0$。但这样其实是不正确的，因为它可以选择两条边都割。所以我们需要将两条边同时加上一个数 $V$ 避免这种情况，结算答案时再减回来。

注意到在每个发电站都类型选择完毕后，将剩余所有点都中间割断是一个可行的割，因此，我们只需要让发电站的剩余一条边的边权不小于这个方案的总代价，即 $\sum a$ 即可。

众所周知，网络流题的复杂度只要点数和边数的复杂度都是对的就行。这题点数边数都可以接受，而且有效边权其实并不大，粗略估计下应该是可以接受的。实际上确实如此。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MaxN=5000*2,MaxM=50000*2+5000+2*5000;
const int INF=0x3f3f3f3f;
int N;
int tot=-1,fir[MaxN+10],cur[MaxN+10],dis[MaxN+10];
struct edge{int v,nxt,cap;}e[(MaxM<<1)+10];
void init(){for(int i=0;i<=N;i++) fir[i]=-1; return;}
void add(int u,int v,int w){tot++,e[tot]={v,fir[u],w},fir[u]=tot; return;}
void addedge(int u,int v,int w){add(u,v,w),add(v,u,0); return;}
bool bfs(int s,int t)
{
    for(int i=0;i<=N;i++)
        dis[i]=INF,cur[i]=fir[i];
    queue<int> q({s});
    dis[s]=0;
    while(!q.empty())
    {
        int u=q.front();
        q.pop();
        for(int i=fir[u];i!=-1;i=e[i].nxt)
        {
            int v=e[i].v;
            if(e[i].cap>0&&dis[v]>dis[u]+1) dis[v]=dis[u]+1,q.push(v);
        }
    }
    return dis[t]!=INF;
}
int dfs(int u,int t,int flow)
{
    if(u==t) return flow;
    int ans=0;
    for(int i=cur[u];i!=-1&&ans<flow;i=e[i].nxt)
    {
        cur[u]=i;
        int v=e[i].v;
        if(e[i].cap>0&&dis[v]==dis[u]+1)
        {
            int res=dfs(v,t,min(flow-ans,e[i].cap));
            if(res>0) ans+=res,e[i].cap-=res,e[i^1].cap+=res;
        }
    }
    return ans;
}
int mf(int s,int t)
{
    int ans=0;
    while(bfs(s,t))
    {
        int res=0;
        while((res=dfs(s,t,INF))) ans+=res;
    }
    return ans;
}
const int Maxn=5000,Maxm=50000,B=5000*40;
int s,t;
int n,m,res;
int d[Maxn+10],a[Maxn+10];
pair<int,int> ed[Maxm+10];
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>d[i];
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=m;i++)
        cin>>ed[i].first>>ed[i].second;
    N=2*n+2;
    s=2*n+1,t=2*n+2;
    res=0;
    init();
    for(int i=1;i<=n;i++)
    {
        if(d[i]==-1) addedge(i,n+i,a[i]);
        else if(d[i]==0) addedge(s,i,a[i]+B),addedge(i,n+i,INF),addedge(n+i,t,B),res+=B;
        else if(d[i]==1) addedge(s,i,B),addedge(i,n+i,INF),addedge(n+i,t,B+a[i]),res+=B;
    }
    for(int i=1;i<=m;i++)
    {
        addedge(ed[i].first,ed[i].second,INF);
        addedge(ed[i].second+n,ed[i].first+n,INF);
    }
    cout<<mf(s,t)-res<<"\n";
    return 0;
}
```
