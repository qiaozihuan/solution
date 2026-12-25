# 思路
感觉还是比较好想。

首先我们先考虑证明一个结论，如果初始的时候有 $x,y$ 满足 $x<y$ 那么无论 $a$ 数组长什么样子进行完所有操作之后的 $x,y$ 依旧满足 $x\leq y$ 及相对大小不改变，这个东西也很好证明，可以感性理解一下。

那么有了这个就很好做了，考虑离线，我们首先维护一棵线段树代表初始值为 $i$ 走到了 $x$ 这个点的值变成多少了，因为有单调性所以我们可以对于一个点的修改变为前缀和后缀加或减 $1$ 那么由于这题是走的区间 $l,r$ 我们该怎么搞呢，考虑在 $l$ 的时候找到一个值为 $c$ 的位置并记录下来那么我们在 $r$ 的时候只需要查询这个位置的值即可，由于这道题涉及到 $l,r$ 所以我们线段树的大小需要开到 $-10^6\sim 2\times 10^6$，但是我们还需要证明一个东西就是对于进行到每一个位置，我们都能在线段树上找到值等于 $0\sim 10^6$ 的位置，考虑递推，对于一个序列 $a$ 若满足条件那么我们在 $x$ 处进行修改，那么等于 $x$ 的一定不会变，大于 $x$ 的都减一，因为值域上限为两倍所以还是能覆盖 $x\sim 10^6$ 考虑比 $x$ 小的，因为都加一了，那么也一定能覆盖 $0\sim x-1$ 的所有值，所以证毕。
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
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T;
const int N=5e5+10,M=2e6+10;
struct node{
	int l,r;
	int val,tag;
}tr[N<<4];
vector<pair<int,int>>qr[N];
vector<int>ql[N];
int ans[N];
int n,m,a[N],l[N],r[N],c[N];
int idx;
void modify(int &u,int ll,int rr,int l,int r,int k) {
	if(!u) {
		u=++idx;
	}
	if(ll>=l&&rr<=r) {
		tr[u].tag+=k;
		return;
	}
	int mid=ll+rr>>1;
	if(mid>=l) modify(tr[u].l,ll,mid,l,r,k);
	if(mid<r) modify(tr[u].r,mid+1,rr,l,r,k);
} 
int Ans(int &u,int l,int r,int k) {
	if(!u) return k;
	if(l==r) {
		return k+tr[u].tag;
	}
	int res=tr[u].tag;
	int mid=l+r>>1;
	if(mid>=k) res+=Ans(tr[u].l,l,mid,k);
	else res+=Ans(tr[u].r,mid+1,r,k);
	return res;
}
int rt;
void solve() {
	in(n),in(m);
	rep(i,1,n) in(a[i]);
	rep(i,1,m) {
		in(l[i]),in(r[i]),in(c[i]);
		ql[l[i]].pb(i);
	}
	rep(i,1,n) {
		for(auto to:ql[i]) {
			int rr=r[to];
			int l=-M,r=M,res=0;
			while(l<=r) {
				int mid=l+r>>1;
				if(Ans(rt,-M,M,mid)<=c[to]) l=mid+1,res=mid;
				else r=mid-1;
			}
			qr[rr].pb({to,res});
		}
		int l=-M,r=M,res1=0;
		while(l<=r) {
			int mid=l+r>>1;
			if(Ans(rt,-M,M,mid)<a[i]) l=mid+1,res1=mid;
			else r=mid-1;
		}
		l=-M,r=M;
		int res=0;
		while(l<=r) {
			int mid=l+r>>1;
			if(Ans(rt,-M,M,mid)>a[i]) r=mid-1,res=mid;
			else l=mid+1;
		}
		modify(rt,-M,M,-M,res1,1);
		modify(rt,-M,M,res,M,-1);
		for(auto to:qr[i]) {
			ans[to.first]=Ans(rt,-M,M,to.second); 
		}
	}
	rep(i,1,m) cout<<ans[i]<<endl;
}
fire main() {
	T=1;
	while(T--) {
		solve();
	}
	return false;
}
```
