[原题传送门](https://www.luogu.com.cn/problem/P17891)

纪念 NOIP 2026 赛前模拟赛切掉此题。

祝大家 NOIP 2026 RP++

## Solution

对某个根 $r$，题目要求所有“根到边缘结点”的主干枝上，樱桃**种类集合完全相同**。

设这个公共集合为 $S$。注意两个关键限制：

1. **边缘结点**（度数为 $1$ 的点）才能被施展魔法，每次花费 $1$，可以把它改成任意颜色集合。
2. **根结点不是边缘结点**，所以即使根的度数也是 $1$，它也**不能改**。

于是对于根 $r$，所有“不能改”的点的颜色都必须属于 $S$：

- 所有非边缘结点（度数 $\ge 2$）；
- 根 $r$ 本身（无论它度数是多少）。

记这些必须出现的颜色并集为

$$
R_r=\bigcup_{\deg(u)\ge 2} w_u \;\cup\; \bigl(w_r \text{ if } \deg(r)=1\bigr),
$$

其中 $w_u$ 是点 $u$ 的颜色状压。

固定根 $r$，对每个边缘结点 $l\ne r$，设 $P_l$ 为路径 $r\to l$ 上所有点颜色的并集。

- 如果 $l$ **不修改**，那么该路径的并集就是 $P_l$，而所有路径的公共集合必须是 $S$，所以只能有 $S=P_l$。
- 同时必须有 $R_r\subseteq S$，否则那些不能改的点的颜色就丢了。
- 因此 $l$ 能不改，当且仅当 $P_l\supseteq R_r$，并且此时公共集合被迫取 $S=P_l$。

这带来一个重要结论：

> 所有“不改”的边缘结点，它们的 $P_l$ 必须**完全相同**，都等于公共集合 $S$。

所以做法就是枚举 $S\supseteq R_r$，数一数有多少个叶子的 $P_l$ 恰好等于 $S$，这些叶子不用改，其余叶子各花一次魔法。

答案为

$$
num-\max_{S\supseteq R_r}\#\{l:P_l=S\}.
$$

其中 $num$ 为可改叶子数，与叶子总数等价，若根本身是叶子则再减 $1$ 即可。

理解了以上内容，我们就可以开始愉快的换根了。

先以 $1$ 为根。

**定义**

- $son_{u,s}$：在 $u$ 的子树内，边缘结点 $l$ 满足路径 $u\to l$ 颜色并集为 $s$ 的个数。
- $up_{u,s}$：在 $u$ 的子树外，边缘结点 $l$ 满足路径 $u\to l$ 颜色并集为 $s$ 的个数。

则 $dp_{u,s}=son_{u,s}+up_{u,s}$ 就是以 $u$ 为根时，路径并集为 $s$ 的叶子数。

**初始化**

若 $u$ 是边缘结点，则它到自己这条“路径”只有自己：

$$
son_{u,w_u}=1.
$$

**第一次 DFS（求 $son$）**

合并孩子 $v$ 时，路径 $u\to l$ 相当于 $u$ 的颜色并上路径 $v\to l$：

$$
son_{u,\,s\mid w_u}\mathrel{+}=son_{v,s}.
$$

**第二次 DFS（换根求 $up$）**

把根从 $u$ 换到孩子 $v$。先用临时数组存下 $dp_u$，再扣掉 $v$ 子树内部的贡献：

$$
zy_s=son_{u,s}+up_{u,s},
$$

$$
zy_{s\mid w_u}\mathrel{-}=son_{v,s}.
$$

剩下的就是“从 $u$ 出发、但不经过 $v$ 子树”的叶子，它们到 $v$ 的路径还要并上 $w_v$：

$$
up_{v,\,s\mid w_v}\mathrel{+}=zy_s.
$$

这里**一定要用临时数组**，否则在枚举 $v$ 的各个孩子时会互相覆盖。

最后就是统计答案了

对每个根 $r$：

- 令 $req=R_r$。
- 可改叶子数 $cnt$：总叶子数减去“$r$ 本身是叶子”的 $1$。
- 枚举 $s\supseteq req$，令 $keep=dp_{r,s}$。
- 若 $r$ 是叶子且 $s=w_r$，注意 $dp$ 把根自己也当成叶子统计了进去，要减去 $1$。

$$
ans=\min_{s\supseteq req}\bigl(cnt-keep\bigr).
$$

## ACcode

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
vector<int> mp[200005];
int w[200005];
int dg[200005];
int son[200005][1<<6],up[200005][1<<6]; // son表示在以 i 为根的子树内满足条件的叶子，up 表示非子树内满足条件的叶子
int dp[200005][1<<6];
int zy[1<<6];
int cntyz;
void dfs1(int u,int fa)
{
    for(auto v:mp[u])
    {
        if(v==fa) continue;
        dfs1(v,u);
        for(int xx=0;xx<(1<<m);xx++)
        {
            son[u][xx|w[u]]+=son[v][xx];
        }
    }
}
void dfs2(int u,int fa)
{
    for(int xx=0;xx<(1<<m);xx++)
    {
        dp[u][xx]=son[u][xx]+up[u][xx];
    }
    for(auto v:mp[u])
    {
        if(v==fa) continue;
        for(int xx=0;xx<(1<<m);xx++)
        {
            zy[xx]=son[u][xx]+up[u][xx]; // 记得一定要开一个临时数组存一下转移，不然会覆盖
        }
        for(int xx=0;xx<(1<<m);xx++)
        {
            zy[xx|w[u]]-=son[v][xx];
        }
        for(int xx=0;xx<(1<<m);xx++)
        {
            up[v][xx|w[v]]+=zy[xx];
        }
        dfs2(v,u);
    }
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    // freopen("cherry.in","r",stdin);
    // freopen("cherry.out","w",stdout);
    cin>>n>>m;
    for(int i=1;i<n;i++)
    {
        int u,v;
        cin>>u>>v;
        mp[u].push_back(v);
        mp[v].push_back(u);
        dg[u]++,dg[v]++;
    }
    for(int i=1;i<=n;i++)
    {
        int k;
        cin>>k;
        while(k--)
        {
            int u;
            cin>>u;
            w[i]|=(1<<(u-1));
        }
    }
    int mnxx=0; // 一定要选的颜色集合
    for(int i=1;i<=n;i++)
    {
        if(dg[i]==1)
        {
            cntyz++;
            son[i][w[i]]=1;
        }
        else mnxx|=w[i];
    }
    dfs1(1,0);
    dfs2(1,0);
    for(int i=1;i<=n;i++)
    {
        int nyz=cntyz,nmnxx=mnxx;
        if(dg[i]==1) //特判叶子为根
        {
            nyz--;
            nmnxx|=w[i];
        }
        int ans=1e18;
        for(int xx=0;xx<(1<<m);xx++)
        {
            if((xx&nmnxx)!=nmnxx) continue;
            if(dg[i]==1&&w[i]==xx) ans=min(ans,nyz-(up[i][xx]+son[i][xx]-1));
            else ans=min(ans,nyz-(up[i][xx]+son[i][xx]));
        }
        cout<<ans<<" ";
    }
    return 0;
}
```

本文使用了 deepseek 进行与并修改与润色。
