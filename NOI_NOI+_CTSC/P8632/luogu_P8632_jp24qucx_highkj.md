# 前言
给出一种不用动脑子的解法。
# 思路
首先我们可以发现这是一个 dp 题，那么考虑定义 $f_{i,j}$ 表示现在到 $i$ 选了 $j$ 举办地且 $i$ 为第 $j$ 个的 $1\sim i$ 的最小值，考虑转移 $f_{i,j}=\min(f_{k-1,j-1}+\sum_{x=k}^{i} (d_i-d_x)\times t_x)$ 这里的中间的求和明显可以用前缀和优化，我们定义 $ts_i=\sum_{x=1}^{i} t_x,s_i=\sum_{x=1}^{i} t_x\times d_x$，然后柿子又变成了 $f_{k-1,j-1}+(ts_i-ts_{k-1})\times d_i-s_i+s_{k-1}$ 然后就会 $n^2$ 做法了。

考虑优化，我们再把柿子变一下 $f_{k-1,j-1}+ts_{k-1}\times d_i+s_{k-1}-s_i+ts_i\times d_i$ 由于 $-s_i+ts_i\times d_i$ 为定值所以无需处理，考虑如何求 $f_{k-1,j-1}+ts_{k-1}\times d_i+s_{k-1}$ 的最值，直接李超线段树即可，[不会的话学一下吧](https://www.luogu.com.cn/problem/P4097)，然后就没了。
# 代码
由于一些未知原因这个题爆 `long long` 了，所以要开 `__int128`。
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
#define int __int128
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
int n,L;
const int N=1e5+10;
const int M=1e6;
int d[N],t[N],s[N],ts[N],f[N][5];
struct line{
	int k,b;
	int id;
};
struct node{
	int l,r;
	line mx;
}tr[N<<2];
int idx;
int calc(line a,int x) {
	return a.k*x+a.b;
}
void modify(int &u,int l,int r,line now) {
	if(!u) u=++idx;
	if(!tr[u].mx.id) {
		tr[u].mx=now;
		return;
	}
	int l1=calc(tr[u].mx,l),r1=calc(tr[u].mx,r);
	int l2=calc(now,l),r2=calc(now,r);
	if(l1<=l2&&r1<=r2) return;
	else {
		if(l1>=l2&&r1>=r2) {
			tr[u].mx=now;
		}else {
			int mid=l+r>>1;
			if(calc(tr[u].mx,mid)>calc(now,mid)) swap(tr[u].mx,now);
			l1=calc(tr[u].mx,l),r1=calc(tr[u].mx,r);
			l2=calc(now,l),r2=calc(now,r);
			if(l1>l2) modify(tr[u].l,l,mid,now);
			if(r1>r2) modify(tr[u].r,mid+1,r,now);
		}
	}
}
int Ans(int u,int l,int r,int k) {
	if(!tr[u].mx.id) return 1e18;
	int res=calc(tr[u].mx,k);
	if(l==r) return res;
	int mid=l+r>>1;
	if(mid>=k) res=min(res,Ans(tr[u].l,l,mid,k));
	else res=min(res,Ans(tr[u].r,mid+1,r,k));
	return res;
}
void solve() {
	in(n),in(L);
	rep(i,1,n) in(d[i]),in(t[i]),s[i]=s[i-1]+t[i]*d[i],ts[i]=ts[i-1]+t[i];
	memset(f,0x3f,sizeof f);
	f[0][0]=0;
	int rt=0;
	rep(j,1,3) {
		rep(i,1,idx) tr[i]={0,0,{0,0,0}};
		idx=false;
		rt=0;
		line c1={0,0,1};
		modify(rt,0,M,c1);
		rep(i,1,n) {
			f[i][j]=Ans(rt,0,M,d[i])-s[i]+ts[i]*d[i];
			line c={-ts[i],f[i][j-1]+s[i],1};
			modify(rt,0,M,c);
		}
	}
	int res=1e18;
	rep(i,1,n) {
		res=min(res,f[i][min(i,(int)3)]-s[n]+s[i]+L*(ts[n]-ts[i]));
	}
	print(res);
}
fire main() {
	while(T--) {
		solve();
	}
	return false;
}
```
