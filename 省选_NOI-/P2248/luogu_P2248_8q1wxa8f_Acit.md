**思路**

记 $l_i$ 为最大的不能和 $i$ 分到同一组的位置，$lm_i$ 为 $i$ 左侧最靠近 $i$ 且值不大于 $a_i$ 的位置，$lx_i$ 为 $i$ 左侧最靠近 $i$ 且值不小于 $a_i$ 的位置。显然这三个数组可以在 $O(n)$ 的时间复杂度内求出。

为方便计算，我们令 $b_i = a_i \times s$。

设 $f_i$ 为将 $[1,i]$ 分为若干段的最小答案，则有转移式：$f_i=\max_{j\in{[l_i+1,i]}} f_{j-1}+k+w(j,i)$，其中 $w(j,i)=\max_{k\in[j,i]}b_k - \min_{k\in[j,i]}b_k$。

考虑用线段树维护上面的式子。

设当前点为 $i$，记 $c_k=\max_{k\in[j,i]}b_k$，$d_k=\min_{k\in[j,i]}b_k$。

不难发现将 $[lx_i+1,i]$ 中每一个 $c_j$ 推平为 $b_i$，将 $[lm_i+1,i]$ 中每一个 $d_j$ 推平为 $b_i$ 后我们得到了正确的 $c$ 和 $d$ 数组。

怎么维护 $f+c-d$ 的最小值呢？我们只需要同时维护 $f$，$f+c$，$f-d$，$f+c-d$ 的最小值即可，区间推平时维护是简单的。

时间复杂度 $O(n\log n)$。

**Code**

```cpp
#include<bits/stdc++.h>
#define int long long
#define forr(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int N=1e5+10;
int n,m,k,s;
int a[N],ll[N],ll2[N],lf[N],ff[N];
struct Node {
	int f,fa,fb,fab,ta,tb;
} tree[N<<2];
#define f(k) tree[k].f
#define fa(k) tree[k].fa
#define fb(k) tree[k].fb
#define fab(k) tree[k].fab
#define ta(k) tree[k].ta
#define tb(k) tree[k].tb
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
void mt(int k) {
	f(k)=min(f(ls),f(rs));
	fa(k)=min(fa(ls),fa(rs));
	fb(k)=min(fb(ls),fb(rs));
	fab(k)=min(fab(ls),fab(rs));
}
void _ca(int k,int v) {
	ta(k)=v;
	fa(k)=f(k)+v;
	fab(k)=fb(k)+v;
}
void _cb(int k,int v) {
	tb(k)=v;
	fb(k)=f(k)-v;
	fab(k)=fa(k)-v;
}
void pd(int k) {
	if(ta(k)!=-1) {
		_ca(ls,ta(k));
		_ca(rs,ta(k));
		ta(k)=-1;
	}
	if(tb(k)!=-1) {
		_cb(ls,tb(k));
		_cb(rs,tb(k));
		tb(k)=-1;
	}
}
void cva(int k,int l,int r,int x,int y,int v) {
	if(l>y||r<x)return ;
	if(x<=l&&r<=y) {
		_ca(k,v);
		return ;
	}
	pd(k);
	cva(ls,l,mid,x,y,v);
	cva(rs,mid+1,r,x,y,v);
	mt(k);
}
void cvb(int k,int l,int r,int x,int y,int v) {
	if(l>y||r<x)return ;
	if(x<=l&&r<=y) {
		_cb(k,v);
		return ;
	}
	pd(k);
	cvb(ls,l,mid,x,y,v);
	cvb(rs,mid+1,r,x,y,v);
	mt(k);
}
void upf(int k,int l,int r,int x,int v) {
	if(l>x||r<x)return ;
	if(l==r) {
		f(k)=v;
		fa(k)=v+ta(k);
		fb(k)=v-tb(k);
		fab(k)=v+ta(k)-tb(k);
		return ;
	}
	pd(k);
	upf(ls,l,mid,x,v);
	upf(rs,mid+1,r,x,v);
	mt(k);
}
int ask(int k,int l,int r,int x,int y) {
	if(l>y||r<x)return 1e14;
	if(x<=l&&r<=y)return fab(k);
	pd(k);
	return min(ask(ls,l,mid,x,y),ask(rs,mid+1,r,x,y));
}
void build(int k,int l,int r) {
	ta(k)=tb(k)=-1;
	if(l==r)return ;
	build(ls,l,mid);
	build(rs,mid+1,r);
}
int stk[N],tp;
signed main() {
	ios::sync_with_stdio(0);
	cin>>n>>m>>k>>s;
	forr(i,1,n)cin>>a[i];
	forr(i,1,m) {
		int x,y;
		cin>>x>>y;
		if(x>y)swap(x,y);
		lf[y]=max(lf[y],x);
	}
	int lff=0;
	forr(i,1,n) {
		lff=max(lff,lf[i]);
		lf[i]=lff;
	}
	forr(i,1,n) {
		while(tp&&a[stk[tp]]>a[i])tp--;
		ll[i]=stk[tp];
		stk[++tp]=i;
	}
	tp=0;
	forr(i,1,n) {
		while(tp&&a[stk[tp]]<a[i])tp--;
		ll2[i]=stk[tp];
		stk[++tp]=i;
	}
	forr(i,1,n) {
		a[i]*=s;
	}
	forr(i,1,n) {
		upf(1,1,n,i,ff[i-1]);
		cvb(1,1,n,ll[i]+1,i,a[i]);
		cva(1,1,n,ll2[i]+1,i,a[i]);
		ff[i]=k+ask(1,1,n,lf[i]+1,i);
	}
	cout<<ff[n];
	return 0;
}

```
