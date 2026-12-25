考虑设置一个阈值 $B$，对度数 $\ge B$ 的节点操作两次（若有多个相同的节点只操作一次），然后依次操作 $B-1$ 个叶子结点，枚举得到最优的 $B$ 即可。

下面我们来证明这个东西是对的，容易发现一个能让我们取满的 $S = \{1,2,3,\dots,B-1,B,B+2,B+4,\dots,B+2k\}$，那么我们需要保证 $\displaystyle\frac{B(B+1)}{2} + Bk + k^2 \le n - 2$。

稍微推一下式子可以得到 $k$ 的取值范围：

$$
\displaystyle\frac{B(B+1)}{2} + Bk + k^2 \le n - 2\\

\displaystyle\frac{B(B+1)}{2} + Bk + k^2 - n + 2 \le 0\\

k \le \frac{\sqrt{4n - B^2 - 2B - 8} - B}{2}
$$

于是最大操作次数为 $2k + B \le {\sqrt{4n - B^2 - 2B - 8}} \le 2 \sqrt{n}$，证毕。

:::info[参考代码]
```cpp
ll n,m;
ll x,y;
ll d[1000010];
ll vis[1000010];
ll suf[1000010];
vector<ll>G[1000010];
vector<ll>v[1000010];
vector<ll>ans;
void solve()
{
    ans.clear();
    cin>>n>>m;
    forl(i,1,n)
        d[i]=0,
        vis[i]=0,
        v[i].clear(),
        G[i].clear();
    forl(i,2,n)
        cin>>x>>y,
        G[x].pb(y),
        G[y].pb(x),
        d[x]++,d[y]++;
    forl(i,1,n)
        vis[d[i]]=1,
        v[d[i]].pb(i);
    ll B=0;
    ll lim=ceil(2*sqrt(n));
    ll minn=LM;
    suf[n+1]=0;
    forr(i,n,1)
        suf[i]=suf[i+1]+vis[i]*2;
    forl(i,1,n)
        if(Min(minn,suf[i]+(i-1)))
            B=i;
    forl(i,B,n)
        if(vis[i])
            ans.pb(v[i][0]),
            ans.pb(v[i][0]);
    forl(i,1,n)
        if(d[i]==1)
        {
            ans.pb(i);
            B--;
            if(B==1)
                break;
        }
    cout<<ans.size()<<endl;
    for(auto i:ans)
        cout<<i<<' ';
    cout<<endl;
}
```
:::
