考虑倍增，进行以下的过程：

- A 往上爬 $2^0$ 步。
- B 往上爬 $2^1$ 步。
- A 往上爬 $2^2$ 步。
- B 往上爬 $2^3$ 步。
- A 往上爬 $2^5$ 步。
- B 往上爬 $2^6$ 步。
- $\dots$。

但是这个题有点卡常，只需要取树的中心再做这个过程即可，可以通过此题。

```cpp
ll n;
ll x,y;
vector<ll>G[1000010];
ll fa[1000010],dep[1000010];
void Dfs(ll x,ll fa)
{
    ::fa[x]=fa;
    for(auto i:G[x])
        if(i!=fa)
            Dfs(i,x);
}
ll Dfs2(ll x,ll fa)
{
    ll maxn=0;
    for(auto i:G[x])
        if(i!=fa)
            Max(maxn,Dfs2(i,x));
    return maxn+1;
}
string s1,s2;
void _init()
{
    forl(i,0,8)
    {
        if(i%2==0)
            forl(j,1,pw(i))
                s1+="1 ";
        else
            forl(j,1,pw(i)-1)
                s1+="0 ";
    }
    s2=" ";
    forl(i,1,8)
    {
        if(i%2==1)
            forl(j,1,pw(i))
                s2+="1 ";
        else
            forl(j,1,pw(i)-1)
                s2+="0 ";
    }
    s1.pop_back();
}
void solve()
{
    _init();
    cin>>n;
    forl(i,2,n)
        cin>>x>>y,
        G[x].pb(y),G[y].pb(x);
    ll rt=0;
    forl(i,0,n-1)
    {
        dep[i]=Dfs2(i,i);
        if(dep[i]<dep[rt])
            rt=i;
    }
    Dfs(rt,rt);
    cout<<s1.size()<<endl;
    forl(i,0,n-1)
    {
        ll now=i;
        for(auto j:s1)
        {
            if(j=='1')
                now=fa[now];
            cout<<now<<" ";
        }
        cout<<endl;
    }
    forl(i,0,n-1)
    {
        ll now=i;
        for(auto j:s2)
        {
            if(j=='1')
                now=fa[now];
            cout<<now<<" ";
        }
        cout<<endl;
    }
}
```
