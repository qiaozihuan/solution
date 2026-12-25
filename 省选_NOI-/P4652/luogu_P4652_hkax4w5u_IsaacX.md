## [P4652](https://www.luogu.com.cn/problem/P4652)
赛时口胡出了只需要树上差分的 $\mathcal{O(n)}$ 做法，可是没时间打，只能说**多练**。
### 思路
首先~~猜出~~，一个边**可能被定向**当且仅当这个边是一个**割边**（别的题解有证明）。

如果一条边不会是割边，当且仅当这个边**在环上**。这样，我们先建出 dfs 树，对于每条**非树边**，把这条边唯一对应的环标记上，树上差分和树剖皆可。

求出了所有割边，考虑什么时候一条割边 $e$ 会被定向。发现当且仅当有一个限制 $(p_i,q_i)$，满足 $p_i$ 和 $q_i$ **恰好分处** $e$ 被割开形成的两个边双里。这样，再次使用树上差分，把 $p_i\rightarrow q_i$ 的路径标记上，表示这条路径上的割边被定向左/右。

注意：这里的树上差分可以不带 log，只需要把两个断点的 $sum$ 值一个加一，一个减一即可，想想为什么。

有两个坑点：一个是图有重边，一个是图不保证联通。
### 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 100005
int n,m;
int tot=1,head[N];
struct Edge{int next,to;}e[N<<1];
void add_edge(int u,int v){e[++tot]={head[u],v};head[u]=tot;}
int bk[N],sum[N],is[N],bk2[N];char ans[N];
int dfn[N],idx;
void dfs1(int u,int from)
{
    bk[u]=1;dfn[u]=++idx;
    for(int i=head[u];i;i=e[i].next)
    {
        int v=e[i].to;
        if(i==(from^1)) continue;
        if(bk[v])
        {
            if(dfn[v]<dfn[u]) sum[u]++,sum[v]--,is[i/2]=1;ans[i/2]='B';
            continue;
        }
        dfs1(v,i);
    }
}
int bk1[N];
void dfs2(int u,int from)
{
    bk1[u]=1;
    for(int i=head[u];i;i=e[i].next)
    {
        int v=e[i].to;  
        if(i==(from^1)||is[i/2]) continue;
        dfs2(v,i);sum[u]+=sum[v];
        if(sum[v]) ans[i/2]='B';
    }
}
void dfs3(int u,int from)
{
    bk1[u]=1;
    for(int i=head[u];i;i=e[i].next)
    {
        int v=e[i].to;
        if(i==(from^1)||is[i/2]) continue;
        dfs3(v,i);sum[u]+=sum[v];
        if(ans[i/2]=='B') continue;
        if(sum[v]<0) ans[i/2]=i&1?'R':'L';
        else if(sum[v]>0) ans[i/2]=i&1?'L':'R';
        else ans[i/2]='B';
    }
}
int main()
{
    scanf("%d%d",&n,&m);
    for(int i=1,x,y;i<=m;i++)
    {
        scanf("%d%d",&x,&y);
        add_edge(x,y);add_edge(y,x);
    }
    for(int i=1;i<=m;i++) ans[i]=' ';
    for(int i=1;i<=n;i++) if(!bk[i]) dfs1(i,0);
    for(int i=1;i<=n;i++) if(!bk1[i]) dfs2(i,0);
    memset(sum,0,sizeof sum);
    memset(bk1,0,sizeof bk1);
    int k;scanf("%d",&k);
    while(k--)
    {
        int x,y;
        scanf("%d%d",&x,&y);
        sum[x]--;sum[y]++;
    }
    for(int i=1;i<=n;i++) if(!bk1[i]) dfs3(i,0);
    for(int i=1;i<=m;i++) if(ans[i]==' ') ans[i]='B';
    for(int i=1;i<=m;i++) cout << ans[i];
}
```
点个赞再走吧，同时推荐码农选手 [Absmatt的题解](https://www.luogu.com.cn/blog/yaohaoyou/solution-p4652)。
