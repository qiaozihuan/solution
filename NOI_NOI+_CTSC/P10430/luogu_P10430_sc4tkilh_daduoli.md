这个题我会做。

先考虑对于一个序列暴力怎么算，显然从后往前扫，对于一个点假设他被而操作操作了 $c_i$ 次，那么显然对于任意 $i<j$ 有 $c_i\le c_j$，对于最后一条鱼，我们记操作多少次 $2$ 操作不是很方便，我们记他的 $2$ 操作省了多少次 $1$ 操作。

显然有 $c_n=d_n=\lfloor\frac {a_n}{d}\rfloor$，至于余数操作掉是容易的。

考虑第 $n-1$ 条鱼，记 $b_i\equiv a_i\pmod d$。

分两种情况：

- $b_{n-1}\le b_n$，这时候 $c_{n-1}=\min(d_{n-1},c_{n})$。

- 否则，$c_{n-1}=\min(d_{n-1},c_n-1)$。

然后我们的答案就是 $\sum\limits_{i=l}^r d_i-c_i$。

进一步，考虑扫描线。

每次维护以 $i$ 为右端点时，$1\sim i$ 中每个点的 $c$ 为多少，不难发现 $c$ 是递减的。

我们考虑 $\min$ 里面的括号取到哪边，对于取到右边的，我们可以考虑把它们连续取右边即 $c_{i+1}$ 的情况，我们把它缩成一个段，这样就是若干个取右边的段，段内差分是固定的。

然后就是直接单调栈，当取到左边的时候就缩起来，缩起来之后，容易发现对于前面那个段是一个区间减的操作，然后我们可以用线段树维护，至于非法的情况就是出现负数。

时间复杂度 $O(n\log n)$。


```
#include<bits/stdc++.h>
#define Yzl unsigned long long
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
#define pi pair<int,int>
typedef long long LL;

using namespace std;

const Yzl Lty=20120712;

const int MAXN=3e5+10;
int n;
LL d,a[MAXN];
vector<pi> e[MAXN];
struct ddl {
	LL tr[MAXN<<2],lb[MAXN<<2];
	void add(int u,int l,int r,LL x) {
		tr[u]+=(LL)(r-l+1)*x;
		lb[u]+=x;
	}
	void psdn(int u,int l,int mid,int r) {
		if(lb[u]) {
			add((u<<1),l,mid,lb[u]);
			add((u<<1|1),mid+1,r,lb[u]);
			lb[u]=0;
		}
	}
	void psup(int u) {
		tr[u]=tr[(u<<1)]+tr[(u<<1|1)];
	}
	void update(int u,int l,int r,int x,int y,LL z) {
		if(l>=x&&r<=y) {
			add(u,l,r,z);
			return ;
		} int mid=(l+r)/2; psdn(u,l,mid,r);
		if(x<=mid) update((u<<1),l,mid,x,y,z);
		if(y>mid) update((u<<1|1),mid+1,r,x,y,z);
		psup(u);
	}
	LL query(int u,int l,int r,int x,int y) {
		if(l>=x&&r<=y) return tr[u];
		int mid=(l+r)/2; psdn(u,l,mid,r); LL res=0;
		if(x<=mid) res+=query((u<<1),l,mid,x,y);
		if(y>mid) res+=query((u<<1|1),mid+1,r,x,y);
		return res;
	}
	LL Que(int u,int l,int r,int x) {
		if(l==r) return tr[u];
		int mid=(l+r)/2; psdn(u,l,mid,r);
		if(x<=mid) return Que((u<<1),l,mid,x);
		return Que((u<<1|1),mid+1,r,x);
	}
}T;
LL ans[MAXN],b[MAXN],s[MAXN],S[MAXN],ind[MAXN];
int l[MAXN],r[MAXN],tot;
bool sf[MAXN];
int main () {
	scanf("%d%lld",&n,&d);
	for(int i=1;i<=n;++i) scanf("%lld",&a[i]);
	int Q; scanf("%d",&Q);
	for(int i=1;i<=Q;++i) {
		int l,r; scanf("%d%d",&l,&r);
		e[r].pb(mp(l,i));
	}
	for(int i=1;i<=n;++i) {
		b[i]=a[i]/d; a[i]%=d; s[i]=s[i-1]; S[i]=S[i-1];
		if(a[i]<a[i-1]) ++s[i],sf[i]=1;
		S[i]+=b[i];
	}
	for(int i=1;i<=n;++i) {
		LL x=b[i];
		while(tot&&ind[tot]+sf[r[tot]+1]>=x) {
			LL ls=ind[tot]+sf[r[tot]+1]-x;
			T.update(1,1,n,l[tot],r[tot],-ls);
			x-=s[r[tot]+1]-s[l[tot]];
			--tot;
		} ind[++tot]=b[i]; l[tot]=r[tot-1]+1; r[tot]=i;
		T.update(1,1,n,i,i,b[i]);
		for(auto t:e[i]) {
			if(T.Que(1,1,n,t.fi)<0) ans[t.se]=-1;
			else ans[t.se]=(S[i]-S[t.fi-1])-T.query(1,1,n,t.fi,i);
		}
	}
	for(int i=1;i<=Q;++i) printf("%lld\n",ans[i]);
	return 0;
}

```
