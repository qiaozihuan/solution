[Problem Link](https://www.luogu.com.cn/problem/P11665)

**题目大意**

> 给定 $a_1\sim a_n$，删除若干不相邻元素，最小化剩下元素的最小非严格 LIS 覆盖。
>
> 数据范围：$n\le 5\times 10^6,a_i\le 21$。

**思路分析**

首先记录每个 LIS 的末尾，状态数 $\mathcal O(V^V)$。

首先注意到两个末尾为 $x$ 的 LIS 能覆盖的序列，等价于末尾为 $x,x+1$ 的两个 LIS 能覆盖的序列，只需要把其中一个序列开头的 $x$ 全部塞到另一个序列里面。

那么此时每种状态的元素只有 $\le 1$ 个，状态数 $\mathcal O(2^V)$。

可以暴力：$dp_{i,s}$ 表示 $a[1,i]$ 在保留 $a_i$ 的情况下能否匹配到 $s$ 这个状态，注意到 dp 值域 $\{0,1\}$，因此设 $f_s=\max\{i\mid dp_{i,s}=1\}$。

转移的时候先对 $f_s$ 做一个类似高维前缀最大值过程，然后枚举下一个保留的数是 $a_{f_s+1}/a_{f_s+2}$。

设保留了 $a_j$，新的状态为 $t$，那么转移到 $f_t$ 相当于在 $a[j,n]$ 中找到第一个 $x$ 使得 $a_{x+1},a_{x+2}\not\in t$。

这个问题可以先二分，判定的时候枚举 $a_{x+1}$ 的值，然后 ST 表维护区间中所有 $a_i=v$ 的元素的 $\{a_{i-1},a_{i+1}\}$ 的并集。

时间复杂度 $\mathcal O(2^VV\log n)$，空间复杂度 $\mathcal O(nV+n\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5e6+5,m=21;
int n,a[MAXN],f[1<<m],st[24][MAXN],id[m][MAXN];
int to(int s,int v) {
	if(s>>v&1) return s;
	if(!(s&((1<<v)-1))) return -1;
	return (s^(1<<(31-__builtin_clz(s&((1<<v)-1)))))|1<<v;
}
int qry(int l,int r) {
	int k=__lg(r-l+1);
	return st[k][l]|st[k][r-(1<<k)+1];
}
bool chk(int l,int r,int s) {
	for(int i=0;i<m;++i) if(!(s>>i&1)) {
		int x=id[i][l]+1,y=id[i][r-1];
		int t=(x<=y?qry(x,y):0);
		if(a[l]==i) t|=1<<a[l+1];
		if(a[r]==i) t|=1<<a[r-1];
		if((t&s)!=t) return false;
	}
	return true;
}
int nxt(int i,int s) {
	if(i==n||chk(i,n,s)) return n;
	int l=i+1,r=n-1,p=i;
	while(l<=r) {
		int mid=(l+r)>>1;
		if(chk(i,mid,s)) p=mid,l=mid+1;
		else r=mid-1;
	}
	return p-1;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i) cin>>a[i],--a[i];
	for(int x=0,tp=0;x<m;++x) {
		id[x][0]=tp;
		for(int i=1;i<=n;++i) {
			if(a[i]==x) {
				id[x][i]=++tp;
				if(i>1) st[0][tp]|=1<<a[i-1];
				if(i<n) st[0][tp]|=1<<a[i+1];
			}
			else id[x][i]=id[x][i-1];
		}
	}
	for(int k=1;k<24;++k) {
		int *f1=st[k],*f0=st[k-1];
		for(int i=1;i+(1<<k)-1<=n;++i) {
			f1[i]=f0[i]|f0[i+(1<<(k-1))];
		}
	}
	for(int s=1;s<(1<<m);++s) f[s]=1;
	for(int d=1;d<m;++d) {
		for(int s=1;s<(1<<m);++s) if(__builtin_popcount(s)==d) {
			f[s]=nxt(f[s],s);
			for(int i=0,pr=-1;i<m;++i) {
				if(s>>i&1) {
					if(~pr) f[s]=max(f[s],f[s^(1<<i)^(1<<pr)]);
				} else pr=i;
			}
			if(f[s]>=n) return cout<<d<<"\n",0;
			for(int j:{f[s]+1,f[s]+2}) {
				int t=to(s,a[j]);
				if(~t) f[t]=max(f[t],j);
			}
		}
	}
	cout<<m<<"\n";
	return 0;
}
```
