发现题解区都是树剖后双 $\log$ 做法，决定来写单 $\log$ 的做法。

主要区别是直接在树上求并集，而不是拆分成 $k \log n$ 个区间后在序列上求并集。

### 题意简述

给定一棵树，需要支持子树加、求多条链的并的和。

数据范围不全：树根应该是 $1$，且每次的 $delta$ 不超过 $50$。

## 做法

我们考虑维护每个点到根的路径上的果子数之和，称为 $sum_x$，这样查询一条链 $x \to y$，的时候，若假设 $x$ 是 $y$ 的祖先，那么答案就是 $sum_y - sum_{fa_x}$。

### 修改

我们可以将修改操作进行类似差分的转化。

容易发现对 $x$ 进行子树加 $delta$ 时，实质上对于 $x$ 子树内的任意一点 $v$，其 $sum$ 值会发生如下变化：

$$
sum_v \gets sum_v + dep_v \times delta - (dep_x - 1) \times delta
$$

发现这并不是很好维护，我们考虑将与深度有关的和与深度无关的分开维护，具体地，令 $sum_x = dt_x \times dep_x + val_x$，于是子树加时只需要分别对 dfs 序上的 $dt$ 和 $val$ 值进行区间加就行了，这是容易差分后使用树状数组维护的。

### 询问

询问比较麻烦，我们考虑维护一个链的集合，该集合满足：

1. 任意两条链无交。
2. 任意一条链上的节点深度单调递增（即符合题目询问的链的条件）。

于是我们只需要在向集合中加链时维持集合的性质即可。在把所有询问的链加入集合后，只需取出集合中的所有链，然后直接将每条链的答案相加即可。

**那么如何在向集合中加链时维持集合的性质呢？**

设对于集合中的或加入的链 $l$，设 $up_l$ 为 $l$ 中**深度最小的点的父亲**，$down_l$ 则为深度最大的点。

假设即将新加入链 $x$，我们枚举原来集合中的每一条链 $y$，进行以下操作：

> 令 $L = \operatorname{lca}(down_x,down_y)$。
>
> 如果 $dep_L \le \max(dep_{up_x},dep_{up_y})$，则说明两链无交，不进行任何操作，直接跳过。
>
> 如果 $L = down_x$ 或 $L = down_y$，则说明 $x,y$ 在同一条从叶节点到根的路径上，直接将 $x$ 设为两条链的并，然后在集合中删除 $y$。
>
> 上面两条都不符合，则可以看出 $x,y$ 在树上覆盖了一个“人”状的区域，我们把 $L$ 及以上的链部分分派给 $x$，两条链在“人”字交点以下的左右部分不变，具体地，进行以下操作：
>
> 将 $up_x$ 设为 $up_x,up_y$ 中深度较小的点；将 $up_y$ 设为 $L$。

为什么这样可以维持集合的性质呢？

首先，对于集合中原有的链，可以发现其覆盖区域只会是原来的子集，不会覆盖原来没有覆盖的点，因为原来任意两条链无交，覆盖区域缩小后依然无交。

然后，对于新加入的链，我们可以发现其覆盖范围不会缩小，而每次枚举进行操作后的 $x,y$ 一定是无交的，所以可以推出原集合中的所有链修改后与新加入的链修改前无交。

最后，我们可以发现新加入的链修改后扩大的部分一定是原集合中的链覆盖的一部分“挪移”了过来，这一部分中的每个点在原集合中恰好被一条链覆盖，挪移过来之后就没有其它的链覆盖，自然也就无交了。

### 复杂度

修改需要使用树状数组维护，时间复杂度：$O(Q \log n)$。

维护集合时需要进行 $O(Qk^2)$ 次查询 LCA，使用一个 $\Theta(n \log n)$ 预处理、$\Theta(1)$ 询问的 LCA 就可以做到 $O(n \log n + Qk^2)$。

统计答案时每次需要进行 $O(k)$ 次询问，复杂度是 $O(Qk\log n)$。

于是总时间复杂度就是 $O(n \log n + Qk^2 + Qk\log n)$。

空间复杂度的瓶颈只在 LCA 的 ST 表的 $\Theta(n \log n)$。

