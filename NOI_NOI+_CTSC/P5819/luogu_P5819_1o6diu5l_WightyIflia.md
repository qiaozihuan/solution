思路容易想到是线段树维护。

但是题面嘛……至少比[这道](https://www.luogu.com.cn/problem/P17832)好吧。

当然玩过音游倒是不用看太全。

反正就是说：

有一个平面，上面有一些长短不一的平台下滑，需要在平台的左右端点中间点击才能满足人家给的一堆情况，好了（其实我也讲了一坨喵）。

### 思路

本质上是寻找所有横向覆盖点击位置 $x$ 的存活 key 中，到达判定线时间 $t$ 最小的那个。

所以本质是一个二维查询：

- 横向维度：key 的区间 $[a_i, b_i]$ 是否包含 $x$。

- 纵向维度：在这些 key 中取 $t$ 的最小值。

- 还要支持删除（key 被消除和**自动 miss**）。

然后发现 key 覆盖了横向的区间，每次点击是一个点，就是一个区间覆盖单点查询。

而且寻找 key 是找其中 $t$ 最小的一个。

所以不妨将点击位置离散化（顺便去重）之后建线段树。

每个 key 的区间会在树上拆成 $\log N$ 个节点，把 key 塞进这些节点。

这样子每次点击的查询就是 $\log N$ 的了。

每个线段树节点维护一个小根堆，堆里存**被分配到这个节点且仍存活的 key 的 $t$,$id$**。

得到了求覆盖 $x$ 的所有存活 key 中 $t$ 最小者就是求路径上所有节点堆顶的最小值。

然后 key 假如没有被点击直接下滑到 miss 为止的话可以用懒标记标记，每次访问的时候再 `while(!q.empty && !alive[top]) q.pop()`。

好了，上代码。

```cpp
ll ptime(string&s)
{
    bool neg=0;
    ll pos=0;
    if(s[0]=='-')
    {
        neg=1;
        pos=1;
    }
    ll ptsp=0;
    ll dot=-1;
    ll len=s.length();
    for(ll i=pos;i<len;++i)
    {
        if(s[i]=='.')
        {
            dot=i;
            break;
        }
        ptsp=ptsp*10+(s[i]-'0');
    }
    ll fptf=0;
    if(dot!=-1)
    {
        string frac=s.substr(dot+1);
        while(frac.size()<5)
        {
            frac+='0';
        }
        if(frac.size()>5)
        {
            frac=frac.substr(0,5);
        }
        for(char c:frac)
        {
            fptf=fptf*10+(c-'0');
        }
    }
    ll res=ptsp*100000+fptf;
    if(neg)
    {
        return -res;
    }
    return res;
}
struct the_key
{
    ll time;
    ll type;
    ll id;
    ll idx;
    ll T;
    bool operator<(const the_key& other)const
    {
        if(time!=other.time)
        {
            return time<other.time;
        }
        return type<other.type;
    }
};
ll n,m,N;
vector<ll> X;

using P=pair<ll,ll>;
vector<priority_queue<P,vector<P>,greater<P>>> pq;
void insert(ll node,ll l,ll r,ll ql,ll qr,ll tt,ll id)
{
    if(ql<=l&&r<=qr)
    {
        pq[node].push({tt,id});
        return;
    }
    
    ll mid=(l+r)>>1;
    if(ql<=mid)
    {
        insert(node<<1,l,mid,ql,qr,tt,id);
    }
    if(qr>mid)
    {
        insert(node<<1|1,mid+1,r,ql,qr,tt,id);
    }
}

//自分が好きだと思ってしまったのなら、そこに男も女も関係ない。偶然、相手が女の子だっただけよ。
void the_path(ll node,ll l,ll r,ll idx,vector<ll>& path)
{
    path.emplace_back(node);
    if(l==r)
    {
        return;
    }
    ll mid=(l+r)>>1;
    if(idx<=mid)
    {
        the_path(node<<1,l,mid,idx,path);
    }
    else
    {
        the_path(node<<1|1,mid+1,r,idx,path);
    }
}
//如果自己觉得喜欢上了，那就无关对方是男是女。只是偶然，对方恰好是女孩子而已。
void solve()
{
    cin >> n >> m;
    vector<ll> t(n+1),a(n+1),b(n+1);
    for(ll i=1;i<=n;++i)
    {
        string st,sa,sb;
        cin >> st >> sa >> sb;
        t[i]=ptime(st);
        a[i]=ptime(sa);
        b[i]=ptime(sb);
    }
    vector<ll> key_t(m+1),key_x(m+1);
    X.reserve(m);
    for(ll i=1;i<=m;++i)
    {
        string st,sx;
        cin >> st >> sx;
        key_t[i]=ptime(st);
        key_x[i]=ptime(sx);
        X.push_back(key_x[i]);
    }
    sort(X.begin(),X.end());
    X.erase(unique(X.begin(),X.end()),X.end());
    N=X.size();
    vector<char> alive(n+1,1);
    pq.assign(4*N+5,priority_queue<P,vector<P>,greater<P>>());
    for(ll i=1;i<=n;++i)
    {
        ll L=lower_bound(X.begin(),X.end(),a[i])-X.begin();
        ll R=upper_bound(X.begin(),X.end(),b[i])-X.begin()-1;
        if(L<=R)
        {
            insert(1,0,N-1,L,R,t[i],i);
        }
    }
    vector<ll> idkey_x(m+1);
    for(ll i=1;i<=m;++i)
    {
        idkey_x[i]=lower_bound(X.begin(),X.end(),key_x[i])-X.begin();
    }
    vector<the_key> the_keys;
    the_keys.reserve(n+m);
    for(ll i=1;i<=n;++i)
    {
        the_keys.push_back({t[i]+60000,0,i,0,0});
    }
    for(ll i=1;i<=m;++i)
    {
        the_keys.push_back({key_t[i],1,0,idkey_x[i],key_t[i]});
    }
    sort(the_keys.begin(),the_keys.end());
    ll perfect=0,good=0,miss=0,max_combo=0,combo=0;
    for(auto& e:the_keys)
    {
        if(e.type==0)
        {
            ll id=e.id;
            if(alive[id])
            {
                alive[id]=0;
                ++miss;
                combo=0;
            }
        }
        else
        {
            ll idx=e.idx;
            ll T=e.T;
            vector<ll> path;
            path.reserve(20);
            the_path(1,0,N-1,idx,path);
            ll best=INF;
            for(ll node:path)
            {
                auto& q=pq[node];
                while(!q.empty()&&!alive[q.top().second])
                {
                    q.pop();
                }
                if(!q.empty())
                {
                    best=min(best,q.top().first);
                }
            }
            if(best==INF || best>=T+100000)
            {
                continue;
            }
            ll dt=best-T;
            ll type;
            if(dt>=60000)
            {
                type=0;
            }
            else if(dt>=20000)
            {
                type=1;
            }
            else if(dt>-20000)
            {
                type=2;
            }
            else if(dt>-60000)
            {
                type=1;
            }
            else
            {
                type=0;
            }
            
            ll cnt=0;
            for(ll node:path)
            {
                auto& q=pq[node];
                while(!q.empty())
                {
                    auto [tt,id]=q.top();
                    if(!alive[id])
                    {
                        q.pop();
                        continue;
                    }
                    if(tt!=best)
                    {
                        break;
                    }
                    ++cnt;
                    alive[id]=0;
                    q.pop();
                }
            }
            if(!type)
            {
                miss+=cnt;
                combo=0;
            }
            else if(type==1)
            {
                good+=cnt;
                combo+=cnt;
                max_combo=max(max_combo,combo);
            }
            else
            {
                perfect+=cnt;
                combo+=cnt;
                max_combo=max(max_combo,combo);
            }
        }
    }
    cout << perfect << ' ' << good << ' ' << miss << ' ' << max_combo << endl;
}
```
