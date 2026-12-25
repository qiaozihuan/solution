这个题还是太牛了。

先不考虑环，而是考虑图是一条链的情况。下面链的长度指结点数。

先假设起点在端点。

- 如果链长为奇数，后手有策略：先手在链的端点只能走到下一个点，不论上一个边权改成多少，后手直接再走到下一个点，并将边权减至 $0$。这样会变成更短的一条奇数长度链，直到长度为 $1$，因此后手必胜。
- 否则，先手直接走一步，并将边权减至 $0$，转化成奇数长度的情况，先手必胜。

如果起点不在端点，那也有类似的讨论。

- 如果长度为偶数，那么起点两侧长度奇偶性不同，先手一定有办法转化成奇数长度且在端点的情况（朝奇数一侧走并将边权减至 $0$）即可。因此先手一定必胜。
- 否则，若起点距离链的端点距离为奇数，那么先手可以直接转化为奇数长度且在端点，先手必胜。若距离为偶数，则先手一定会走到距离为奇数的点，后手可以直接转化，因此后手必胜。

通过这个容易看出：设链的长度为 $n$，则使得先手必胜的起点数为 $\begin{cases}n&n\equiv0\pmod2\\\lfloor\frac n2\rfloor&n\equiv1\pmod2\end{cases}$。

那么如果区间内有 $0$，就直接能做了，将其拆成若干条链即可。如果区间内没有 $0$ 呢？

如果环长是奇数，那么先手随便动一下，并将边权减至 $0$，那么就变成奇数长度的链了，先手一定必胜。

如果环长是偶数，那么一定不能将边权减至 $0$。本来是边权不能小于 $0$，现在是不能小于 $1$，那么相当于所有边权减去 $1$。重复这个过程直到区间内有 $0$，就相当于断开区间内边权最小的边，拆成若干条链即可。

实现可以写线段树，维护区间长度，左侧没被拆开的链的点数，右侧没被拆开的链的点数，区间答案，区间最小值即可。为了方便可以先不要将区间最左边的链和最右边的链合并，查询出值再合并即可。

复杂度是大常数的 $O(m+q\log m)$，轻松通过。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ui unsigned int
#define i128 __int128_t
#define u128 __uint128_t
#define i16 short
#define u16 unsigned i16
#define fi first
#define se second
#define pii pair<int,int>
#define lowbit(x) ((x)&(-(x)))
#ifdef int
#define i32 signed
#define u32 unsigned
#define inf (int)(1e18)
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#else
#define ll long long
#define ull unsigned ll
#define inf (int)(1e9)
#define infl (int)(1e18)
#define popc(x) __builtin_popcount(x)
#define ctz(x) __builtin_ctz(x)
#define clz(x) __builtin_clz(x)
#define popcl(x) __builtin_popcountll(x)
#define ctzl(x) __builtin_ctzll(x)
#define clzl(x) __builtin_clzll(x)
#define pll pair<ll,ll>
#endif
#define push emplace
#define pb emplace_back
#define pf emplace_front
#define ppb pop_back
#define ppf pop_front
#define fileio(s) freopen(s".in","r",stdin);freopen(s".out","w",stdout)
const int N=1e6+10,mod=1e9+7;
struct sgt
{
	struct node
	{
		int len,llen,rlen,sum,mn;
	}tr[N<<2];
	friend node operator+(node x,node y)
	{
		if(x.mn>y.mn) x.llen=x.rlen=x.len+1,x.sum=(x.llen%2==0?x.llen:x.llen/2),x.mn=y.mn;
		if(y.mn>x.mn) y.llen=y.rlen=y.len+1,y.sum=(y.llen%2==0?y.llen:y.llen/2),y.mn=x.mn;
		node z;
		z.len=x.len+y.len;
		z.llen=x.llen+(x.llen==x.len+1?y.llen-1:0ll);
		z.rlen=y.rlen+(y.rlen==y.len+1?x.rlen-1:0ll);
		z.mn=x.mn;
		z.sum=x.sum+y.sum;
		z.sum-=(x.rlen%2==0?x.rlen:x.rlen/2)+(y.llen%2==0?y.llen:y.llen/2);
		z.sum+=((x.rlen+y.llen-1)%2==0?(x.rlen+y.llen-1):(x.rlen+y.llen-1)/2);
		return z;
	}
	void build(int u,int l,int r,int* a)
	{
		if(l==r){tr[u].len=tr[u].llen=tr[u].rlen=1;tr[u].sum=0;tr[u].mn=a[l];return;}
		int mid=l+r>>1;
		build(u*2,l,mid,a);
		build(u*2+1,mid+1,r,a);
		tr[u]=tr[u*2]+tr[u*2+1];
	}
	void modify(int u,int l,int r,int p,int x)
	{
		if(l==r){tr[u].mn=x;return;}
		int mid=l+r>>1;
		if(p<=mid) modify(u*2,l,mid,p,x);
		else modify(u*2+1,mid+1,r,p,x);
		tr[u]=tr[u*2]+tr[u*2+1];
	}
	node query(int u,int l,int r,int L,int R)
	{
		if(L<=l&&r<=R) return tr[u];
		int mid=l+r>>1;
		if(R<=mid) return query(u*2,l,mid,L,R);
		if(L>mid) return query(u*2+1,mid+1,r,L,R);
		return query(u*2,l,mid,L,R)+query(u*2+1,mid+1,r,L,R);
	}
}tr;
int a[N];
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,q;
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	tr.build(1,1,n,a);
	while(q--)
	{
		int op,l,r;
		cin>>op>>l>>r;
		if(op==1){tr.modify(1,1,n,l,r);continue;}
		auto nd=tr.query(1,1,n,l,r);
		if((r-l+1)%2!=0&&nd.mn!=0){cout<<r-l+1<<'\n';continue;}
		nd.sum-=(nd.llen%2==0?nd.llen:nd.llen/2);
		nd.sum-=(nd.rlen%2==0?nd.rlen:nd.rlen/2);
		nd.sum+=((nd.llen+nd.rlen-1)%2==0?(nd.llen+nd.rlen-1):(nd.llen+nd.rlen-1)/2);
		cout<<nd.sum<<'\n';
	}
	return 0;
}
```
:::
