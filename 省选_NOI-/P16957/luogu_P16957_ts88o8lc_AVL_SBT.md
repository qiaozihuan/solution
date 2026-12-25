> 目前该题题解区的题解都比较简略，对萌新十分不友好，于是本蒟蒻来写一篇超详细的题解。
### 思路
> 在学习本题解前你需要知道如何使用树状数组或线段树来维护子树问题的修改与查询。
> 
> 其实非常简单，在进行树的遍历的时候记录一下每个节点开始的 DFS 序 $l$ 和准备离开时的 DFS 序 $r$，观察到子树的 DFS 序是连续的，所以直接在区间 $[l,r]$ 上进行操作即可。

设 $p_x$ 表示地点 $x$ 在访问排列中的位置，即 $p_{a_i} = i$。

于是对于固定的根 $r$，危险度为：
$$
f_r = \sum_{1 \le i<j \le n} [\operatorname{LCA}(a_j,a_i) = a_j]
$$
令 $u = a_i,v = a_j$，则 $p_u<p_v$，条件变为 $\operatorname{LCA}(u,v) = v$，即：
$$
f_r = \sum_{p_u<p_v} [\operatorname{LCA}(u,v) = v]
$$
考虑树中任意一个点对 $(u,v)$，满足 $p_u<p_v$，那么删去节点 $v$ 后，树分成若干连通分量，设 $S(v,u)$ 为包含 $u$ 的那个连通分量。

以 $r$ 为根时，$v$ 是 $u$ 的祖先当且仅当 $r \notin S(v,u)$。

于是：
$$
f_r = \sum_{p_u<p_v} [r \notin S(v,u)]
$$
我们知道 $\in$ 是个好东西，特别好处理；而 $\notin$ 却是个坏东西，特别难处理。

所以考虑转化。

设：
$$
g_r = \sum_{p_u<p_v} [r \in S(v,u)]
$$
此时我们惊奇地发现：
$$
f_r+g_r = \binom{n}{2}
$$
所以：
$$
\begin{align*}
f_r &= \binom{n}{2}-g_r \\
&\Downarrow \\
\min_{r = 1}^n f_r &= \binom{n}{2}-\max_{r = 1}^n g_r
\end{align*}
$$
于是我们只需要求出：
$$
\max_{r = 1}^n g_r
$$
即可。

观察到 $g_r$ 统计的是有多少个满足 $p_u<p_v$ 点对 $(u,v)$，并且 $r$ 在 $S(v,u)$ 中。

于是我们按访问顺序从小到大处理节点，设当前处理到节点 $v$，并且 $p_v$ 是当前最大位置。

此时所有满足 $p_u<p_v$ 的节点 $u$ 都已经被处理过了，所以：
$$
\forall (p_u<p_v) \land (r \in S(v,u)),g_r \to g_r+1
$$
但是直接处理是 $O(n^2)$ 的，考虑优化。

观察到删去 $v$ 后，树分成若干个连通分量，设这些分量为：
$$
W_1,W_2,\dots,W_d
$$
其中 $d = \text{deg}(v)$。

对于任意一个已经处理过的节点 $u$，它一定落在某个 $W_k$ 中，此时 $S(v,u) = W_k$。

也就是说，对于同一个分支 $W_k$ 中的所有已处理节点 $u$，它们对应的 $S(v,u)$ 都是同一个 $W_k$。

设 $cnt_k$ 表示 $W_k$ 中已经处理过的节点数，那么对于这个分支 $W_k$，所有满足 $p_u<p_v$ 且 $u \in W_k$ 的点对 $(u,v)$，都会给满足 $r \in W_k$ 的 $g_r$ 加 $1$。

而由于有 $cnt_k$ 个这样的 $u$，所以：
$$
\forall r \in W_k,g_r \to g_r+cnt_k
$$
由于 $W_k$ 是一个子树，所以可以使用树状数组维护单点加、求区间和。

接下来就是如何快速处理 $g_r$ 的增加。

观察到删除 $v$ 之后，剩下的连通分量只有两种情况，一种是 $v$ 的儿子的子树，一种是除了 $v$ 子树外的所有点构成的子树。

于是我们分类讨论：
- 对于第一种情况，我们观察到 $v$ 的儿子的子树是可以使用线段树维护区间加。
- 对于第二种情况，令 $[l,r]$ 表示 $v$ 的子树在 DFS 序的区间，那么我们可以先对区间 $[1,n]$ 进行全体加 $cnt_k$ 的操作，然后再对区间 $[l,r]$ 进行全体减 $cnt_k$ 的操作即可（也使用线段树）。

至于为什么要用线段树而不是树状数组，那是因为还要维护全局最大值，即：
$$
\max_{r = 1}^n g_r
$$
于是我们就以 $O(n \log n)$ 的速度完成了 $g_r$ 的初始化维护。

接下来就是交换相邻的访问顺序，显然我们可以设 $u = a_{x_i},v = a_{x_i+1}$，那么：
- 交换前 $p_u<p_v$，贡献来自点对 $(v,u)$。
- 交换后 $p_u>p_v$，贡献来自点对 $(u,v)$。

那么我们只需要把旧的贡献删除，将新的贡献加入就行了。

而删除和加入本质上等价，所以我们只考虑加入。

