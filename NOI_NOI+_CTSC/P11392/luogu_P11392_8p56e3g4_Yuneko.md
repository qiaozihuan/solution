# 题目链接

[P11392 - [JOI Open 2019] 三级跳 / Triple Jump](https://www.luogu.com.cn/problem/P11392)

# 解题思路 & 参考代码

首先我们考虑什么样的 $(a,b,c)$ 是更优的，容易发现肯定需要满足 $\min(A_a,A_b) \ge \max_{i=a+1}^{b-1}A_i$，不然可以将 $A_b$ 调整到最大的 $A_i$，一定不劣。

我们称符合以上要求的点对的 $(a,b)$ 为支配点对，考虑支配点对的量级，不妨设 $A_a \le A_b$，那么此时 $b$ 需要为第一个满足 $A_{a+1 \sim n}$ 的下标。$A_a \ge A_b$ 同理，因此，支配点对数量是 $O(n)$ 量级的。

那么我们可以先把所有的支配点对 $(a,b)$ 都预处理出来，然后扫描线，容易使用数据结构做到 $O(q \log n)$ 的复杂度。

:::info[参考代码]
```cpp
ll n,q;
ll l,r,x,y,z,opt;
ll a[500010];
ll st[500010],top;
vector<pii>qry[500010];
vector<ll>v[500010];
ll ans[500010];
struct SegTree{
    struct node{
        ll l,r,maxn,ans,tag;
    }tree[2000010];
    void pushup(ll x){
        tree[x].maxn=max(tree[x*2].maxn,tree[x*2+1].maxn),
        tree[x].ans=max(tree[x*2].ans,tree[x*2+1].ans);
    }
    void pushdown(ll x)
    {
        Max(tree[x*2].ans,tree[x*2].maxn+tree[x].tag);
        Max(tree[x*2+1].ans,tree[x*2+1].maxn+tree[x].tag);
        Max(tree[x*2].tag,tree[x].tag);
        Max(tree[x*2+1].tag,tree[x].tag);
    }
    void build(ll x,ll l,ll r)
    {
        tree[x].l=l,tree[x].r=r;
        if(l==r)
        {
            tree[x].ans=tree[x].maxn=a[l];
            tree[x].tag=0;
            return ;
        }
        build(x*2,l,mid);
        build(x*2+1,mid+1,r);
        pushup(x);
    }
    void upd(ll x,ll l,ll r,ll y)
    {
        if(l<=tree[x].l && tree[x].r<=r)
        {
            Max(tree[x].tag,y);
            Max(tree[x].ans,tree[x].maxn+y);
            return ;
        }
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2;
        if(l<=Mid)
            upd(x*2,l,r,y);
        if(Mid<r)
            upd(x*2+1,l,r,y);
        pushup(x);
    }
    ll query(ll x,ll l,ll r)
    {
        if(l<=tree[x].l && tree[x].r<=r)
            return tree[x].ans;
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2;
        ll maxn=MLM;
        if(l<=Mid)
            Max(maxn,query(x*2,l,r));
        if(Mid<r)
            Max(maxn,query(x*2+1,l,r));
        return maxn;
    }
}T;
//tulpa
void _clear(){}
void solve()
{
    _clear();
    cin>>n;
    forl(i,1,n)
        cin>>a[i];
    T.build(1,1,n);
    cin>>q;
    forl(i,1,q)
        cin>>l>>r,
        qry[l].pb({r,i});
    forl(i,1,n) //a>=b last
    {
        while(top && a[st[top]]<a[i])
            top--;
        if(top)
            v[st[top]].pb(i);
        st[++top]=i;
    }
    top=0;
    forr(i,n,1) //a<=b first
    {
        while(top && a[i]>a[st[top]])
            top--;
        if(top)
            v[i].pb(st[top]);
        st[++top]=i;
    }
    forr(i,n,1)
    {
        for(auto j:v[i])
            if(j*2-i<=n) //i+(j-i)*2=j*2-i
                T.upd(1,j*2-i,n,a[i]+a[j]);
        for(auto j:qry[i])
            Max(ans[j.y],T.query(1,i,j.x));
    }
    forl(i,1,q)
        cout<<ans[i]<<endl;
}
```
:::
