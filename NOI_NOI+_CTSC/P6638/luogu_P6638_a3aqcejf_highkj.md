# 前言
某个大佬之前做过这道题竟然推不出来柿子了，至于他是谁我只能说他还是太强了。
# 思路
首先通过观察可以发现答案可以为 $1\sim r$ 与 $1\sim l-1$ 的答案相减而求 $1\sim x$ 的答案的柿子为 $\sum \lfloor (x-a_i)\div k\rfloor$ 然后我们继续拆柿子可以发现答案为 $\frac{1}{k}\sum (x-a_i)-(x-a_i)\bmod k$ 所以我们发现前一个可以用前缀和处理然后后一个为 $\sum (x\bmod k-a_i\bmod k+k)\bmod k$ 我们发现只有 $x\bmod k<a_i\bmod k$ 时需要加 $k$ 所以我们只需要求出有多少个数大于 $x\bmod k$ 即可，直接主席树（注意上述的 $a_i$ 都要小于等于 $x$，所以需要先将 $a_i$ 排序然后在查询时二分）。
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
#define int long long
#define fire signed
#define il inline
const int bufsize = 230005;
char buf[bufsize], *f1, *f2;
#define getchar() (f1 == f2 && (f2 = buf + fread(f1 = buf, 1, bufsize, stdin)) == buf? EOF: *f1++)
il void in(int &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
int tp;
int n,m,k;
int mod;
const int N=1e5+10,M=1e9+10;
int a[N];
struct node{
	int l,r,cnt;
}tr[N<<5];
int rt[N],idx;
il void up(int x) {
	tr[x].cnt=tr[tr[x].l].cnt+tr[tr[x].r].cnt;
}
il int modify(int u,int l,int r,int k) {
	int p=++idx;
	tr[p]=tr[u];
	if(l==r) {
		tr[p].cnt++;
		return p;
	}
	int mid=l+r>>1;
	if(mid>=k) tr[p].l=modify(tr[p].l,l,mid,k);
	else tr[p].r=modify(tr[p].r,mid+1,r,k);
	up(p);
	return p;
}
il int Ans(int u,int l,int r,int k) {
	if(l==r) return tr[u].cnt;
	int mid=l+r>>1;
	if(mid>=k) return Ans(tr[u].l,l,mid,k);
	return tr[tr[u].l].cnt+Ans(tr[u].r,mid+1,r,k);
}
int sum[N],sum1[N];
il int get(int x) {
	if(x<a[1]+k) return false;
	int id=(lower_bound(a+1,a+1+n,x)-a)-1;
	int now=x*id-sum[id];
	int yu=x%k;
	now-=yu*id;
	now+=sum1[id];
	now-=k*(id-Ans(rt[id],0,k,yu));
	return now/k;
}
il void solve() {
	in(tp);
	in(n),in(m),in(k);
	if(tp) in(mod);
	rep(i,1,n) in(a[i]);
	sort(a+1,a+1+n);
	rep(i,1,n) {
		sum[i]=sum[i-1]+a[i];
		sum1[i]=sum1[i-1]+(a[i]%k);
		rt[i]=rt[i-1];
		rt[i]=modify(rt[i],0,k,a[i]%k);
	}
	int lst=false,cc=0;
	while(m--) {
		int l,r;
		cc++;
		in(l),in(r);
		if(tp&&cc!=1) {
			l=(l+lst-1)%mod+1,r=(r+lst-1)%mod+1;
			if(l>r) swap(l,r);
		}
		lst=get(r)-get(l-1);
		printf("%lld\n",lst);
	}
}
fire main() {
	while(T--) solve();
	return false;
}
```
