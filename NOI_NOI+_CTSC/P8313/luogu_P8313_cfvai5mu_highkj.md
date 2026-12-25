# 思路
此题有两个必要性质。

- 对于一个区间 $l\sim r$ 如果它的众数为 $a_k$ 且满足条件，那么无论如何将区间分割成 $l\sim x$ 与 $x+1\sim r$ 都一定满足 $a_k$ 至少是其中一个区间的众数且也满足条件，这个很好证明。
- 本题最重要的性质，如果一个区间已经固定了一个端点那么可能会出现的满足条件的区间众数 $a_i$ 最多有 $\log(n)$ 个，因为如果要满足条件必须保证其出现的次数**严格大于**区间长度的一半。

那么对于这道题就可以考虑分治了，我们只需要考虑对于 $l\sim r$ 跨过了 $mid$ 的区间数量，那么我们可以将其看成 $l\sim mid$ 与 $mid+1\sim r$ 两个区间拼起来，又根据上述结论可以发现可能的区间众数数量最多有 $\log(n)$ 个然后只需要按照暴力做法统计一遍答案即可，用桶计数可以做到 $O(n\times \log(n)^2)$。
# 代码
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define ll long long
#define in(x) scanf("%d",&x)
#define fire signed
#define il inline
il void print(int x) {
	if(x<0) putchar('-'),x=-x;
	if(x>=10) print(x/10);
	putchar(x%10+'0');
}
int T=1;
int n;
const int N=5e5+10;
int tr[N*2],m;
int lowbit(int x) {
	return x&-x;
}
void add(int x,int k) {
	x+=n;
	for(;x<=n*2;x+=lowbit(x)) tr[x]+=k;
} 
int Ans(int x) {
	int res=false;
	x+=n;
	for(;x;x-=lowbit(x)) res+=tr[x];
	return res;
}
int b[N],a[N],sum[N];
int vis[N],cnt[N];
ll res;
void solve(int l,int r) {
	if(l==r) {
		res++;
		return ;
	}
	if(l>r) return ;
	int mid=l+r>>1;
	solve(l,mid);
	solve(mid+1,r);
	vector<int>v;
	rep1(i,mid,l) {
		cnt[a[i]]++;
		if(cnt[a[i]]*2>(mid-i+1)&&!vis[a[i]]) {
			v.pb(a[i]);
			vis[a[i]]=1;
		}
	}
	rep(i,l,mid) cnt[a[i]]--; 
	rep(i,mid+1,r) {
		cnt[a[i]]++;
		if(cnt[a[i]]*2>(i-mid)&&!vis[a[i]]) {
			vis[a[i]]=1;
			v.pb(a[i]);
		}
	}
	rep(i,mid+1,r) cnt[a[i]]--;
	for(auto to:v) vis[to]=false;
	for(auto x:v) {
		add(0,1);
		sum[l-1]=false;
		rep(i,l,mid) {
			sum[i]=sum[i-1]-1;
			if(a[i]==x) sum[i]+=2;
			if(i!=mid) add(sum[i],1);
		}
		rep(i,mid+1,r) {
			sum[i]=sum[i-1]-1;
			if(a[i]==x) sum[i]+=2;
			res+=0ll+Ans(sum[i]-1);
		}
		add(0,-1);
		rep(i,l,mid-1) add(sum[i],-1);
	}
}
int ty;
void solve() {
	in(n);
	rep(i,1,n) in(a[i]),b[i]=a[i];
	sort(b+1,b+1+n);
	m=unique(b+1,b+1+n)-b-1;
	rep(i,1,n) a[i]=lower_bound(b+1,b+1+m,a[i])-b;
	solve(1,n);
	printf("%lld\n",res);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
