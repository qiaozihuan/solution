# 题目链接

[P9527 [JOIST 2022] 洒水器 / Sprinkler](https://www.luogu.com.cn/problem/P9527)

# 解题思路 & 参考代码

设 $d = \max(D_k)$。

注意到修改操作的 $d$ 比较小，这启示我们在一个点 $u$ 的 $O(d)$ 个祖先上维护信息。

记 $f(u,i)$ 表示将 $u$ 子树中与 $u$ 距离 **恰好** 为 $i$ 的点权乘上 $f(u,i)$，那么查询时直接从这个点开始暴力跳 $O(d)$ 个祖先即可。

那么修改的话只需要对操作节点的祖先拆一下贡献即可维护，询问的时候暴力查即可。

时间复杂度 $O(Qd)$。

# 参考代码

:::info[参考代码]
```cpp
ll n,m,mod;
ll x,y;
vector<ll>G[200010];
ll f[200010][50];
ll a[200010];
ll fa[200010];
ll opt,z;
void Dfs(ll x,ll _fa)
{
    fa[x]=_fa;
    for(auto i:G[x])
        if(i!=_fa)
            Dfs(i,x);
}
void solve()
{
    cin>>n>>mod;
    forl(i,2,n)
        cin>>x>>y,
        G[x].pb(y),
        G[y].pb(x);
    forl(i,1,n)
    {
        cin>>a[i];
        forl(j,0,40)
            f[i][j]=1;
    }
    Dfs(1,0);
    cin>>m;
    forl(_,1,m)
    {
        cin>>opt;
        if(opt==1)
        {
            cin>>x>>y>>z;
            while(x && y>=0)
            {
                if(fa[x] && y)
                    f[x][y]=f[x][y]*z%mod,
                    f[x][y-1]=f[x][y-1]*z%mod;
                else
                    forl(i,0,y)
                        f[x][i]=f[x][i]*z%mod;
                x=fa[x],y--;
            }
        }
        else
        {
            cin>>x;
            ll ans=a[x];
            forl(i,0,40)
            {
                ans=ans*f[x][i]%mod,
                x=fa[x];
                if(!x)
                    break;
            }
            cout<<ans<<endl;
        }
    }
}
```
:::
