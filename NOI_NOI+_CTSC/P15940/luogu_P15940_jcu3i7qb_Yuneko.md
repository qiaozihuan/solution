只需要知道所有禁区的 $x,y$ 两维最小值，最大值即可得出答案，考虑先将操作离散化后扫描线，由于 $\min,\max$ 一定单调，因此可以直接使用线段树和 set 来维护答案，时间复杂度 $O(n \log n)$。

```cpp
struct SegTree{
    struct node{
        ll l,r,maxn,tag;
    }tree[400010*4];
    void pushup(ll x){
        tree[x].maxn=max(tree[x*2].maxn,tree[x*2+1].maxn);
    }
    void pushdown(ll x)
    {
        if(tree[x].tag)
            tree[x*2].tag+=tree[x].tag,
            tree[x*2+1].tag+=tree[x].tag,
            tree[x*2].maxn+=tree[x].tag,
            tree[x*2+1].maxn+=tree[x].tag,
            tree[x].tag=0;
    }
    void build(ll x,ll l,ll r)
    {
        tree[x].l=l,tree[x].r=r;
        tree[x].maxn=tree[x].tag=0;
        if(l==r)
            return ;
        build(x*2,l,mid);
        build(x*2+1,mid+1,r);
    }
    void upd(ll x,ll l,ll r,ll y)
    {
        if(l<=tree[x].l && tree[x].r<=r)
        {
            tree[x].tag+=y,tree[x].maxn+=y;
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
}T;
ll h,w,n,m;
ll u[400010],d[400010],l[400010],r[400010];
ll ans[4][400010],c[400010],nw[400010];
ll A[400010],B[400010];
ll x[400010],y[400010];
set<ll>st;
vector<ll>v1[400010],v2[400010];
void Solve(ll opt)
{
    st.clear();
    ll k1=0,k2=0;
    forl(i,1,n)
        A[++k1]=u[i],A[++k1]=d[i],
        B[++k2]=l[i],B[++k2]=r[i],
        nw[i]=0;
    sort(A+1,A+1+k1),sort(B+1,B+1+k2);
    k1=unique(A+1,A+1+k1)-A-1,k2=unique(B+1,B+1+k2)-B-1;
    T.build(1,1,k2);
    forl(i,1,n)
    {
        ll X=lower_bound(A+1,A+1+k1,u[i])-A,Y=lower_bound(A+1,A+1+k1,d[i])-A;
        v1[X].pb(i),v2[Y].pb(i);
        x[i]=lower_bound(B+1,B+1+k2,l[i])-B,y[i]=lower_bound(B+1,B+1+k2,r[i])-B;
    }
    ll now=n;
    forl(i,1,k1)
    {
        for(auto j:v1[i])
            if(j<=now)
                T.upd(1,x[j],y[j],c[j]),
                st.insert(j);
        while(T.tree[1].maxn>=m)
        {
            auto it=prev(st.end());
            ll id=*it;
            T.upd(1,x[id],y[id],-c[id]);
            forr(j,now,id)
                nw[j]=A[i];
            now=id-1;
            st.erase(it);
        }
        for(auto j:v2[i])
            if(j<=now)
                T.upd(1,x[j],y[j],-c[j]),
                st.erase(j);
        v1[i].clear(),v2[i].clear();
    }
    forl(i,1,n)
        ans[opt][i]=nw[i];
}
void solve()
{
    cin>>h>>w>>n>>m;
    forl(i,1,n)
        cin>>u[i]>>d[i]>>l[i]>>r[i]>>c[i];
    Solve(0);
    forl(i,1,n)
        u[i]=h-u[i]+1,
        d[i]=h-d[i]+1,
        swap(u[i],d[i]);
    Solve(1);
    forl(i,1,n)
        swap(u[i],d[i]),
        u[i]=h-u[i]+1,
        d[i]=h-d[i]+1,
        swap(u[i],l[i]),
        swap(d[i],r[i]);
    Solve(2);
    forl(i,1,n)
        u[i]=w-u[i]+1,
        d[i]=w-d[i]+1,
        swap(u[i],d[i]);
    Solve(3);
    forl(i,1,n)
    {
        if(ans[0][i]==0)
            cout<<0<<endl;
        else
            cout<<(h-ans[0][i]-ans[1][i]+2)*(w-ans[2][i]-ans[3][i]+2)<<endl;
    }
}
```
