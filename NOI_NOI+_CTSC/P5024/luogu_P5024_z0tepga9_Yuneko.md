# 题目链接

[P5024 - [NOIP 2018 提高组] 保卫王国](https://www.luogu.com.cn/problem/P5024)

# 解题思路 & 参考代码

容易注意到答案即为树上所有点的权值综合减去树上最大权独立集，考虑如何维护树上最大权独立集。

### $O(nm)$：

考虑暴力 dp，设 $f_{i,0/1}$ 表示 $i$ 子树内 不选 / 选取 点 $i$ 的最大权独立集权值。

容易得到转移方程：

- $f_{u,0} \gets \displaystyle\sum_{v \in son_u}^{} \max(f_{v,0}, f_{v,1})$；
- $f_{u,1} \gets a_u + \displaystyle\sum_{v \in son_u}^{} f_{v,0}$。

然后注意到本题还有限制钦定 选 / 不选 某个节点，具体实现而言，若钦定选一个节点 $x$，则将这个点的点权减去 $10^{12}$，否则将这个点的点权加上 $10^{12}$ 即可。

那么这样朴素实现时间复杂度是 $O(nm)$ 的。

### $O(w^3m \log^2 n)$：

由于这是树上 dp 且是这个形式，我们考虑使用重剖优化。

设 $g_{i,0}$ 表示所有 $i$ 的轻儿子可选可不选的最大独立集权值，$g_{i,1}$ 表示所有 $i$ 的轻儿子均不选的最大独立集权值。

则此时转移方程变为：

- $f_{u,0} \gets g_{u,0} + \max(f_{son_u,0},f_{son_u,1})$；
- $f_{u,1} \gets a_u + g_{u,1} + f_{son_u,0}$。

注意到单点修改只会影响到每条重链顶端节点父亲的 $g$，且转移项仅和 $u,son_u$ 相关。

于是我们考虑使用动态 dp 来维护这个东西，但是 $a_u$ 不太好办，于是我们把 $g_{u,1} \gets g_{u,1} + a_u$ 即可维护。

于是我们推一下可以得到其转移矩阵形式（注意，根据原 dp 形式，这里转移的过程为 $\max,+$ 矩阵）：

$$
\begin{pmatrix}
    f_{son_u,0} & f_{son_u,1}
\end{pmatrix}

\times 

\begin{pmatrix}
    g_{u,0} & g_{u,1}\\
    g_{u,0} & -10^{18}\\
\end{pmatrix}

=

\begin{pmatrix}
    f_{u,0} & f_{u,1}
\end{pmatrix}
$$

于是我们重剖后使用线段树维护一下矩阵即可。

时间复杂度 $O(w^3m \log^2 n)$，其中 $w = 2$，可以通过此题。

:::info[参考代码]
因为矩阵乘法不满足交换律，所以实现时矩阵要转一下。
```cpp
struct node{
    ll n,m;
    ll a[2][2];
    node(ll x=1,ll y=1)
    {
        n=x,m=y;
        forl(i,0,1)
            forl(j,0,1)
                a[i][j]=MLM;
    }
    node friend operator * (node x,node y)
    {
        node z(x.n,y.m);
        forl(i,0,x.n)
            forl(j,0,x.m)
                forl(k,0,y.m)
                    z.a[i][k]=max(z.a[i][k],x.a[i][j]+y.a[j][k]);
        return z;
    }
}A[100010];
string _;
ll n,m;
ll S;
ll a[100010];
ll x,y,X,Y;
vector<ll>G[100010];
ll fa[100010],dep[100010],son[100010],top[100010];
ll sz[100010],dfn[100010],id[100010],k;
ll f[100010][2],g[100010][2];
ll r[100010];
void Dfs(ll x,ll _fa)
{
    fa[x]=_fa,dep[x]=dep[_fa]+1;
    sz[x]=1,son[x]=0;
    f[x][1]=a[x];
    for(auto i:G[x])
        if(i!=_fa)
        {
            Dfs(i,x);
            f[x][0]+=max(f[i][0],f[i][1]);
            f[x][1]+=f[i][0];
            if(sz[son[x]]<sz[i])
                son[x]=i;
            sz[x]+=sz[i];
        }
}
void Dfs2(ll x,ll hd)
{
    top[x]=hd;
    g[x][1]=a[x];
    dfn[x]=++k;
    id[k]=x;
    r[hd]=k;
    if(son[x])
        Dfs2(son[x],hd);
    for(auto i:G[x])
        if(i!=fa[x] && i!=son[x])
        {
            Dfs2(i,i);
            g[x][0]+=max(f[i][0],f[i][1]);
            g[x][1]+=f[i][0];
        }
}
struct SegTree{
    struct Tree{
        ll l,r;
        node m;
    }tree[400010];
    void pushup(ll x){
        tree[x].m=tree[x*2].m*tree[x*2+1].m;
    }
    void build(ll x,ll l,ll r)
    {
        tree[x].l=l,tree[x].r=r;
        if(l==r)
        {
            tree[x].m.a[0][0]=tree[x].m.a[0][1]=g[id[l]][0];
            tree[x].m.a[1][0]=g[id[l]][1];
            tree[x].m.a[1][1]=MLM;
            A[l]=tree[x].m;
            return ;
        }
        build(x*2,l,mid);
        build(x*2+1,mid+1,r);
        pushup(x);
    }
    void upd(ll x,ll l)
    {
        if(tree[x].l==tree[x].r)
        {
            tree[x].m=A[l];
            return ;
        }
        ll Mid=(tree[x].l+tree[x].r)/2;
        if(l<=Mid)
            upd(x*2,l);
        if(Mid<l)
            upd(x*2+1,l);
        pushup(x);
    }
    node query(ll x,ll l,ll r)
    {
        if(l<=tree[x].l && tree[x].r<=r)
            return tree[x].m;
        ll Mid=(tree[x].l+tree[x].r)/2;
        if(l>Mid)
            return query(x*2+1,l,r);
        if(Mid>=r)
            return query(x*2,l,r);
        return query(x*2,l,r)*query(x*2+1,l,r);
    }
}T;
void upd(ll x,ll y)
{
    node m1(1,1),m2(1,1);
    A[dfn[x]].a[1][0]+=y;
    a[x]+=y;
    while(x)
    {
        m1=T.query(1,dfn[top[x]],r[top[x]]);
        T.upd(1,dfn[x]);
        m2=T.query(1,dfn[top[x]],r[top[x]]);
        x=fa[top[x]];
        A[dfn[x]].a[0][0]+=max(m2.a[0][0],m2.a[1][0])-max(m1.a[0][0],m1.a[1][0]);
        A[dfn[x]].a[0][1]=A[dfn[x]].a[0][0];
        A[dfn[x]].a[1][0]+=m2.a[0][0]-m1.a[0][0];
    }
}
void solve()
{
    cin>>n>>m>>_;
    forl(i,1,n)
        cin>>a[i],
        S+=a[i];
    forl(i,2,n)
        cin>>x>>y,
        G[x].pb(y),
        G[y].pb(x);
    Dfs(1,0);
    Dfs2(1,1);
    T.build(1,1,n);
    forl(_,1,m)
    {
        cin>>X>>x>>Y>>y;
        // cout<<X<<' '<<x<<' '<<Y<<' '<<y<<endl;
        if(!x && !y && (fa[X]==Y || fa[Y]==X))
        {
            cout<<-1<<endl;
            continue;
        }
        upd(X,x?-1e12:1e12);
        upd(Y,y?-1e12:1e12);
        auto nw=T.query(1,dfn[top[1]],r[top[1]]);
        ll ans=S-max(nw.a[0][0],nw.a[1][0])+(x?0:1e12)+(y?0:1e12);
        cout<<ans<<endl;
        upd(X,x?1e12:-1e12);
        upd(Y,y?1e12:-1e12);
    }
}
```
:::
