[Problem Link](https://www.luogu.com.cn/problem/P11427)

**题目大意**

> 给定长度为 $m$ 的数轴，依次放入长度为 $a_1\sim a_n$ 的物品，如果能放入，可以选择任意一个位置，但必须插入，求最终放入序列的物品总长有多少种可能。
>
> 数据范围：$n\le 14$。

**思路分析**

先写一个朴素的暴力，枚举放入的物品集合 $S$，然后暴力枚举所有物品在数轴上的顺序。

考虑过程中产生的每个极长的空位，然后按插入时间建立小根笛卡尔树，那么每个空位都对应笛卡尔树上的一个子树。

我们可以自下而上简单算出每个子树对应的空位的最大长度，如果放不下子树内所有的物品，或者整棵树的最大长度 $<m$ 就无解。

具体来说，对于笛卡尔树上的点 $p$，其子树最大长度 $f_p\le f_{ls}+f_{rs}+a_p$，并且对于所有 $[1,p)$ 中的未插入元素 $k$，$f_p\le a_k$。

那么我们不用暴力枚举排列，直接对笛卡尔树形态 dp，即 $f_s$ 表示 $s$ 中的点作为笛卡尔树的一个子树时，长度最大是多少，很显然此时根就是 $\min(s)$，转移再枚举两个子集 $t,s\setminus t$ 作为子树即可。

此时我们相当于枚举 $t\subseteq s\subseteq S\subseteq U$，复杂度 $\mathcal O(4^n)$。

时间复杂度 $\mathcal O(n3^n+4^n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll inf=1e18;
int n,b[20];
ll m,a[20],f[1<<14],w[1<<14];
bool chk(int S) {
	int t=0;
	for(int i=n-1;~i;--i) if(S>>i&1) b[t++]=i;
	f[0]=m+1;
	for(int i=n-1;~i;--i) if(!(S>>i&1)) f[0]=min(f[0],a[i]);
	for(int s=1;s<(1<<t);++s) {
		int x=31-__builtin_clz(s),id=0;
		for(int i=0;i<t;++i) if(s>>i&1) id|=1<<b[i];
		f[s]=0;
		for(int o=s^(1<<x),q=o;;q=(q-1)&o) {
			f[s]=max(f[s],f[q]+f[q^o]);
			if(!q) break;
		}
		f[s]=min(f[s]+a[b[x]],m+1);
		for(int j=b[x]-1;~j;--j) if(!(S>>j&1)) f[s]=min(f[s],a[j]);
		if(f[s]<=w[id]) f[s]=-inf;
	}
	return f[(1<<t)-1]>m;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>m>>n; for(int i=0;i<n;++i) cin>>a[i];
	for(int s=0;s<(1<<n);++s) for(int i=0;i<n;++i) if(s>>i&1) w[s]+=a[i];
	vector <ll> z;
	for(int s=1;s<(1<<n);++s) if((s&1)&&chk(s)) z.push_back(w[s]);
	sort(z.begin(),z.end());
	z.erase(unique(z.begin(),z.end()),z.end());
	cout<<z.size()<<"\n";
	for(ll i:z) cout<<i<<" "; cout<<"\n";
	return 0;
}
```