观察到加入 $S(x,y)$ 的区间也需要分类讨论：
- 如果 $y$ 在 $x$ 的子树内，此时 $S(x,y)$ 就是 $x \to y$ 的路径上 $x$ 的第一个子节点 $v$，显然我们可以使用树上倍增找到 $v$，然后我们对于 $v$ 的子树 DFS 序区间做一遍区间加 $1$ 即可。
- 如果 $y$ 不在 $x$ 的子树内，此时 $S(x,y)$ 是整棵树去掉 $x$ 的子树，显然我们可以仿照之前那次分类讨论，令 $[l,r]$ 表示 $x$ 的子树在 DFS 序的区间，对区间 $[1,n]$ 进行加 $1$ 操作，然后对区间 $[l,r]$ 做一遍区间减 $1$ 即可。

显然删除操作就是反着来的，就不过多赘述了。

至于如何判断 $y$ 是否在 $x$ 的子树内，令 $[l_x,r_x]$ 和 $[l_y,r_y]$ 分别表示 $x$ 和 $y$ 在 DFS 序上的区间，于是显然等价于判断 $(l_x \le l_y) \land (r_y \le r_x)$。

总时间复杂度 $O((n+q) \log n)$，轻松通过。
:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
#define query(l,r) ask(r)-ask(l-1)
#define swap(a,b) a^=b^=a^=b
const int N = 2e5+5,NN = 8e5+5;
struct node
{
    ll maxx;
    ll add;
}t[NN];
struct _
{
    int l;
    int r;
}b[N];
int tt[N];
int a[N];
int p[N];
int dep[N];
int f[N][20];
vector<int>e[N];
int n;
int tot;
int s;
void push_down(int rt,int ls,int rs)
{
    if(t[rt].add)
    {
        t[ls].maxx+=t[rt].add;
        t[ls].add+=t[rt].add;
        t[rs].maxx+=t[rt].add;
        t[rs].add+=t[rt].add;
        t[rt].add = 0;
    }
}
void update(int rt,int l,int r,int ql,int qr,int k)
{
    if(ql<=l&&r<=qr)
    {
        t[rt].maxx+=k;
        t[rt].add+=k;
        return;
    }
    int mid = l+r>>1,ls = rt<<1,rs = ls|1;
    push_down(rt,ls,rs);
    if(ql<=mid)
    {
        update(ls,l,mid,ql,qr,k);
    }
    if(qr>mid)
    {
        update(rs,mid+1,r,ql,qr,k);
    }
    t[rt].maxx = max(t[ls].maxx,t[rs].maxx);
}
void add(int x)
{
    while(x<=n)
    {
        ++tt[x];
        x+=x&(-x);
    }
}
int ask(int x)
{
    int sum = 0;
    while(x)
    {
        sum+=tt[x];
        x-=x&(-x);
    }
    return sum;
}
void dfs(int x,int fa)
{
    b[x].l = ++tot;
    f[x][0] = fa;
    for(int v:e[x])
    {
        if(v == fa)
        {
            continue;
        }
        dep[v] = dep[x]+1;
        dfs(v,x);
    }
    b[x].r = tot;
}
int jump(int u,int v)
{
    for(int i = s;i>=0;--i)
    {
        int w = f[v][i];
        if(w&&dep[w]>dep[u])
        {
            v = w;
        }
    }
    return v;
}
bool cmp(int x,int y)
{
    return b[x].l<=b[y].l&&b[y].r<=b[x].r;
}
void update1(int x,int y,int val)
{
    if(cmp(x,y))
    {
        int v = jump(x,y);
        update(1,1,n,b[v].l,b[v].r,val);
    }
    else
    {
        update(1,1,n,1,n,val);
        update(1,1,n,b[x].l,b[x].r,-val);
    }
}
int main()
{
    ios_base::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int q;
    cin >> n >> q;
    s = 31-__builtin_clz(n);
    for(int i = 1;i<=n;++i)
    {
        cin >> a[i];
        p[a[i]] = i;
    }
    for(int i = 1;i<n;++i)
    {
        int x,y;
        cin >> x >> y;
        e[x].push_back(y);
        e[y].push_back(x);
    }
    dfs(1,0);
    for(int i = 1;i<=s;++i)
    {
        for(int j = 1;j<=n;++j)
        {
            f[j][i] = f[f[j][i-1]][i-1];
        }
    }
    int all = 0;
    for(int v = 1;v<=n;++v)
    {
        int u = a[v];
        for(int son:e[u])
        {
            if(son == f[u][0])
            {
                continue;
            }
            int cnt = query(b[son].l,b[son].r);
            update(1,1,n,b[son].l,b[son].r,cnt);
        }
        int cnt = query(b[u].l,b[u].r);
        cnt = all-cnt;
        update(1,1,n,1,n,cnt);
        update(1,1,n,b[u].l,b[u].r,-cnt);
        add(b[u].l);
        ++all;
    }
    ll res = 1ll*n*(n-1)>>1;
    cout << res-t[1].maxx << '\n';
    for(int i = 1;i<=q;++i)
    {
        int x;
        cin >> x;
        int u = a[x],v = a[x+1];
        swap(a[x],a[x+1]);
        update1(v,u,-1);
        update1(u,v,1);
        cout << res-t[1].maxx << '\n';
    }
    return 0;
}
```
:::
### 总结
当遇到比较复杂的数据结构题时，可以考虑把最终答案式子列出来，如果直接做复杂，可以考虑转化。

最重要的是，这种树上问题如果不用树剖那么一定是要转化成子树问题才能用树状数组或线段树来做的！
### 尾声
如果你也想让这篇题解被更多萌新看到，请你点一个小小的赞，助力我的文章造福更多萌新，谢谢你们！
