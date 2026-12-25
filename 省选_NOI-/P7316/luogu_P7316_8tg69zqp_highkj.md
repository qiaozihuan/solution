# 前言
卡空间的\*\*题。
# 思路
可以发现每一次是将一段区间赋值为 $0$ 可以想到珂朵莉树，首先我们可以想到一个 trick 就是答案为 $\sum k-lst_{i,j}$ 所以我们便可以省去整体加一的操作，每一只需要将 $l\sim r$ 区间赋值为当前的时间即可，我们考虑开 $n$ 棵珂朵莉树来维护每一行的值，可是我们发现这样会 MLE 一个点，所以考虑优化。我们可以将修改离线然后对于每一行去枚举每一次操作然后算出区间的大小再进行修改即可，这样我们只用开一棵珂朵莉树即可。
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
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
const int bufsize = 230005;
char buf[bufsize], *f1, *f2;
#define getchar() (f1 == f2 && (f2 = buf + fread(f1 = buf, 1, bufsize, stdin)) == buf? EOF: *f1++)
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=1e5+10;
struct ccc{
	int x,l,r;
	friend bool operator<(const ccc&a,const ccc&b) {
		return a.x<b.x;
	}
};
int n,m,k;
struct node{
	int l,r;
	mutable int val;
	friend bool operator<(const node&a,const node&b) {
		return a.l<b.l;
	}
};
set<node>s;
auto split(int pos) {
	auto it=s.lower_bound({pos,0,0});
	if(it->l==pos) return it;
	it--;
	if(it->r<pos) return s.end();
	int L=it->l,R=it->r,v=it->val;
	s.erase(it);
	s.insert({L,pos-1,v});
	return s.insert({pos,R,v}).first;
}
void modify(int l,int r,int v) {
	auto itr=split(r+1);
	auto itl=split(l);
	s.erase(itl,itr);
	s.insert({l,r,v});
}
int x[N],y[N],z[N];
void solve() {
	in(n),in(m),in(k);
	int cc=0,lst=k;
	rep(i,1,k) in(x[i]),in(y[i]),in(z[i]);
	long long res=0;
	lst*=n;
	rep(i,1,m) {
		s.clear();
		s.insert({1,n,0});
		rep(j,1,k) {
			long long now=1ll*z[j]*z[j]-1ll*(y[j]-i)*(y[j]-i);
			if(now<0) continue;
			now=sqrt(now);
			int l=max(1ll,x[j]-now),r=min((long long)n,x[j]+now);
			modify(l,r,j);
		}
		res+=lst;
		auto itr=split(n+1),itl=split(1);
		for(;itl!=itr;itl++) res-=1ll*(itl->r-itl->l+1)*(itl->val);
	}
	printf("%lld\n",res);
}
fire main() {
	while(T--) {
		solve();
	}
	return 0;
}

```
