# 前言
~~水题~~。
# 思路
看完题意之后发现 $w$ 一定所以可以考虑用一棵线段树维护第 $i$ 个数前第一个等于 $w-a_i$ 的值的下标然后每次修改时只需要改变原数后面的那一个与他相加为 $w$ 的数的值与修改后能与 $a_i$ 相加为 $w$ 的数的值以及自己（这个用 set 维护即可）。

但是我们发现他会错两个点，而原因为我们发现对于修改一个值 $i$ 在 $i$ 之后可能有多个值存的值都为 $i$，所以我们考虑将每一个点存的值改一下定义，我们将每一个值存为 $i$ 之前第一个不小于 $i$ 之前第一个与 $a_i$ 相等的位置的 $w-a_i$ 的位置，所以我们发现这样每次修改最多修改 $5$ 个位置的值（$i$，值为 $w-a_i$ 的第一个大于 $i$ 的位置，$i$ 之后第一个等于 $a_i$ 的位置，值为 $w-x$ 的第一个大于 $i$ 的位置以及 $i$ 之后第一个值为 $x$ 的位置）。而这一系列的操作均可用 set 来维护。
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
const int bufsize = 230005;
char buf[bufsize], *f1, *f2;
#define getchar() (f1 == f2 && (f2 = buf + fread(f1 = buf, 1, bufsize, stdin)) == buf? EOF: *f1++)
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
int n,m,w;
const int N=5e5+10;
struct node{
	int l,r;
	int Max;
}tr[N<<2];
int a[N];
il void up(int x) {
	tr[x].Max=max(tr[x<<1].Max,tr[x<<1|1].Max);
}
set<int>s[N];
il void build(int u,int l,int r) {
	tr[u]={l,r};
	if(l==r) {
		auto it=s[w-a[l]].lower_bound(l);
		if(it!=s[w-a[l]].begin()) {
			it--;
			auto it1=s[a[l]].lower_bound(l);
			if(it1!=s[a[l]].begin()) {
				it1--;
				if((*it1)<=(*it)) tr[u].Max=(*it);
			}else tr[u].Max=(*it);
		}
		return ;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	up(u);
}
il void modify(int u,int x) {
	if(tr[u].l==tr[u].r) {
		if(!s[w-a[x]].size()) {
			tr[u].Max=false;
			return ;
		}
		auto it=s[w-a[x]].lower_bound(x);
		tr[u].Max=false;
		if(it!=s[w-a[x]].begin()) {
			it--;
			auto it1=s[a[x]].lower_bound(x);
			if(it1!=s[a[x]].begin()) {
				it1--;
				if((*it1)<=(*it)) tr[u].Max=(*it);
			}else tr[u].Max=*it;
		}
		return;
	}
	int mid=tr[u].l+tr[u].r>>1;
	if(mid>=x) modify(u<<1,x);
	else modify(u<<1|1,x);
	up(u);
}
il int Ans(int u,int l,int r) {
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].Max;
	int mid=tr[u].l+tr[u].r>>1;
	int res=0;
	if(mid>=l) res=Ans(u<<1,l,r);
	if(mid<r) res=max(res,Ans(u<<1|1,l,r));
	return res;
}
fire main() {
	in(n),in(m),in(w);
	int cnt=false;
	rep(i,1,n) in(a[i]),s[a[i]].insert(i);
	build(1,1,n);
	while(m--) {
		int opt;
		in(opt);
		if(opt==1) {
			int i,x;
			in(i),in(x);
			s[a[i]].erase(i);
			if(s[w-a[i]].size()) {
				auto it=s[w-a[i]].upper_bound(i);
				if(it!=s[w-a[i]].end()) modify(1,*it);
			}
			if(s[a[i]].size()) {
				auto it=s[a[i]].lower_bound(i);
				if(it!=s[a[i]].end()) modify(1,*it);
			}
			a[i]=x; 
			s[x].insert(i);
			modify(1,i);
			if(s[w-x].size()) {
				auto it=s[w-a[i]].upper_bound(i);
				if(it!=s[w-a[i]].end()) modify(1,*it);
			}
			if(s[x].size()) {
				auto it=s[x].upper_bound(i);
				if(it!=s[x].end()) modify(1,*it);
			}
		}else {
			int l,r;
			in(l),in(r);
			l^=cnt,r^=cnt;
			if(Ans(1,l,r)>=l) {
				cnt++;
				printf("Yes\n");
			}else printf("No\n");
		}
	}
	return false;
}
```
暂时的最优解。
