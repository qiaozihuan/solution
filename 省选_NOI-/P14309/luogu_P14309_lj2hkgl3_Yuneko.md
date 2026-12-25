深刻。

# 题目链接

[P14309 【MX-S8-T2】配对](https://www.luogu.com.cn/problem/P14309)

# 解题思路

先不考虑交换操作。

首先开始就有个结论，对于一个子树 $x$，若有 $y$ 个在 $x$ 子树内需要消除的节点，那么我们在 $x$ 这个子树内我们最多会消除 $\lfloor \frac{y}{2} \rfloor$ 对节点，具体证明就是，如果不在当前子树消除，那么你就需要在 $x$ 子树外删除，那么一定会有至少两个点花额外的代价来经过 $(fa_x,x)$ 这条边，一定不优。

可以直接 $O(n)$ dp 做，$f_x$ 表示以 $x$ 为根的子树即可，转移不难。

接下来考虑交换操作。

考虑刻画一下这个操作本质在干什么，发现这个操作就是将一个 $c_x = 0$ 的点变为 $c_x = 1$，将一个 $c_y = 1$ 的点变为 $c_y = 0$。

由于 $\sum_{i=1}^{n} c_i$ 的值可能为奇数，因此我们认为若 $\sum_{i=1}^{n} c_i$ 的值为奇数，则我们可以将一个额外的点 $c_z = 1$ 变为 $c_z = 0$。

那么我们容易 dp，$f_{u,0/1/2,0/1}$ 表示以 $u$ 为根的子树，进行了几次 $c_i = 1 \to 0$ 的操作，进行了几次 $c_i = 0 \to 1$ 的操作。

时间复杂度 $O(n)$。

# 参考代码

```cpp
//sunny
ll n;
ll x,y,z;
ll a[1000010];
vector<pii>G[1000010];
ll f[1000010][3][2];
ll g[1000010][3][2];
ll sz[1000010];
void Dfs2(ll x,ll fa)
{
    sz[x]=a[x];
    for(auto i:G[x])
        if(i.x!=fa)
            Dfs2(i.x,x),
            sz[x]+=sz[i.x];
}
//tulpa
void Dfs(ll x,ll fa)
{
    f[x][0][0]=0;
    if(a[x])
        f[x][1][0]=0;
    else
        f[x][0][1]=0;
    for(auto i:G[x])
        if(i.x!=fa)
        {
            Dfs(i.x,x);
            forl(j,0,2)
                forl(k,0,1)
                    g[x][j][k]=LM;
            forl(j,0,2)
                forl(k,0,1)
                    forl(jj,0,2)
                        forl(kk,0,1)
                        {
                            ll p=j+jj,q=k+kk;
                            if(p>2 || q>1)
                                continue;
                            Min(g[x][p][q],f[x][j][k]+f[i.x][jj][kk]+i.y*((sz[i.x]+jj+kk)%2==1));
                        }
            forl(j,0,2)
                forl(k,0,1)
                    f[x][j][k]=g[x][j][k];
        }
}
void _clear(){}
void solve()
{
    _clear();
    cin>>n;
    forl(i,1,n)
        cin>>a[i];
    forl(i,2,n)
        cin>>x>>y>>z,
        G[x].pb({y,z}),
        G[y].pb({x,z});
    Dfs2(1,0);
    forl(i,0,n+1)
        forl(j,0,2)
            forl(k,0,1)
                f[i][j][k]=LM;
    // return ;
    Dfs(1,0);
    if(sz[1]&1)
        cout<<min(f[1][1][0],f[1][2][1])<<endl;
    else
        cout<<min(f[1][0][0],f[1][1][1])<<endl;
}
```
