[Problem Link](https://www.luogu.com.cn/problem/P10879)

**题目大意**

> 给定 $n$ 个点的树，其中第 $i$ 个点的父亲在 $[l_i,r_i]$ 中均匀随机，$m$ 次操作给 $u\to v$ 路径边权 $+w$，求出每条 $u\to fa(u)$ 的边的期望边权。
>
> 数据范围：$n,m\le 5000$。

**思路分析**

考虑如何刻画路径边权，考虑一个类似朴素 LCA 的过程，如果 $u>v$，那么 $u\to fa(u)$ 的边一定被覆盖。

那么可以设计一个简单 dp，$f_{i,j}$ 表示从 $(u,v)$ 开始跳到 $(i,j)$ 的概率。

转移就是 $\dfrac{f_{u,v}}{r_u-l_u+1}\to f_{l_u\sim r_u,v}$，但是要时刻保证 $u>v$，因此可以看成 $f$ 上的两个区间加，差分维护。

算答案就是把每个 $w\times f_{i,j}$  加进 $i$ 的答案，对每条路径 dp 复杂度 $\mathcal O(n^2m)$。

对每个 $(u,v)$ 都 dp 一遍复杂度不能接受，但我们可以合并起点，即把每条路径看成令初始的 $f_{u,v}$ 加 $w$，一遍 dp 即可算出答案。

时间复杂度 $\mathcal O(n^2+m)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=5005,MOD=998244353;
int n,m,l[MAXN],r[MAXN],f[MAXN][MAXN],inv[MAXN],g[MAXN];
int a[MAXN][MAXN],b[MAXN][MAXN];
void add(int &x,int y) { x=(x+y>=MOD)?x+y-MOD:x+y; }
void sub(int &x,int y) { x=(x>=y)?x-y:x+MOD-y; }
signed main() {
	scanf("%d",&n),inv[1]=1;
	for(int i=2;i<=n;++i) scanf("%d%d",&l[i],&r[i]),inv[i]=1ll*(MOD-MOD/i)*inv[MOD%i]%MOD;
	scanf("%d",&m);
	for(int i=1,u,v,w;i<=m;++i) {
		scanf("%d%d%d",&u,&v,&w);
		add(f[max(u,v)][min(u,v)],w%MOD);
	}
	for(int j=n;j>=1;--j) {
		for(int i=n;i>j;--i) {
			add(a[i][j],a[i+1][j]),add(f[i][j],a[i][j]);
			add(b[i][j],b[i][j+1]),add(f[i][j],b[i][j]);
			add(g[i],f[i][j]);
			int z=1ll*f[i][j]*inv[r[i]-l[i]+1]%MOD;
			if(j<l[i]) add(a[r[i]][j],z),sub(a[l[i]-1][j],z);
			else if(r[i]<j) add(b[j][r[i]],z),sub(b[j][l[i]-1],z);
			else {
				add(a[r[i]][j],z),sub(a[j][j],z);
				add(b[j][j-1],z),sub(b[j][l[i]-1],z);
			}
		}
	}
	for(int i=2;i<=n;++i) printf("%d ",g[i]); puts("");
	return 0;
}
```
