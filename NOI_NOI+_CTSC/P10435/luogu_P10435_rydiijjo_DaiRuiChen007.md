[Problem Link](https://www.luogu.com.cn/problem/P10435)

**题目大意**

> 给定序列 $a_1\sim a_{2n}$，满足 $a_1\sim a_{n+1}$ 递增，$a_{n+1}\sim a_{2n}$ 递减。
>
> 把每个元素匹配到 $b_1\sim b_n$ 或 $c_1\sim c_n$ 上，要求存在一个长度为 $n$ 的子区间上每个元素都匹配到 $b$ 上或都匹配到 $c$ 上。
>
> 最小化每对匹配的元素差的最大值。
>
> 数据范围：$n\le 3\times 10^5$。

**思路分析**

先考虑暴力，枚举哪个区间填 $b/c$，然后把两个要匹配的序列都升序排列，对应位置的元素匹配即可。

先二分答案，把 $a$ 放到环上，对于每个长度为 $n$ 的弧，判定这些元素能否和 $b$ 匹配，计算出所有和 $b,c$ 可匹配的弧即可判定答案。

那么每个 $a_i$ 可以匹配的元素是一段区间 $b[l_i,r_i]$，一个过 $i$ 的弧 $[j,j+n)$ 合法当且仅当 $\le a_i$ 的元素个数 $\in[l_i,r_i]$（需要给相等元素钦定顺序）。

注意到 $\le a_i$ 的元素一定是原序列的一段前缀和一段后缀，那么 $[j,j+n)$ 和这个范围的交集大小不难直接写出。

这是一份暴力检验的代码：[Submission Link](https://loj.ac/s/2270519)

注意到对于每个 $i$，合法的 $j$ 都是 $\mathcal O(1)$ 个区间，分类讨论求得这些区间即可。

时间复杂度 $\mathcal O(n\log V)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=6e5+5,inf=1e9;
int n,a[MAXN],ord[MAXN],d[MAXN],L[MAXN],R[MAXN];
bool in(int x,int l,int r) { return l<=x&&x<=r; } 
void solve(int lim,int *b,int *f) {
	for(int o=1,p=1,q=1;o<=2*n;++o) {
		int i=ord[o];
		while(p<=n&&b[p]<a[i]-lim) ++p;
		while(q<=n&&b[q]<=a[i]+lim) ++q;
		L[i]=p,R[i]=q-1;
	}
	auto add=[&](int l,int r) { if(l<=r) ++f[l],--f[r+1]; };
	for(int i=1,x;i<=n;++i) if(L[i]<=R[i]) {
		x=min(i,d[i]-n);
		if(in(n+i+1-d[i],L[i],R[i])) add(x+1,i);
		add(max(1,i-R[i]+1),min(x,i-L[i]+1));
		x=max(d[i],n+i+1);
		if(in(2*n+1-d[i]+i,L[i],R[i])) add(n+i+1,x-1);
		add(max(x,2*n+1+i-R[i]),min(2*n,2*n+1+i-L[i]));
	}
	for(int i=n+1,x;i<=2*n;++i) if(L[i]<=R[i]) {
		x=min(d[i]+n+1,i);
		add(max(n+1,L[i]-n+i),min(x,R[i]-n+i));
		if(in(2*n-i+1+d[i],L[i],R[i])) add(x+1,i);
		x=max(d[i]+1,i-n+1);
		if(in(n-i+d[i]+1,L[i],R[i])) add(i-n+1,x-1);
		add(max(x,L[i]-n+i),min(n,R[i]-n+i));
	}
}
int b[MAXN],c[MAXN],f[MAXN],g[MAXN];
bool chk(int lim) {
	memset(f,0,sizeof(f));
	memset(g,0,sizeof(g));
	solve(lim,b,f),solve(lim,c,g);
	for(int i=1;i<=2*n;++i) f[i]+=f[i-1],g[i]+=g[i-1];
	for(int i=1;i<=n;++i) {
		if(f[i]==n&&g[i+n]==n) return true;
		if(g[i]==n&&f[i+n]==n) return true;
	}
	return false;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=2*n;++i) cin>>a[i],ord[i]=i;
	for(int i=1;i<=n;++i) cin>>b[i];
	for(int i=1;i<=n;++i) cin>>c[i];
	sort(ord+1,ord+2*n+1,[&](int x,int y){ return a[x]<a[y]; });
	sort(b+1,b+n+1),sort(c+1,c+n+1);
	for(int i=1,j=2*n;i<=n;++i) {
		while(a[j]<a[i]) d[j--]=i-1;
		d[i]=j+1;
		if(i==n) while(j>n) d[j--]=i;
	}
	int l=0,r=inf,p=inf;
	while(l<=r) {
		int mid=(l+r)>>1;
		if(chk(mid)) p=mid,r=mid-1;
		else l=mid+1;
	}
	cout<<p<<"\n";
	return 0;
}
```
