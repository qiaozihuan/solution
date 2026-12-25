[Problem Link](https://www.luogu.com.cn/problem/P11699)

**题目大意**

> 给定 $a_1\sim a_n$，初始有 $n$ 个区间 $[1,1]\sim [n,n]$，每次合并两个相邻区间，对每个区间 $[l,r]$ 计算 $\sum_{i=l}^r\min(\max a[l,i],\max a[i,r])-a_i$。
>
> 数据范围：$n\le 10^5$。

**思路分析**

先维护出所有询问的 $[l,r]$，设最大值的下标是 $x$，那么 $i<x$ 时贡献是 $\max a[l,i]-a_i$，否则是 $\max a[i,r]-a_i$。

那么我们要维护的就是 $[l,x-1]$ 的每个前缀最大值之和，以及 $[x+1,r]$ 的每个后缀最大值之和。

离线扫描线，单调栈配合树状数组维护。

时间复杂度 $\mathcal O(n\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1e5+5;
int n,a[MAXN],tl[MAXN],mx[MAXN];
ll sum[MAXN],ans[MAXN];
struct BIT1 {
	int tr[MAXN];
	void add(int x,int v) { for(;x<=n;x+=x&-x) tr[x]+=v; }
	int qry(int k) {
		int s=0,c=0;
		for(int i=16;~i;--i) if(s+(1<<i)<=n&&c+tr[s+(1<<i)]<k) s+=1<<i,c+=tr[s];
		return s+1;
	}
}	S;
struct BIT2 {
	ll t1[MAXN],t2[MAXN];
	void init() { memset(t1,0,sizeof(t1)),memset(t2,0,sizeof(t2)); }
	void add(int x,ll v) {
		for(int i=x;i<=n;i+=i&-i) t1[i]+=v,t2[i]+=v*x;
	}
	void add(int l,int r,ll v) {
		if(v) add(l,v),add(r+1,-v);
	}
	ll qry(int x) {
		ll s1=0,s2=0;
		for(int i=x;i;i&=i-1) s1+=t1[i],s2+=t2[i];
		return s1*(x+1)-s2;
	}
	ll qry(int l,int r) { return l<=r?qry(r)-qry(l-1):0; }
}	T;
vector <array<int,2>> ql[MAXN],qr[MAXN];
int st[MAXN],tp;
signed main() {
	scanf("%d",&n);
	for(int i=1;i<=n;++i) scanf("%d",&a[i]),sum[i]=sum[i-1]+a[i],S.add(i,1),tl[i]=mx[i]=i;
	for(int i=1,x;i<n;++i) {
		scanf("%d",&x);
		int p=S.qry(x),q=tl[p]+1;
		mx[p]=(a[mx[p]]>a[mx[q]]?mx[p]:mx[q]);
		tl[p]=tl[q],S.add(q,-1);
		int l=p,r=tl[p],z=mx[p];
		ans[i]-=sum[r]-sum[l-1]-a[z];
		if(l<z) qr[l].push_back({z-1,i});
		if(z<r) ql[r].push_back({z+1,i});
	}
	T.init(),st[tp=0]=0;
	for(int i=1;i<=n;++i) {
		for(;tp&&a[st[tp]]<=a[i];--tp) T.add(st[tp-1]+1,st[tp],-a[st[tp]]);
		T.add(st[tp]+1,i,a[i]),st[++tp]=i;
		for(auto o:ql[i]) ans[o[1]]+=T.qry(o[0],i);
	}
	T.init(),st[tp=0]=n+1;
	for(int i=n;i>=1;--i) {
		for(;tp&&a[st[tp]]<=a[i];--tp) T.add(st[tp],st[tp-1]-1,-a[st[tp]]);
		T.add(i,st[tp]-1,a[i]),st[++tp]=i;
		for(auto o:qr[i]) ans[o[1]]+=T.qry(i,o[0]);
	}
	for(int i=1;i<n;++i) printf("%lld\n",ans[i]);
	return 0;
}
```
