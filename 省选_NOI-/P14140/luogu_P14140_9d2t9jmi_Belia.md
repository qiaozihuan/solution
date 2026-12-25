一篇搁置已久的题解……~~话说通道怎么还没关啊~~

### 题意：

给定一个长度为 $n$ 的排列 $a$，进行 $q$ 次询问。每次询问区间 $[l, r]$，求在该区间内有多少个位置 $i$ 满足：在子区间 $[l, i]$ 中，比 $a_i$ 小的数的个数小于 $k$。

### 思路：

对于每个位置 $i$，定义 $g(i)$ 为 $[1, i]$ 中比 $a_i$ 小的数的个数。则条件转化为在 $[l, i]$ 中比 $a_i$ 小的数的个数 $f(i, l) = g(i) - h(i, l-1) < k$，其中 $h(i, l-1)$ 表示 $[1, l-1]$ 中比 $a_i$ 小的数的个数。

**树状数组是个好东西**！

对于**离线处理**，我们将询问按左端点排序，同时将每个位置 $i$ 视为事件 $(L_i,i)$。用树状数组维护当前满足 $L_i \leq l$ 的位置，对于每个询问 $[l,r]$，查询树状数组中区间 $[l,r]$ 的和即可。

### 代码
```cpp line-numbers
#include<bits/stdc++.h>
#define ll int//#define ll long long你配拥有吗？
using namespace std;
const int maxn=2e6+5;
ll n,k,q,tot,a[maxn],pos[maxn],f[maxn],L[maxn],tr1[maxn],tr2[maxn],ans[maxn],root[maxn];
struct node
{
    ll lc,rc,cnt;
}tree[maxn*20];
struct Event
{
    ll L,id;
    bool operator<(const Event& e) const
    {
        return L<e.L;
    }
}event[maxn];
struct Query
{
    ll l,r,id;
    bool operator<(const Query& q) const
    {
        return l<q.l;
    }
}qry[maxn];
void update1(ll x,ll v)
{
    for(;x<=n;x+=x&-x)
    tr1[x]+=v;
}
ll query1(ll x)
{
    ll res=0;
    for(;x;x-=x&-x)
    res+=tr1[x];
    return res;
}
ll build(ll l,ll r)
{
    ll rt=++tot,mid=(l+r)>>1;
    tree[rt].cnt=0;
    if(l==r)
	return rt;
    tree[rt].lc=build(l,mid),tree[rt].rc=build(mid+1,r);
    return rt;
}
ll update(ll pre,ll l,ll r,ll pos)
{
    ll rt=++tot,mid=(l+r)>>1;
    tree[rt]=tree[pre],tree[rt].cnt++;
    if(l==r)
	return rt;
    if(pos<=mid)
	tree[rt].lc=update(tree[pre].lc,l,mid,pos);
    else
	tree[rt].rc=update(tree[pre].rc,mid+1,r,pos);
    return rt;
}
ll query(ll rt,ll l,ll r,ll k)
{
    if(l==r)
	return l;
    ll mid=(l+r)>>1,lcnt=tree[tree[rt].lc].cnt;
    if(k<=lcnt)
	return query(tree[rt].lc,l,mid,k);
    else
	return query(tree[rt].rc,mid+1,r,k-lcnt);
}
void update2(ll x,ll v)
{
    for(;x<=n;x+=x&-x)
    tr2[x]+=v;
}
ll query2(ll x)
{
    ll res=0;
    for(;x;x-=x&-x)
    res+=tr2[x];
    return res;
}
int main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);//cincout加速代码
    cin>>n>>k>>q;
    for(ll i=1;i<=n;i++)
    cin>>a[i],pos[a[i]]=i;
    for(ll i=1;i<=n;i++)
    f[i]=query1(a[i]-1),update1(a[i],1);
    root[0]=build(1,n);
    for(ll i=1;i<=n;i++)
    root[i]=update(root[i-1],1,n,pos[i]);
    for(ll i=1;i<=n;i++)
    {
        if(f[i]<k)
        L[i]=1;
        else
        {
            ll X=f[i]-k+1,p=query(root[a[i]-1],1,n,X);
            L[i]=p+1;
        }
        event[i]={L[i],i};
    }
    sort(event+1,event+n+1);
    for(ll i=1;i<=q;i++)
    cin>>qry[i].l>>qry[i].r,qry[i].id=i;
    sort(qry+1,qry+q+1);
    ll j=1;
    for(ll i=1;i<=q;i++)
    {
        while(j<=n&&event[j].L<=qry[i].l)
        update2(event[j].id,1),j++;
        ans[qry[i].id]=query2(qry[i].r)-query2(qry[i].l-1);
    }
    for(ll i=1;i<=q;i++)
    cout<<ans[i]<<"\n";
    return 0;
}
```
