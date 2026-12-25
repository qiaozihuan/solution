[Problem Link](https://www.luogu.com.cn/problem/P10861)

**题目大意**

> 给定 $n,k,d$ 以及 $a_1\sim a_n$，定义一个区间 $[L,R]$ 的权值为 $a_i$ 异或和恰好为 $d$ 的子区间个数。
>
> 将 $1\sim n$ 分成 $\le k$ 段，最小化每段区间权值和。
>
> 数据范围：$n\le 10^5,k\le 20,a_i\le 10^6$。

**思路分析**

先考虑如何算一个区间的权值，可以考虑莫队，维护 $[L-1,R]$ 中每种前缀异或和出现的次数。

原问题显然考虑 dp，每次维护 $k\to k+1$ 过程的转移，显然题目中的权值函数满足四边形不等式，因此转移有决策单调性。

用分治优化 dp 过程，计算区间权值用类似莫队的方法移动指针，可以分析出每次分治时指针的移动总量是 $\mathcal O(n\log n)$ 级别的。

时间复杂度 $\mathcal O(nk\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1e5+5,MAXV=1<<20;
int a[MAXN],X,cnt[MAXV];
ll f[MAXN],g[MAXN],w=0;
void ins(int z) { w+=cnt[z^X],++cnt[z]; }
void ers(int z) { --cnt[z],w-=cnt[z^X]; }
ll qry(int ql,int qr) {
	static int l=1,r=0;
	while(l>ql) ins(a[--l]);
	while(r<qr) ins(a[++r]);
	while(r>qr) ers(a[r--]);
	while(l<ql) ers(a[l++]);
	return w;
}
void DP(int l,int r,int L,int R) {
	if(l>r) return ;
	int x=(l+r)>>1,p=L;
	f[x]=g[p]+qry(p,x);
	for(int i=L+1;i<=R&&i<=x;++i) {
		ll v=g[i]+qry(i,x);
		if(v<f[x]) f[x]=v,p=i;
	}
	DP(l,x-1,L,p),DP(x+1,r,p,R);
}
signed main() {
	int n,k;
	scanf("%d%d%d",&n,&k,&X);
	for(int i=1;i<=n;++i) scanf("%d",&a[i]),a[i]^=a[i-1];
	memset(f,0x3f,sizeof(f)),f[0]=0;
	for(int o=1;o<=k;++o) {
		memcpy(g,f,sizeof(g));
		memset(f,0x3f,sizeof(f));
		DP(0,n,0,n);
	}
	printf("%lld\n",f[n]);
	return 0;
}
```
