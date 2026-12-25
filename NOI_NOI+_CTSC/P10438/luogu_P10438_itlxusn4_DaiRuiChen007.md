[Problem Link](https://www.luogu.com.cn/problem/P10438)

**题目大意**

> 给定无穷长数轴，每次从 $x\to x+1$ 费用为 $a$，$x\to x+d$ 费用为 $b$，$n$ 个区间 $[l,r]$ 不能经过，$q$ 次询问 $0\to x$ 的最短路。
>
> 数据范围：$n,q\le 2\times 10^5$。

**思路分析**

把数轴分为 $n+1$ 给可以经过的区间，并且把不能到达的点删掉。

首先比较 $a\times d$ 和 $b$ 的大小关系。

如果 $a\times d\le b$，那么尽可能少用 $+d$ 操作，很显然我们只会用 $+d$ 操作跨越区间，那么贪心地找最靠前的能跳过来的区间转移即可。

否则我们需要用尽可能多的 $+d$ 操作，用 $f_x$ 表示到达 $x$ 最多用多少次 $+d$，如果 $x-d$ 可达那么 $f_x\gets f_{x-d}+1$。

因此对于连续的可达的一段，$f$ 一定是若干个长度为 $d$ 的区间构成，且每个区间值 $+1$，那么计算 $f$ 只需要二分所在段。

只有在每个区间开头的地方可能产生不同，即第一段的长度不一定 $=d$，只需要维护这一段的长度即可。

对于区间 $[l,r]$，我们二分出第一个 $f_x$ 使得 $\max_{i\le x-d}f_{i}\ge f_{l-d}+1$，前缀 $\max$ 只要找到第一个合法的 $f_i$ 即可。

时间复杂度 $\mathcal O(n\log^2n+q\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=2e5+5;
const ll inf=1.1e18;
struct info { ll l,r; } a[MAXN],b[MAXN];
int n,m,q;
ll A,B,D,f[MAXN],d[MAXN];
int pos(ll x) {
	int l=1,r=m,p=m+1;
	while(l<=r) {
		int mid=(l+r)>>1;
		if(x<=b[mid].r) p=mid,r=mid-1;
		else l=mid+1;
	}
	return p;
}
ll dp(ll x) {
	int p=pos(x);
	if(x<b[p].l) x=b[--p].r;
	return f[p]+(x-b[p].l)/D+((x-b[p].l)%D>=d[p]);
}
signed main() {
	cin>>n>>q>>D>>A>>B;
	for(int i=1;i<=n;++i) cin>>a[i].r>>a[i+1].l,--a[i].r,++a[i+1].l;
	a[1].l=0,a[n+1].r=inf,b[m=1]=a[1];
	for(int i=2,j=1;i<=n+1;++i) {
		while(j<=m&&b[j].r+D<a[i].l) ++j;
		if(j<=m&&b[j].l+D<=a[i].r) b[++m]={max(a[i].l,b[j].l+D),a[i].r},f[m]=f[j]+1;
	}
	b[m+1]={inf,inf};
	if(A*D<=B) {
		for(ll x;q--;) {
			cin>>x; int p=pos(x);
			cout<<(x<b[p].l?-1:A*x+f[p]*(B-A*D))<<"\n";
		}
		return 0;
	}
	f[1]=0,d[1]=D;
	for(int i=2;i<=m;++i) {
		f[i]=dp(b[i].l-D)+1,d[i]=D;
		for(ll l=b[i].l,r=min(b[i].r,b[i].l+D-1);l<=r;) {
			ll mid=(l+r)>>1;
			if(dp(mid-D)>=f[i]) d[i]=mid-b[i].l,r=mid-1;
			else l=mid+1;
		}
	}
	for(ll x;q--;) {
		cin>>x; int p=pos(x);
		cout<<(x<b[p].l?-1:A*x+dp(x)*(B-A*D))<<"\n";
	}
	return 0;
}
```
