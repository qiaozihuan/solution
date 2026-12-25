# 题目链接

[P5979 [PA 2014] Druzyny](https://www.luogu.com.cn/problem/P5979)

# 解题思路 & 参考代码

考虑朴素 dp，记 $fl(l,r) = \max_{i=l}^{r} c_i$，$fr(l,r) = \min_{i=l}^{r} d_i$，$g(l,r) = [fl(l,r),fr(l,r)]$，设 $f_i$ 为末尾取到 $i$ 时的答案，则有转移：

$$f_i = 1 + \max_{j=1}^{i-1} [j \in g(j+1,i)] f_j$$

方案数容易做，不赘述。

考虑到合法的 $j$ 不是单调的，于是我们考虑通过分治解决这个状物。

把这些限制给拿出来，发现 $f_i (i \le mid)$ 能转移到 $f_j (j > mid)$ 当且仅当：

- $j - i \in g(i,mid)$
- $j - i \in g(mid+1,j)$

考虑先做掉 $i \in [l,mid]$ 这些点，那么对于一个 $i$ 影响的是右侧 $[\max(mid+1,i+fl(i,mid)),\min(r,i+fr(i,mid))]$ 这个区间，这两个限制可以拆成在左端点插入，右端点删除（即扫描线）状物，那么我们要维护的就是单点改，区间求 $\min$ 的线段树。

查询的时候只需要在线段树查询满足右侧限制的区间即可，时间复杂度 $O(n \log^2 n)$。

:::info[参考代码]
```cpp
ll n;
pii a[1000010];
void upd(pii&x,pii y)
{
    Max(x.x,y.x);
    Min(x.y,y.y);
}
struct node{
    ll x,y;
    node(ll _x=-1e9,ll _y=0){
        x=_x,y=_y;
    }
    friend node operator + (node x,node y)
    {
        if(x.x==y.x)
            return {x.x,(x.y+y.y)%mod};
        if(x.x>y.x)
            return x;
        return y;
    }
}f[1000010];
struct SegTree{
    node tree[2097162];
    void clear(ll n){
        forl(i,1,n)
            tree[i]=node();
    }
    void pushup(ll x){
        tree[x]=tree[x*2]+tree[x*2+1];
    }
    void upd(ll x,ll l,ll r,ll ql,node y)
    {
        if(l==r)
        {
            tree[x]=y;
            return ;
        }
        if(ql<=mid)
            upd(x*2,l,mid,ql,y);
        else
            upd(x*2+1,mid+1,r,ql,y);
        pushup(x);
    }
    node query(ll x,ll l,ll r,ll ql,ll qr)
    {
        if(qr<l || ql>r)
            return node();
        if(ql<=l && r<=qr)
            return tree[x];
        return query(x*2,l,mid,ql,qr)+query(x*2+1,mid+1,r,ql,qr);
    }
}T;
vector<pii>G[1000010];
void Solve(ll l,ll r)
{
    if(l==r)
        return ;
    Solve(l,mid);
    pii nw={1,n};
    forl(i,mid+1,r)
        G[i].clear();
    forr(i,mid,l)
    {
        if(nw.y<nw.x || i+nw.y<=mid)
            break;
        if(i+nw.x<=r)
            G[max(mid+1,i+nw.x)].pb({i,1}),
            G[min(r+1,i+nw.y+1)].pb({i,0});
        upd(nw,a[i]);
    }
    T.clear(4*(mid-l+1));
    nw={1,n};
    ll lim=(mid-l+1);
    forl(i,mid+1,r)
    {
        for(auto j:G[i])
        {
            if(j.y)
                T.upd(1,1,lim,j.x-l+1,f[j.x]);
            else
                T.upd(1,1,lim,j.x-l+1,node());
        }
        upd(nw,a[i]);
        if(nw.y<nw.x || i-nw.y>mid)
            break;
        node now=T.query(1,1,lim,max(l,i-nw.y)-l+1,min(mid,i-nw.x)-l+1);
        now.x++;
        f[i]=f[i]+now;
    }
    Solve(mid+1,r);
}
void solve()
{
    cin>>n;
    forl(i,1,n)
        cin>>a[i].x>>a[i].y;
    f[0]={0,1};
    Solve(0,n);
    if(f[n].x<0)
        cout<<"NIE\n";
    else
        cout<<f[n].x<<' '<<f[n].y<<endl;
}
```
:::
