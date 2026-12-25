# 前言

推广一种复杂度更优的做法，可以做到 $O(n^3)$，来源是[这篇题解](https://www.luogu.com.cn/article/vo46wv8i)。

前置知识：[二分图博弈](https://oi-wiki.org/math/game-theory/impartial-game/#%E4%BA%8C%E5%88%86%E5%9B%BE%E5%8D%9A%E5%BC%88)，Dinic 算法，tarjan 算法求解强连通分量。

OI-Wiki 上还有一种 [DM 分解](https://oi-wiki.org/graph/graph-matching/bigraph-match/#dulmagemendelsohn-%E5%88%86%E8%A7%A3)的方法，感兴趣的读者可以去了解该理论。

# 解题

## 初步转化

棋盘是一个经典的二分图，根据二分图博弈的知识，相当于要求：输出所有先手**必败**的结点。

不妨求解先手必胜的结点，即二分图最大匹配的所有必经点。

首先跑一遍 Dinic，得到一个最大匹配。

## 分析

关于判定一个点是否是最大匹配必经点，有定理如下：

- 定理：左部点 $u$ 是最大匹配的必经点，当且仅当 $u$ 是匹配点且 $u$ 和源点 $S$ 在 $G$ 的残量网络中不属于同一个 SCC。

证明：

定义交替经过匹配边和非匹配边的环称为**交替环**，将交替经过匹配边和非匹配边、一端未匹配且另一端已匹配的路径称为**交替路径**。

通过将当前求解出的最大匹配异或上若干个交替环和交替路径，可以生成所有合法的最大匹配。

:::info[简要证明]
异或上交替环或交替路径显然仍是一个最大匹配。

对于两个最大匹配（边集）$M_1,M_2$，则将其异或得到 $H$，得到的是**恰**包含在一个匹配中的边。

显然，一个点在 $M_1,M_2$ 中至多只有一条边，则在 $H$ 中的边数只可能是 $0,1,2$。

为 $0$ 不用考虑，为 $1,2$ 的共同构成了若干条链和若干条环，显然，环是**交替环**，链是**交替路径**。
:::

异或交替环并不影响一个点是否匹配，不考虑。

而异或上交替路径会产生影响，需要考虑。

匹配边在残量网络中由右部指向左部，非匹配边由左部指向右部。

则对于左部匹配点 $u$，若存在左部非匹配点 $v$ 有一条交替路径满足起点为 $v$，终点为 $u$，此时又同时有 $u\rightarrow S,S\rightarrow v$，则 $u$ 出现在了 $S$ 所在的 SCC 中。

反过来也容易说明。

对于右部点，可以交换左右重新跑一遍，但也可以和 $T$ 一起判定，此时边的方向要取反方向，又由于 $S,T$ 已经被割开，是互不影响的。

# 实现

$N=O(n^2),M=O(n^2)$，Dinic 跑二分图最大匹配复杂度为 $O(M\sqrt{N})=O(n^3)$，tarjan 复杂度为 $O(N+M)=O(n^2)$，总复杂度即为 $O(n^3)$。

特别注意，从 $S$ 开始跑 tarjan 时只能判定左部点，从 $T$ 开始时只能判定右部点。

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=10005,M=60005;
int n,m,tot,id[105][105],ans[N];//对编号维护
int sum,tp=0,dfn[N],low[N],stk[N],inst[N];//tarjan
int oe[N];//左部点(1)还是右部点(0)
char mp[105];

class DINIC_maxflow_mincut{//Dinic 实现最大流最小割，范围 int
    private://可以支持上下界网络流的删边操作
    #define NN N+10
    #define MM M+10
    struct edge{
        int v,c,nxt;
    }E[MM];
    int head[NN],esum=1;
    int cur[NN],dep[NN],qp[NN],flow,S,T;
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
    void tarjan(int u,int o){//o：哪一类边是可行的，tarjan 求 SCC
        dfn[u]=low[u]=++sum,stk[++tp]=u,inst[u]=1;
        for(int i=head[u],v;i;i=E[i].nxt){
            if(E[i].c!=o) continue;
            if(!dfn[v=E[i].v]) tarjan(v,o),low[u]=min(low[u],low[v]);
            else if(inst[v]) low[u]=min(low[u],dfn[v]);
        }
        if(low[u]!=dfn[u]) return;
        int p,lst=tp;
        do{
            p=stk[tp--],inst[p]=0;
        }while(p!=u);
        if(u<=tot) return;
        for(int i=1;i<=lst;i++){
            if(oe[stk[i]]==o) ans[stk[i]]=0;
        }//删掉和 S/T 在同一个 SCC 的情况，注意对左部点或者右部点有限制
    }
    void check(){//准备跑 tarjan
        for(int i=head[tot+1];i;i=E[i].nxt){
            if(E[i].c==0) ans[E[i].v]=1;//首先要是匹配点
        }
        for(int i=head[tot+2];i;i=E[i].nxt){
            if(E[i].c==1) ans[E[i].v]=1;//从 T 出发的情况
        }//两个图是割开的，不会产生奇怪问题
        tarjan(tot+1,1),tarjan(tot+2,0);
    }
    #undef NN
    #undef MM
}Dinic;

int main(){
    scanf("%d%d",&n,&m),Dinic.init();
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++) id[i][j]=++tot,oe[tot]=(i+j)&1;
    }
    for(int i=1;i<=n;i++){
        scanf(" %s",mp+1);
        for(int j=1;j<=m;j++){
            if(mp[j]=='#') id[i][j]=0,ans[id[i][j]]=1;//删除
        }
    }//(i+j)&1=1 为左部点
    for(int i=1;i<=n;i++){
        for(int j=2-(i&1);j<=m;j+=2){//枚举右部点
            if(id[i][j]==0) continue;
            if(id[i][j-1]) Dinic.Edge(id[i][j-1],id[i][j],1);
            if(id[i][j+1]) Dinic.Edge(id[i][j+1],id[i][j],1);
            if(id[i-1][j]) Dinic.Edge(id[i-1][j],id[i][j],1);
            if(id[i+1][j]) Dinic.Edge(id[i+1][j],id[i][j],1);
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){//枚举右部点
            if(id[i][j]==0) continue;
            if((i+j)&1) Dinic.Edge(tot+1,id[i][j],1);
            else Dinic.Edge(id[i][j],tot+2,1);
        }
    }
    Dinic.maxflow(tot+1,tot+2),Dinic.check();//跑最大流
    int res=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++) res+=ans[id[i][j]]==0;
    }
    if(res==0) return puts("LOSE"),0;
    puts("WIN");
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(ans[id[i][j]]==0) printf("%d %d\n",i,j);
        }
    }
    return 0;
}
```
:::
