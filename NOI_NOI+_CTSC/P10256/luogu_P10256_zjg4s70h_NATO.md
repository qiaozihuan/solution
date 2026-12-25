为什么题解全在树上做 DDP 啊，真是好奇怪啊！

相当于是给了你一条 $1\sim n$ 的链，然后每个 $i$ 向 $e_i(e_i\le i)$ 连边。若当前在 $i$，每次 $p_i$ 概率从 $i$ 走向 $i+1$，否则走向 $e_i$，问从 $1$ 到 $n$ 的期望步数，要求支持快速对 $p$ 单点修改。

不过它的 $e_i$ 用一种很奇怪的方式给出的，观察后，实际上是保证了这样的性质：

把 $[e_i,i]$ 视作一个区间，任意两个区间要么相离要么包含。

所以实际上你链上每条边贡献独立！把它们的期望次数加起来即可。

考虑只有 $j\in[e_i,i]$ 的 $i$ 对 $j$ 这条边有贡献，也就是期望次数乘以 $\frac{1}{p_i}$（跳到 $e_i$ 后又要经过 $j$），实际上就是 $n$ 个区间乘法操作，全局求和，对某个区间乘法修改，直接上线段树即可。

时间复杂度 $O(n\log n)$，题解区鉴定为一个抄一个导致的。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MOD=1000000007;
ll mol(ll x)
{
	return x>=MOD?x-MOD:x;
}
ll n,m,k;
struct px
{
	ll l,r;
	bool operator<(const px&b)const
	{
		return l<b.l;
	}
}a[100005];
ll p[100005];
ll qpow(ll a,ll b)
{
	ll res=1;
	while(b)
	{
		if(b&1)res=res*a%MOD;
		a=a*a%MOD;
		b>>=1;
	}
	return res;
}
ll dp[100005];
ll xl[100005];
ll tr[400005];
#define ls(id) id*2
#define rs(id) id*2+1
void pushdown(ll id)
{
	if(tr[id])tr[ls(id)]=tr[rs(id)]=tr[id];
	tr[id]=0;
}
void update(ll id,ll l,ll r,ll ml,ll mr)
{
	if(ml<=l&&r<=mr)
	{
		tr[id]=ml;return;
	}
	pushdown(id);
	ll mid=l+r>>1;
	if(ml<=mid)update(ls(id),l,mid,ml,mr);
	if(mr>mid)update(rs(id),1+mid,r,ml,mr);
}
void get_val(ll id,ll l,ll r)
{
	if(l==r)
	{
		xl[l]=tr[id];
		return;
	}
	pushdown(id);
	ll mid=l+r>>1;
	get_val(ls(id),l,mid);
	get_val(rs(id),1+mid,r);
}
struct tree
{
	struct tre
	{
		ll sum,mul;
		tre()
		{
			mul=1;sum=0;
		}
	}tr[400005];
	void pushup(ll id)
	{
		tr[id].sum=mol(tr[ls(id)].sum+tr[rs(id)].sum)*tr[id].mul%MOD;
	}
	void build(ll id,ll l,ll r)
	{
		if(l==r)
		{
			tr[id].sum=1;return;
		}
		ll mid=l+r>>1;
		build(ls(id),l,mid);
		build(rs(id),1+mid,r);
		pushup(id);
	}
	void update(ll id,ll l,ll r,ll ml,ll mr,ll val)
	{
		if(ml<=l&&r<=mr)
		{
			tr[id].sum=tr[id].sum*val%MOD;
			tr[id].mul=tr[id].mul*val%MOD;
			return;
		}
		ll mid=l+r>>1;
		if(ml<=mid)update(ls(id),l,mid,ml,mr,val);
		if(mr>mid)update(rs(id),1+mid,r,ml,mr,val);
		pushup(id);
	}
}s;
int main()
{
//	freopen("ayu.in","r",stdin);
//	freopen("ayu.out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	ll av,b;
	for(ll i=0;i<n;++i)cin>>av>>b,p[i]=b*qpow(av,MOD-2)%MOD;
	for(ll i=1;i<=m;++i)cin>>a[i].l>>a[i].r,--a[i].r;
	sort(a+1,a+1+m);
	for(ll i=1;i<=m;++i)
	update(1,0,n-1,a[i].l,a[i].r);
	get_val(1,0,n-1);
	s.build(1,0,n-1);
	for(ll i=0;i<n;++i)s.update(1,0,n-1,xl[i],i,p[i]);
//	cout<<s.tr[1].sum<<'\n';
	while(k--)
	{
		ll opt,x,a,b;
		cin>>opt;
		if(opt==1)
		{
			cin>>x>>a>>b;
			--x;
			s.update(1,0,n-1,xl[x],x,qpow(p[x],MOD-2));
			s.update(1,0,n-1,xl[x],x,p[x]=b*qpow(a,MOD-2)%MOD);
		}
		else
		cout<<s.tr[1].sum<<'\n';
	 } 
}
```
