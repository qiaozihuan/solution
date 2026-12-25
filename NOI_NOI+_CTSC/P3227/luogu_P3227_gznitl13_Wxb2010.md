# 前言

重新写了一下这个题，感觉题解里面用不和谐值把点串起来的思路很神秘，正确性不太显然。（需要证明每条链上只割一条边）

提供一种从二元关系出发的建图方式。不过跑起来好像要慢一点？反正能轻松通过。

性质或许是本质相同的，但是这种建图方式可能每条边、每个点的含义更清晰。

# 分析

记 $pos_{i,j,k}$ 为第 $i$ 行第 $j$ 列高度为 $k$ 的点。规定：如果它在最小割中和源点 $S$ 分到一起，那么 $f(i,j)\ge k$。下文的与 $S$ **相连**代表 $f(i,j)\ge k$，与 $T$ 相连代表 $f(i,j)<k$。

首先研究没有光滑限制的情况，如何根据二元关系建图。

对于位置 $(i,j)$，$pos_{i,j,1}$ 是必选的，连边 $(S,pos_{i,j,1},+\infty)$ 保证其和 $S$ 相连。于此同时，还会产生代价 $v_{i,j,1}$，相当于将其与 $T$ 分开需要 $v_{i,j,1}$，连边 $(pos_{i,j,1},T,v_{i,j,1})$。

对于 $k\ge 2$，研究 $pos_{i,j,k-1}$ 和 $pos_{i,j,k}$：

- 如果选取状态为 $00$（即都未选），代价为 $0$，无需额外连边。

- 如果选取状态为 $10$（只选了前者），代价也为 $0$，无需额外连边。

- 如果选取状态为 $01$，则不合法，即 $pos_{i,j,k}$ 与 $S$ 相连时 $pos_{i,j,k-1}$ 不能与 $T$ 相连，于是连边 $(pos_{i,j,k},pos_{i,j,k-1},+\infty)$。

- 如果选取状态为 $11$，则相比于 $10$，新增代价为 $t=v_{i,j,k}-v_{i,j,k-1}$，如果 $t>0$，则相当于将 $pos_{i,j,k}$ 与 $T$ 分开要 $t$ 的代价，连边 $(pos_{i,j,k},T,t)$；如果 $t<0$，说明选择它有利可图，那么加入变量 $ans$ 表示**收益**，此时将 $pos_{i,j,k}$ 与 $S$ 分开就要舍弃此收益，即产生代价，连边 $(S,pos_{i,j,k},|t|)$。

再考虑光滑度，以 $(i,j)$ 和 $(i-1,j)$ 之间的为例。这个绝对值形式其实是假的，因为反过来也有一样的限制，于是认为限制是 $f(i,j)-f(i-1,j)\le D$。

对于高度 $k$，如果选择了 $pos_{i,j,k}$，但没选 $pos_{i-1,j,k-D}$，说明 $f(i,j)\ge k\land f(i-1,j)<k-D$，不合法，即不能在 $pos_{i,j,k}$ 和 $S$ 相连时，$pos_{i-1,j,k-D}$ 和 $T$ 相连，连边 $(pos_{i,j,k},pos_{i-1,j,k-D},+\infty)$。

求一个最小割，然后补上收益 $ans$ 即可。

# 实现

做了少量简省，把高度为 $1$ 的代价之间取了，算作负收益。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=65000,M=N*12,inf=100000000;

class DINIC_maxflow_mincut{//Dinic 实现最大流最小割，范围 int
    private://可以支持上下界网络流的删边操作
    #define NN N+10
    #define MM M+10
    struct edge{
        int v,c,nxt;
    }E[MM];
    int head[NN],esum=1;
    int cur[NN],dep[NN],qp[NN],flow,S,T;
    public:
    bool bfs(int MAXN){
        memset(dep,0,sizeof(int)*(MAXN)),dep[S]=1;
        memcpy(cur,head,sizeof(int)*(MAXN)),qp[1]=S;
        for(int h=1,t=2;h<t;){
            for(int u=qp[h++],i=head[u];i;i=E[i].nxt){
                if(dep[E[i].v]||!E[i].c) continue;
                dep[E[i].v]=dep[u]+1,qp[t++]=E[i].v;
                if(E[i].v==T) return 1;
            }
        }
        return 0;
    }
    int dfs(int u,int mf){
        if(u==T) return mf;
        int ret=0;
        for(int &i=cur[u];i;i=E[i].nxt){
            if(dep[E[i].v]!=dep[u]+1||!E[i].c) continue;
            int f=dfs(E[i].v,min(E[i].c,mf));
            mf-=f,ret+=f,E[i].c-=f,E[i^1].c+=f;
            if(mf==0) return ret;
        }
        dep[u]=0;return ret;
    }
    public:
    void init(int MAXN=N){//清空范围，建议略大一些
        esum=1,memset(head,0,sizeof(int)*(MAXN));
    }
    int maxflow(int s,int t,int MAXN=N){
        S=s,T=t,flow=0;
        while(bfs(MAXN)) flow+=dfs(S,INT_MAX);
        return flow;
    }
    inline void Edge(int u,int v,int c){
        E[++esum]={v,c,head[u]},head[u]=esum;
        E[++esum]={u,0,head[v]},head[v]=esum;
    }
    inline void pop_back(int u){//删除某个点的最后一条边，在上下界中比较常用
        head[u]=E[head[u]].nxt;
    }
    #undef NN
    #undef MM
}Dinic;

int n,m,h,d,S0,T0,ans,cst[44][44];

inline int pos(int i,int j,int k){
    return ((i-1)*m+(j-1))*h+k;
}

int main(){
    cin>>n>>m>>h>>d,Dinic.init(),S0=n*m*h+1,T0=S0+1;
    for(int i=1;i<=n;i++){for(int j=1;j<=m;j++){
        cin>>cst[i][j],ans-=cst[i][j];//必须付出的代价
    }}
    for(int k=2,a,t,now;k<=h;k++){for(int i=1;i<=n;i++){for(int j=1;j<=m;j++){
        cin>>a,now=pos(i,j,k),t=a-cst[i][j],cst[i][j]=a;
        Dinic.Edge(now,pos(i,j,k-1),inf);
        (t>0)?(Dinic.Edge(now,T0,t),0):(ans-=t,Dinic.Edge(S0,now,-t),0);
    }}}//如果为负，视作收益，先取
    for(int i=1;i<=n;i++){for(int j=1;j<=m;j++){
        for(int k=d+2,now;k<=h;k++){
            now=pos(i,j,k);
            if(i!=1) Dinic.Edge(now,pos(i-1,j,k-d),inf);
            if(j!=1) Dinic.Edge(now,pos(i,j-1,k-d),inf);
            if(i!=n) Dinic.Edge(now,pos(i+1,j,k-d),inf);
            if(j!=m) Dinic.Edge(now,pos(i,j+1,k-d),inf);
        }
    }}
    cout<<Dinic.maxflow(S0,T0)-ans;
    return 0;
}
```
:::
