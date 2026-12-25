感觉这题出的有点好，来写发题解。

# 题目链接

[P14311 【MX-S8-T4】平衡三元组](https://www.luogu.com.cn/problem/P14311)

# 解题思路

首先将原式子移项，那么题面中条件就等价于 $2B_y \le B_x + B_z$。

那么要满足这个条件，如果我们确定了 $y \in (l,r)$，那么 $x$ 一定为 $A_{l \sim y-1}$ 的最大值，$z$ 一定为 $A_{y+1 \sim r}$ 的最大值。

由于选取了左区间 max 与右区间的 max 覆盖了整个序列，而 $A_y$ 能取到最大值当且仅当这个区间存在至少三个最大值，这种情况下述做法也能够考虑到，因此不作讨论。

我们考虑顷定 $A_x$ 为区间最大值，设 $A_{x+1 \sim r}$ 的区间最大值的下标为 $z$，那么此时 $y \in (x,z)$ 都是合法的。

那么现在我们已经考虑完 $y \in (x,z)$ 的所有情况了，接下来需要考虑 $A_{x+1 \sim r}$ 的区间最大值的下标为 $y$ 的情况。

那么此时我们设 $A_{y+1 \sim r}$ 的最大值的下标为 $a_0=z$，若此时是合法的可以直接统计进答案内。

否则，如果是不合法的怎么办？

我们继续顷定 $z$ 为 $A_{a_0+1 \sim r}$ 的区间最大值，那么这是一个可以递归下去的子问题，递归即可。

考虑这东西递归的层数。

因为对于每一次递归时都需要满足 $A_x + A_z < 2A_y$，而 $y < z$，因此每一次递归 $A_y$ 都会至少减少 $\displaystyle\frac{1}{2}$ 量级，因此递归次数至多为 $\log V$ 次。

总时间复杂度 $O(q \log n \log V)$。

# 参考代码

```cpp
//sunny
ll n,m;
ll a[1000010];
ll opt,x,y,z;
struct SegTree{
    struct node{
        ll l,r,maxn,tag,pos;
    }tree[4000010];
    void pushup(ll x)
    {
        tree[x].maxn=max(tree[x*2].maxn,tree[x*2+1].maxn);
        if(tree[x*2].maxn==tree[x].maxn)
            tree[x].pos=tree[x*2].pos;
        else
            tree[x].pos=tree[x*2+1].pos;
    }
    void pushdown(ll x)
    {
        if(tree[x].tag)
        {
            tree[x*2].tag+=tree[x].tag;
            tree[x*2+1].tag+=tree[x].tag;
            tree[x*2].maxn+=tree[x].tag;
            tree[x*2+1].maxn+=tree[x].tag;
            tree[x].tag=0;
        }
    }
    void build(ll x,ll l,ll r)
    {
        tree[x].l=l,tree[x].r=r,tree[x].tag=0;
        if(l==r)
        {
            tree[x].maxn=a[l];
            tree[x].pos=l;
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
            tree[x].maxn+=y;
            tree[x].tag+=y;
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
    pii query(ll x,ll l,ll r)
    {
        if(l<=tree[x].l && tree[x].r<=r)
            return pii{tree[x].maxn,tree[x].pos};
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2;
        if(r<=Mid)
            return query(x*2,l,r);
        if(Mid<l)
            return query(x*2+1,l,r);
        pii nw1=query(x*2,l,r),nw2=query(x*2+1,l,r);
        ll maxn=max(nw1.x,nw2.x);
        return pii({maxn,nw1.x==maxn?nw1.y:nw2.y});
    }
}T;
ll ans;
//tulpa
void solve1(ll l,ll r,ll ma)//l
{
    if(l>=r)
        return ;
    pii nw=T.query(1,l,r);
    if(nw.y!=r)
        Max(ans,T.query(1,nw.y+1,r).x+ma+nw.x);
    if(nw.y==l)
        return ;
    ll num=T.query(1,l,nw.y-1).x;
    if(nw.x*2<=ma+num)
    {
        Max(ans,nw.x+ma+num);
        return ;
    }
    solve1(l,nw.y-1,ma);
}
void solve2(ll l,ll r,ll ma)//r
{
    if(l>=r)
        return ;
    pii nw=T.query(1,l,r);
    if(nw.y!=l)
        Max(ans,T.query(1,l,nw.y-1).x+ma+nw.x);
    if(nw.y==r)
        return ;
    ll num=T.query(1,nw.y+1,r).x;
    if(nw.x*2<=ma+num)
    {
        Max(ans,nw.x+ma+num);
        return ;
    }
    solve2(nw.y+1,r,ma);
}
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m;
    forl(i,1,n)
        cin>>a[i];
    T.build(1,1,n);
    // return ;
    forl(_,1,m)
    {
        cin>>opt>>x>>y;
        if(opt==1)
        {
            ans=MLM;
            pii now=T.query(1,x,y);
            solve1(x,now.y-1,now.x);
            solve2(now.y+1,y,now.x);
            // return ;
            if(ans!=MLM)
                cout<<ans<<endl;
            else
                atn;
        }
        else
            cin>>z,
            T.upd(1,x,y,z);
    }
}
```
