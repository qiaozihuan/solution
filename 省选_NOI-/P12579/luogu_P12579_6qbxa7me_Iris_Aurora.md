>给定长度为 $n$ 的数组 $a$，你想要还原长度为 $n$ 的 $b$ 数组。
>
>你可以进行任意次以下操作：
>
>选择 $1\le l\le r\le n$，用 $\gcd(a_l,a_{l+1},\cdots ,a_r)$ 的代价获得 $b_l+b_{l+1}+\cdots + b_r$ 的和。
>
>问还原 $b$ 数组的最小代价。
>
>有 $q$ 次修改，每次修改将 $a_i$ 修改为 $x$，求每次修改完后还原 $b$ 数组的最小代价。
>
>$1\le n,q\le 10^5$。

模拟赛 T1，场切了。

其实就是相当于求 $0\sim n$ 的 $\gcd$ 最小生成树。

首先先把 $0,n$ 合并一定是划算的，因为 $(0,n)$ 这条边的代价是整个序列的 $\gcd$。

那我们考虑加入一个点的时候相当于在做什么，我们相当于选择让它和 $0/n$ 相连。

（显然不和 $0/n$ 相连一定是不优的，因为我们可以把这种连法调整到 $0/n$ 使其严格不劣）。

我们令 $pre_i$ 表示 $a_1\sim a_i$ 的 $\gcd$，$suf_i$ 表示 $a_i\sim a_n$ 的 $\gcd$。

于是答案就是：$ans=\displaystyle\gcd(a_1,a_2,\cdots ,a_n)+\sum_{i=1}^{n-1} \min(pre_i,suf_{i+1})$。

我们考虑怎么计算后面这个式子，显然我们有结论，从一个位置出发的前缀/后缀 $\gcd$ 最多只有 $\mathcal{O}(\log n)$ 个，于是我们可以把这 $\log n$ 个断点跑出来，然后做归并排序即可。

因为有修改操作所以要维护一棵线段树，时间复杂度 $\mathcal{O}(n\log^2n)$，跑的飞快。

附上代码：

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(ll i=(a);i<=(b);i++)
#define FR(i,a,b) for(ll i=(a);i>=(b);i--)
#define ll long long
#define ull unsigned long long
#define ld long double
#define PII pair<ll,ll>
using namespace std;
const ll MAXN = 1e5 + 10;

ll n,q;
ll a[MAXN];

struct Dat{
	ll l,r,val;
};

struct Segment_Tree{
	#define ls (x<<1)
	#define rs (x<<1|1)
	struct node{
		ll l,r;
		ll gcd;
	}t[MAXN<<2];
	void pushup(ll x){
		t[x].gcd=__gcd(t[ls].gcd,t[rs].gcd);
	}
	void build(ll x,ll l,ll r){
		t[x].l=l,t[x].r=r;
		if(l==r){
			t[x].gcd=a[l];
			return ;
		}
		ll mid=(l+r)>>1;
		build(ls,l,mid);
		build(rs,mid+1,r);
		pushup(x);
	}
	void update(ll x,ll p,ll k){
		if(t[x].l==t[x].r){
			t[x].gcd=k;
			return ;
		}
		ll mid=(t[x].l+t[x].r)>>1;
		if(p<=mid) update(ls,p,k);
		else update(rs,p,k);
		pushup(x);
	}
	ll find_nxt(ll x,ll l,ll r,ll k){
		if(l>r) return 0;
		if(l<=t[x].l&&t[x].r<=r&&!(t[x].gcd%k)) return 0;
		if(t[x].l==t[x].r) return t[x].l;
		ll mid=(t[x].l+t[x].r)>>1,p=0;
		if(l<=mid) p=find_nxt(ls,l,r,k);
		if(p) return p;
		if(r>mid) p=find_nxt(rs,l,r,k);
		return p;
	}
	ll find_prv(ll x,ll l,ll r,ll k){
		if(l>r) return 0;
		if(l<=t[x].l&&t[x].r<=r&&!(t[x].gcd%k)) return 0;
		if(t[x].l==t[x].r) return t[x].l;
		ll mid=(t[x].l+t[x].r)>>1,p=0;
		if(r>mid) p=find_prv(rs,l,r,k);
		if(p) return p;
		if(l<=mid) p=find_prv(ls,l,r,k);
		return p;
	}
	ll solve(){
		if(n==1) return a[1];
		ll res=t[1].gcd;
		vector<Dat>E1,E2;
		E1.clear(),E2.clear();
		ll l=1,gcd=a[1];
		while(l<=n-1){
			ll r=find_nxt(1,l+1,n-1,gcd);
			r=((!r)?n-1:r-1);
			E1.push_back({l,r,gcd});
			l=r+1;
			if(l<=n-1) gcd=__gcd(gcd,a[l]);
		}
		ll r=n;gcd=a[n];
		while(r>=2){
			ll l=find_prv(1,2,r-1,gcd);
			l=((!l)?2:l+1);
			E2.push_back({l-1,r-1,gcd});
			r=l-1;
			if(r>=2) gcd=__gcd(gcd,a[r]);
		}
		reverse(E2.begin(),E2.end());
		ll p1=0,p2=0;
		while(p1<(ll)E1.size()&&p2<(ll)E2.size()){
			ll l=max(E1[p1].l,E2[p2].l),r=min(E1[p1].r,E2[p2].r),val=min(E1[p1].val,E2[p2].val);
			if(l<=r) res+=(r-l+1)*val;
			if(E1[p1].r<E2[p2].r) p1++;
			else p2++;
		}
		return res;
	}
}T;

signed main(){
	freopen("gcd.in","r",stdin);
	freopen("gcd.out","w",stdout);
	scanf("%lld%lld",&n,&q);
	FL(i,1,n) scanf("%lld",&a[i]);
	T.build(1,1,n);
	printf("%lld\n",T.solve());
	while(q--){
		ll x,y;
		scanf("%lld%lld",&x,&y),a[x]=y;
		T.update(1,x,y);
		printf("%lld\n",T.solve());
	}
} 
```
