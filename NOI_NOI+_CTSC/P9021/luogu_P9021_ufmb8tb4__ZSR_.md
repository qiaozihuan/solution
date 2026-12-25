### [P9021 [USACO23JAN] Subtree Activation P](https://www.luogu.com.cn/problem/P9021)

考虑建一个新图出来。新图中包含原图的所有点以及一个超级原点 $S$。对于原图中的点 $u$，我们将它在新图中对应的点和超级原点连边，边权为 $size_{u}$。对于原图中直接相连的两个点 $u,v$，我们将它们两个在新图中对应的点连边，边权为 $size_{u}-size_{v}$。问题就可以转化成在新图中选择一些边，一条边可以选择多次，求出满足选择的所有边构成了欧拉回路的最小边权和。

这样为什么是对的呢？首先考虑从没有点亮任何节点的状态变为点亮了以 $u$ 为根的子树的状态，代价就是 $S$ 到 $u'$ 的边权，其中 $u'$ 表示 $u$ 在新图中对应的节点，下文同。然后考虑从点亮 $u$ 的子树到点亮 $v$ 的子树。这里有两种情况，如果 $u$ 是 $v$ 的祖先，那么就是 $v'$ 不断沿着 $v$ 的父亲走到 $u'$ 的路径长度；如果 $u$ 不是 $v$ 的祖先，那么显然就只能先把 $u$ 整个熄灭，然后再打开 $v$，也就是 $u'$ 到 $S$ 再到 $v'$。至此，所有的可能的操作便可以在新图中表示出来。

那么怎么求最小的边权和呢？考虑在原图上做树形 $dp$。令 $dp_{i,0/1,0/1}$ 表示节点 $i$ 是否和 $S$ 连通，节点 $i$ 的度数模 $2$ 的余数是多少的情况下的最小边权和。初始状态可以根据 $S$ 到 $i'$ 的这条边确定。最后的答案就是 $dp_{1,1,0}$。时间复杂度 $O(n)$。

code
```
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+10,INF=0x3f3f3f3f;
int n;
int h[N],to[N],nxt[N],idx;
int size[N];
int f[N][2][2],g[2][2];
inline void add(int a,int b)
{
    to[++idx]=b;
    nxt[idx]=h[a];
    h[a]=idx;
}
void dfs1(int u)
{
    size[u]=1;
    for (int i=h[u];i;i=nxt[i])
    {
        int v=to[i];
        dfs1(v);
        size[u]+=size[v];
    }
}
void dfs2(int u)
{
    f[u][0][1]=INF,f[u][1][0]=2*size[u],f[u][1][1]=size[u];
    for (int i=h[u];i;i=nxt[i])
    {
        int v=to[i];
        dfs2(v);
        memset(g,0x3f,sizeof g);
        for (int cu=0;cu<2;++cu)
        {
            for (int mu=0;mu<2;++mu)
            {
                for (int cv=0;cv<2;++cv)
                {
                    for (int mv=0;mv<2;++mv)
                    {
                        if (mv==0)
                        {
                            g[cu|cv][mu^mv]=min(g[cu|cv][mu^mv],f[u][cu][mu]+f[v][cv][mv]+2*(size[u]-size[v]));
                            if (cv) g[cu][mu]=min(g[cu][mu],f[u][cu][mu]+f[v][cv][mv]);
                        }
                        else g[cu|cv][mu^mv]=min(g[cu|cv][mu^mv],f[u][cu][mu]+f[v][cv][mv]+(size[u]-size[v]));
                    }
                }
            }
        }
        for (int cu=0;cu<2;++cu)
        {
            for (int mu=0;mu<2;++mu)
            {
                f[u][cu][mu]=g[cu][mu];
            }
        }
    }
}
int main()
{
    scanf("%d",&n);
    for (int i=2,j;i<=n;++i)
    {
        scanf("%d",&j);
        add(j,i);
    }
    dfs1(1);
    dfs2(1);
    printf("%d\n",f[1][1][0]);
    return 0;
}
```