:::success[[AC 代码]()]
```cpp
// Code By Jason331
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned int uint;

constexpr int N = 200007,SEG = 1 << 19 ^ 7,LOG = 18,mod = (1ll << 31) - 1;

struct ART
{
    uint sum[N];
    void add(int x,int v) {for(;x < N;x += x & -x) sum[x] += v;}
    uint find(int x) {uint ans = 0;for(;x;x -= x & -x) ans += sum[x];return ans;}
}val,kt;

int n,q,dep[N],siz[N],cnt[N],con[N * 2],dtop,dfn[N],tl[LOG][N],fa[N],rnk[N];
struct edge {int u,v;} pl[N],tmpl[7];

inline void add(int l,int r,uint kv,uint v)
{
    val.add(l,v),val.add(r + 1,(uint)-v);
    kt.add(l,kv),kt.add(r + 1,(uint)-kv);
}

inline uint find(int p)
{
    return val.find(p) + kt.find(p) * dep[rnk[p]];
}

inline void cd(int x,int f)
{
    tl[0][dfn[x] = ++dtop] = fa[x] = f;
    rnk[dtop] = x;
    dep[x] = dep[f] + 1;
    siz[x] = 1;
    for(int i = cnt[x];i <= cnt[x + 1] - 1;i++)
        if(con[i] != f)
            cd(con[i],x),siz[x] += siz[con[i]];        
}

inline int get(int x,int y) {return dfn[x] < dfn[y]?x:y;}

inline void make()
{
    for(int w = 0;w <= LOG - 2;w++)
        for(int i = 1;i <= n - (1 << (w + 1)) + 1;i++)
            tl[w + 1][i] = get(tl[w][i],tl[w][i + (1 << w)]);
}

inline int lca(int x,int y)
{
    if(x == y) return x;
    if(dfn[x] > dfn[y]) swap(x,y);
    int w = __lg(dfn[y] - dfn[x]);
    return get(tl[w][dfn[x] + 1],tl[w][dfn[y] - (1 << w) + 1]);
}

inline void split(edge &x,edge &y)
{
    if(x.u == -1) return;
    int ld = lca(x.v,y.v);
    if(dep[ld] <= dep[x.u] || dep[ld] <= dep[y.u]) return;
    if(ld == x.v || ld == y.v)
    {
        y.u = dep[y.u] > dep[x.u]?x.u:y.u;
        y.v = dep[y.v] > dep[x.v]?y.v:x.v;
        x.u = -1;
        return;
    }
    y.u = dep[y.u] > dep[x.u]?x.u:y.u;
    x.u = ld;
}

int main()
{
    scanf("%d",&n);
    for(int i = 1;i <= n - 1;i++) 
    {
        scanf("%d%d",&pl[i].u,&pl[i].v);
        cnt[pl[i].u]++,cnt[pl[i].v]++;
    }
    for(int i = 1;i <= n + 1;i++) cnt[i] += cnt[i - 1];
    for(int i = 1;i <= n;i++)
    {
        con[--cnt[pl[i].u]] = pl[i].v;
        con[--cnt[pl[i].v]] = pl[i].u;
    }
    cd(1,0);
    make();
    scanf("%d",&q);
    while(q--)
    {
        int opt,k,x,v;
        scanf("%d",&opt);
        if(opt == 0)
        {
            scanf("%d%d",&x,&v);
            uint disval = (uint)-(uint(dep[x] - 1) * (uint)v);
            add(dfn[x],dfn[x] + siz[x] - 1,v,disval);
        }
        else if(opt == 1)
        {
            ll ans = 0;
            scanf("%d",&k);
            for(int i = 1;i <= k;i++)
            {
                scanf("%d%d",&tmpl[i].u,&tmpl[i].v);
                if(dep[tmpl[i].u] > dep[tmpl[i].v])
                    swap(tmpl[i].u,tmpl[i].v);
                tmpl[i].u = fa[tmpl[i].u];
                for(int j = 1;j <= i - 1;j++)
                    split(tmpl[j],tmpl[i]);
            }
            for(int i = 1;i <= k;i++)
                if(tmpl[i].u != -1)
                {
                    ans += (ll)find(dfn[tmpl[i].v]) - find(dfn[tmpl[i].u]);
                }
            ans = ans % (1ll << 31) + (1ll << 31);
            printf("%lld\n",ans & mod);
        }
    }
    return 0;
}
```
:::

加了快读后可以成为[最优解](https://www.luogu.com.cn/record/list?pid=P12693\&orderBy=1\&status=\&page=1)。

事实上这个方法在 $O(Qk^2)$ 的部分常数巨大，能够成为最优解只是因为做这个题目的人少，没人认真卡。

## 后记

其实可以对询问的多条链建虚树，然后在虚树上 dfs 做到时间复杂度 $O(n \log n + Qk\log k + Qk\log n)$，但是在 $k = 5$ 下 $O(k ^ 2)$ 与 $O(k \log k)$ 没什么区别，后者还可能因为常数更大更慢。
