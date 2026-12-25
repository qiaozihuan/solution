# 题解：P17758 「RSOI-3G」树上操作 / tree

## 思路分析

其实我感觉我的做法不是很优，写了快 300 行。但是看这里没有题解，所以就来写了写。（其实是怕我过三天就忘了。）

若有不当之处，还请诸位大佬指明。

[题意传送门](https://www.luogu.com.cn/problem/P17758)

如何判断两个数的异或值是否大于等于 $X$，有两个情况：

1. 比 $X$ 的最高位更高的部分有不同。
2. 高位相同，但与 $X$ 的最高位对应的部分不同，且下面的位数异或后大于等于 $X$ 下面的部分。

情况一举例：$8(1000)\operatorname{xor} 2(0010)=1010>6(0110)$。

情况二举例：$12(1100)\operatorname{xor} 1(0001)=1101>8(1000)$。

那么我们可以把数分为三个部分：

- $H$：高于 $X$ 最高位的部分。
- $B$：与 $X$ 最高位对应的那一位。
- $L$：低于 $X$ 最高位的部分。

即可判断是否可以同时选择。

那么，按照 $H$ 将数分组，设为 $h$。每个非空组至少可以贡献一个（同一组内至少选一个）。如果组内可以找到一个合法的数对（符合情况二），则增加一个贡献。因为每个 $B$ 只能选一个（$H,B$ 均相同一定不合法），而 $B$ 只有两种情况：$1,0$。所以最多只能有一个额外贡献，将拥有额外合法的 $H$ 的组数定为 $lh$。

**每个 $H$ 组的贡献为：$1$ 或 $2$。**

则每个节点的答案：$ans_{u}=H+lh$。

## 树上处理

解决了数学问题，现在就要~~猴子~~上树了。

如果每个节点都扫描一遍树，复杂度 $O(n^{2})$，直接 T 飞了。那么我们就可以利用 DFS 序转化（好像跟树链刨分挺像的）。

我相信能做这道题的同学一定知道：一棵树的子树的 DFS 序就是一个连续区间：$l=dfn_{u}$，$r=dfn_{u}+siz_{u}-1$。

那问题就可以~~猴子~~下树：

**对于每个区间 $[l,r]$，计算其中出现过多少个 $H$，以及多少个 $H$ 存在合法数对。**

我们可以按照右端点的大小顺序来处理。

根据我们在第一步推出的公式：$ans_{u}=H+lh$。

我们需要维护两个东西。

### $H$ 的组数

即用树状数组（~~讨厌~~）维护 $last[H]$：某个 $H$ 在当前扫描前缀中最后一次出现的位置。

那么在每次右移时，只需要判断当前 $H$ 的变化即可，单点修改、查询。

那么计算 $H$ 的组数即为：$\boxed{cnt-\operatorname{query}(l-1)}$。

其中 $cnt$ 是当前所有非零 $last[H]$ 标记的总数。

### 存在合法数对的 $H$

（忘了怎么判断的，请回看章节 1。）

那么此时，我们其实已经保证了 $H$ 相同、$B$ 不同，只需要判断 $L$ 异或后是否大于等于 $X$ 的低位部分即可。

考虑用 0-1 Trie 按位查询。Trie 中存前面所有数的 $L$，再拿当前数的 $L$ 去比对。

那么我们需要找到一个位置 $p$，使得 $p$ 和 $r$ 组成合法数对，并且两者都在当前子树区间 $[l,r]$ 内。

用 $mv[v]$ 维护字典树中以 $v$ 为根的子树中最大的 DFS 序位置。我们只需要找到 $mv$ 最大的合法 $p$ 即可判断是否存在合法数对。一次查询中，我们可能找到不止一个合法数对。则需维护 $gd[H]$：截至当前位置，所有合法数对的较早位置的最大值。

则：$\boxed{gd_{H}\ge l}$ 就说明区间内存在合法数对。

## 代码实现

最后累加所有结点的 $ans$ 即可。

上代码。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define uint unsigned int
using namespace std;
const int N=1e6+10;
int n;
uint X;
uint A[N];
vector<int>e[N];

struct gdf{
    int fa,dep,siz,hson;
    int top,dfn;
}tr[N];

uint msk,C,lh;
struct gdf2{
    uint v;
    int id;
}ord[N];

bool comp1(gdf2 x,gdf2 y)
{
    return x.v<y.v;
}

int tot;
int dfn[N];
int gid[N];
int q[N],st[N];

struct gdf3{
    int rt[2][2];
    int last;
    int gd;
}grp[N];

vector<int>c0,c1,mv;
int bit[N];
int cnt;
int eh[N],en[N];
long long ans;

// 树状数组，维护当前所有标记位置
void add(int x,int v)
{
    for(;x<=n;x+=x&-x)
        bit[x]+=v;
}

int qry(int x)
{
    int s=0;
    for(;x;x-=x&-x)
        s+=bit[x];
    return s;
}

// 新建一个 Trie 节点
int nn()
{
    c0.push_back(0);
    c1.push_back(0);
    mv.push_back(0);
    return (int)mv.size()-1;
}

// 在 Trie 中查询与当前 L 异或后大于等于 C 的最大位置
int qt(int r0,int r1,uint L,int k,uint C)
{
    int xb=(L>>(k-1))&1;
    int cb=(C>>(k-1))&1;
    int u=0;
    int bs=0;
    if(cb==0)
    {
        int v=xb?r0:r1;
        if(v)
            bs=mv[v];
        u=xb?r1:r0;
    }
    else
        u=xb?r0:r1;
    for(int j=k-2;j>=0&&u;j--)
    {
        xb=(L>>j)&1;
        cb=(C>>j)&1;
        int sm=xb?c1[u]:c0[u];
        int df=xb?c0[u]:c1[u];
        if(cb==0)
        {
            if(df)
                bs=max(bs,mv[df]);
            u=sm;
        }
        else
            u=df;
    }
    if(u)
        bs=max(bs,mv[u]);
    return bs;
}

// 将当前 L 插入 Trie，并记录它的 DFS 序位置
void it(int &rt,uint L,int k,int p)
{
    int tb=(L>>(k-1))&1;
    if(!rt)
        rt=nn();
    int u=rt;
    mv[u]=p;
    for(int j=k-2;j>=0;j--)
    {
        int b=(L>>j)&1;
        int &v=b?c1[u]:c0[u];
        if(!v)
            v=nn();
        u=v;
        mv[u]=p;
    }
}

// 第一次遍历：求出每个节点的父亲、深度、子树大小和重儿子
void bfs1()
{
    int h=1,t=1;
    q[1]=1;
    tr[1].dep=1;
    tr[1].fa=0;
    while(h<=t)
    {
        int u=q[h++];
        ord[h-1].id=u;
        for(auto v:e[u])
        {
            if(v==tr[u].fa)continue;
            tr[v].fa=u;
            tr[v].dep=tr[u].dep+1;
            q[++t]=v;
        }
    }
    for(int i=n;i>=1;i--)
    {
        int u=ord[i].id;
        tr[u].siz=1;
        tr[u].hson=0;
        for(auto v:e[u])
        {
            if(v==tr[u].fa)continue;
            tr[u].siz+=tr[v].siz;
            if(tr[v].siz>tr[tr[u].hson].siz)
                tr[u].hson=v;
        }
    }
}

// 第二次遍历：按照重儿子优先的顺序求 DFS 序
void bfs2()
{
    int tp=0;
    st[++tp]=1;
    tr[1].top=1;
    while(tp)
    {
        int u=st[tp--];
        tr[u].dfn=++tot;
        dfn[tot]=u;
        for(auto v:e[u])
        {
            if(v==tr[u].fa||v==tr[u].hson)continue;
            st[++tp]=v;
            tr[v].top=v;
        }
        if(tr[u].hson)
        {
            int v=tr[u].hson;
            st[++tp]=v;
            tr[v].top=tr[u].top;
        }
    }
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    // 输入点权和树
    cin>>n>>X;
    for(int i=1;i<=n;i++)
        cin>>A[i];
    for(int i=1,u,v;i<n;i++)
    {
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }

    // 求树的 DFS 序和每个节点的子树大小
    bfs1();
    bfs2();

    // X=0 时，任意两个数都满足条件
    if(X==0)
    {
        for(int u=1;u<=n;u++)
            ans+=tr[u].siz;
        cout<<ans<<"\n";
        return 0;
    }

    // 拆出 X 的低 k 位，并计算每个数对应的 H
    int k=31-__builtin_clz(X);
    msk=(1u<<k)-1;
    C=X&msk;

    for(int i=1;i<=n;i++)
    {
        ord[i].v=A[i]>>(k+1);
        ord[i].id=i;
    }

    // 将相同 H 的数分到同一组
    sort(ord+1,ord+n+1,comp1);

    int G=0;
    lh=0;
    for(int i=1;i<=n;i++)
    {
        if(G==0||ord[i].v!=lh)
        {
            G++;
            lh=ord[i].v;
        }
        gid[ord[i].id]=G-1;
    }

    memset(grp,0,sizeof(grp[0])*G);

    // 按子树右端点存下对应的节点
    memset(eh,-1,sizeof(eh));
    for(int u=1;u<=n;u++)
    {
        en[u]=eh[tr[u].dfn+tr[u].siz-1];
        eh[tr[u].dfn+tr[u].siz-1]=u;
    }

    // C>0 时需要使用 Trie，提前分配空间
    if(C>0)
    {
        c0.reserve(n*k+1);
        c1.reserve(n*k+1);
        mv.reserve(n*k+1);
        c0.push_back(0);
        c1.push_back(0);
        mv.push_back(0);
    }

    // 按 DFS 序从左到右扫描
    for(int r=1;r<=n;r++)
    {
        int v=dfn[r];
        int tg=gid[v];
        int b=(A[v]>>k)&1;
        uint L=A[v]&msk;
        int p=0;

        // 查询同一 H 组中、B 相反的数，找出最大的合法位置
        if(C==0)
        {
            p=grp[tg].rt[b^1][0];
            grp[tg].rt[b][0]=r;
        }
        else
        {
            int r0=grp[tg].rt[b^1][0];
            int r1=grp[tg].rt[b^1][1];
            p=qt(r0,r1,L,k,C);
            int tb=(L>>(k-1))&1;
            it(grp[tg].rt[b][tb],L,k,r);
        }

        // 更新当前 H 组最后一次出现的位置
        if(grp[tg].last)
            add(grp[tg].last,-1);
        else
            cnt++;
        grp[tg].last=r;
        add(r,1);

        // 更新当前 H 组合法数对中较早位置的最大值
        if(p>grp[tg].gd)
        {
            if(grp[tg].gd)
                add(grp[tg].gd,-1);
            else
                cnt++;
            grp[tg].gd=p;
            add(p,1);
        }

        // 处理右端点为 r 的所有子树区间
        for(int u=eh[r];u!=-1;u=en[u])
        {
            int l=tr[u].dfn;
            ans+=(long long)cnt-qry(l-1);
        }
    }

    cout<<ans<<"\n";
    return 0;
}
