## 题意简述

有 $n$ 个机场，从 $i$ 机场直飞 $j$ 机场耗时 $T_{i,j}$，一架飞机若降落在机场 $i$，需要经过 $P_i$ 的维护时间才能再次起飞。

给定 $m$ 个航班，第 $i$ 个航班在 $d_i$ 时刻从机场 $x_i$ 直飞机场 $y_i$。

问：如果可以在 $0$ 时刻在任意机场布置任意多架维护完毕的飞机，最少需要布置多少架飞机才能飞完这些航班。

$1 \le n,m \le 500,\color{red}{0 \le P_i,T_{i,j} \le 10^6}\color{black},1 \le d_i \le 10^6$

## 前置知识

[DAG 最小链覆盖](https://www.luogu.com.cn/problem/P2764)

## 思路

首先看到 $n \le 500$，容易想到用 floyd 处理出飞机调度所需时间（指飞机在一个机场还未维护完毕，到抵达另一个机场维护完毕所需的最少时间）。

具体地，对 $\forall i \neq j$，令 $W_{i,j}=T_{i,j}+P_i$，并令 $W_{i,i}=0$。对 $W$ 跑一遍 floyd，并将**所有** $W_{i,j}$ 加上 $P_j$，就得出了飞机从 $i$ 机场调度至 $j$ 机场所用时间。

那什么时候一架飞机飞完航班 $i$ 还能飞航班 $j$ 呢？这需要航班 $i$ 的结束时间与航班 $j$ 的开始时间只差，大于等于从航班 $i$ 的终点机场到航班 $j$ 的起点机场的调度时间，即 $d_j-(d_i+T_{x_i,y_i}) \ge W_{y_i,x_j}$。

于是考虑建模，将航班看作节点，对满足上述条件的两个航班连边，显然我们建出的图是一个 DAG。则问题转化为对建好的 DAG 求最小链覆盖。将 $m$ 个航班拆点建二分图，跑 dinic 即可……吗？

你写完交上一发发现过不了 hack（[提交记录](https://www.luogu.com.cn/record/312351163)）。

为什么呢？正如题意简述中标红的数据范围，$P_i$ 和 $T_{i,j}$ 是可以为零的（就算 $i \neq j$），所以可能会出现一架飞机可以在若干机场间瞬移，也就是说你建出来的图可能有环！具体叙述可见 [这个工单](https://www.luogu.com.cn/ticket/VXWT345408)。

于是我们还需要先对原图 tarjan 缩点，而一个 SCC 内部一定可以用一条链覆盖，所以对缩完点的图跑原算法即可。

::::success[Code]
``` cpp
#include <iostream>
#include <cstring>
#include <vector>
#include <queue>
using namespace std;
const int N=507, eN=1007, eM=502007;
const int inf=0x3f3f3f3f;
int n, m;
int p[N];
int t[N][N], lj[N][N];
struct airline{
    int s, t, d;
}b[N];
/*  --- tarjan ---  */
vector<int> e[N];
pair<int, int> eee[N*N];int tote=0;
int dfn[N], low[N], totd=0;
int stk[N], top=0;
bool vis[N];
int scc[N], totscc=0;
bool flag[N][N];
void tarjan(int x){
    dfn[x]=low[x]=++totd;
    stk[++top]=x;vis[x]=1;
    for(int v:e[x]){
        if(!dfn[v]){
            tarjan(v);
            low[x]=min(low[x], low[v]);
        }else if(vis[v])
            low[x]=min(low[x], dfn[v]);
    }
    if(dfn[x]==low[x]){
        ++totscc;
        while(stk[top]!=x){
            int now=stk[top--];
            vis[now]=0;
            scc[now]=totscc;
        }
        --top;
        vis[x]=0;
        scc[x]=totscc;
    }
}
/*  --- dinic ---  */
int head[eN], nxt[eM], to[eM], c[eM], tot=1;
int dis[eN], cur[eN];
int S, T;
void add(int u, int v, int w){
    tot++;
    nxt[tot]=head[u];
    head[u]=tot;
    to[tot]=v;
    c[tot]=w;
    tot++;
    nxt[tot]=head[v];
    head[v]=tot;
    to[tot]=u;
    c[tot]=0;
}
bool bfs(){
    memset(dis, 0x3f, sizeof(dis));
    dis[S]=0;cur[S]=head[S];
    queue<int> q;
    q.push(S);
    while(q.size()){
        int x=q.front();q.pop();
        for(int i=head[x];i;i=nxt[i]){
            int v=to[i], w=c[i];
            if(w && dis[v]==inf){
                dis[v]=dis[x]+1;
                cur[v]=head[v];
                if(v==T) return 1;
                q.push(v);
            }
        }
    }
    return 0;
}
int dfs(int x, int flow){
    if(x==T || !flow) return flow;
    int res=0;
    for(int i=cur[x];i;i=nxt[i]){
        cur[x]=i;
        int v=to[i], w=c[i];
        if(w && dis[v]==dis[x]+1){
            int f=dfs(v, min(flow, w));
            if(!f) dis[v]=inf;
            c[i]-=f;c[i^1]+=f;
            res+=f;flow-=f;
        }
    }
    return res;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    /*  input  */
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>p[i];
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            cin>>t[i][j];
    for(int i=1;i<=m;i++)
        cin>>b[i].s>>b[i].t>>b[i].d;
    /*  floyd  */
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            lj[i][j]=(i==j?0:t[i][j]+p[i]);
    for(int k=1;k<=n;k++)
        for(int i=1;i<=n;i++)
            for(int j=1;j<=n;j++)
                lj[i][j]=min(lj[i][j], lj[i][k]+lj[k][j]);
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            lj[i][j]+=p[j];
    /*  build graph  */
    for(int i=1;i<=m;i++){
        for(int j=1;j<=m;j++){
            if(i==j) continue;
            int end_i=b[i].d+t[b[i].s][b[i].t], begin_j=b[j].d;
            if(begin_j-end_i>=lj[b[i].t][b[j].s])
                e[i].emplace_back(j), eee[++tote]=make_pair(i, j);
        }
    }
    /*  tarjan  */
    for(int i=1;i<=m;i++)
        if(!dfn[i])
            tarjan(i);
    for(int i=1;i<=tote;i++){
        int u=scc[eee[i].first], v=scc[eee[i].second];
        if(u!=v && !flag[u][v])
            flag[u][v]=1, add(u, v+totscc, 1);
    }
    /*  dinic  */
    S=totscc*2+1, T=S+1;
    for(int i=1;i<=totscc;i++)
        add(S, i, 1), add(i+totscc, T, 1);
    int ans=totscc;
    while(bfs())
        ans-=dfs(S, inf);
    /*  output  */
    cout<<ans<<endl;
    return 0;
}
```
::::
