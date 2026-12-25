事先判断：用差分数组检查每个点是否被覆盖两次以上，没有则一定无解。

用 $l\to r+1$ 的实边代表线段。

由于这是一个环，所以要将其改为长度为 $2n$ 的链方便表示。

（即当 $l>r$ 时，建边变为 $l\to r+n+1$）

当一个点被覆盖次数超过两次的时候（别问为什么不是两次，后面会讲），向回一个建反向虚边。

原因是因为其中一个边用于进行另外一种染色，剩下有的边还大于一条的时候，需要考虑向回退的覆盖。

举例：

```
线段：

1 4
3 6
1 6
```

线段 $[1,6]$ 用于另一种染色，这个时候需要向回建边保证线段连接。

如此就可以发现，对于 $\exists\ i \in [1,n],i\to i+n$ 可达，则可以进行第一次染色。

对于每一个点，假如第一次染色拿走了一条线段，那么一定可以被另一个线段覆盖。

而假如拿走了两条线段，那么一定发生了线段重合，用到了反向虚边！所以这就是之前要求建立反向边要求至少三条线的原因！

因此当判断第一次染色有解时，第二次染色也就必定有解。

最好输出答案时尽可能精简第一次染色的路径，给第二次染色留线段。

```cpp
void solve()
{
    ll n,m;
    cin >> n >> m;
    //判断无解
    vector<ll> dfgcs(n+2);
    //建边
    vector<vector<pair<ll,ll>>> es((n<<1)+1);
    vector<ll> l(m+1);
    vector<ll> r(m+1);
    for(ll i=1;i<=m;++i)
    {
        cin >> l[i] >> r[i];
        //因为是环，所以特殊性判断
        if(l[i]<=r[i])
        {
            es[l[i]].emplace_back(make_pair(r[i]+1,i));
            dfgcs[l[i]]++;
            dfgcs[r[i]+1]--;
        }
        else
        {
            es[l[i]].emplace_back(make_pair(r[i]+n+1,i));
            dfgcs[1]++;
            dfgcs[r[i]+1]--;
            dfgcs[l[i]]++;
        }
    }
    for(ll i=1;i<=n;++i)
    {
        dfgcs[i]+=dfgcs[i-1];
        if(dfgcs[i]<2)
        {
            cout << "impossible";
            return ;
        }
        else if(dfgcs[i]>2)
        {
            //建立反向边
            es[i+1].emplace_back(make_pair(i,0));
            if(i!=n) es[i+n+1].emplace_back(make_pair(i+n,0));
        }
    }
        vector<bool> vis((n<<1)+1);
    for(ll i=1;i<=n;++i)
    {
        ll s=i;
        ll t=i+n;
        bool ok=dfs(s,t,es,vis);
        if(ok)
        {
            ll seg=r[path.front()];
            deque<ll> endp;
            endp.push_back(path.front());

            for(ll p=0;p<path.size();++p)
            {
                if(p!=path.size()-1 && l[path[p+1]]<=seg) continue;
                endp.push_back(path[p]);
                seg=r[path[p]];
            }
            seg-=n;
            //剔除冗余
            while(endp.size()>1 && l[endp[1]]<=seg) endp.pop_front();
            vector<ll> ans(m+1);
            while(!endp.empty())
            {
                ll t=endp.front();
                endp.pop_front();
                ans[t]=1;
            }
            for(ll i=1;i<=m;++i) cout << ans[i];
            return ;
        }
        path.clear();
    }
    cout << "impossible";
}
```
