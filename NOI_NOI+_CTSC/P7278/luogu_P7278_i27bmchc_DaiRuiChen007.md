# P7278 题解

[Problem Link](https://www.luogu.com.cn/problem/P7278)

**题目大意**

> 给定 $n,m$，求多少 $n$ 阶排列有长度 $>m$ 的非平凡连续段。
>
> 数据范围：$n\le 400$。

**思路分析**

先考虑如何求 $n$ 阶无连续段排列的数量 $h_n$，反面考虑，减掉存在非平凡连续段的答案。

先考虑析合树的根为析点的情况，此时我们枚举第一个儿子，预处理 $f_i$ 表示 $i$ 阶排列无连续段前缀的方案数，容斥得到：
$$
f_i=i!-\sum_{j=1}^{i-1} (i-j)!f_j
$$
那么答案就要减掉 $2\sum_{j=1}^{n-1} f_j(i-j)!$，$\times 2$ 是处理析点的正序和倒序问题。

然后考虑析合树的根为合点的情况，首先枚举儿子数 $i$，那么儿子之间的排列数就是 $h_i$，还要乘以 $g_{n,i}$ 表示 $1\sim n$ 分成 $i$ 个连续段的方案数。

显然析点的儿子数 $\ge 4$，因此递推式为：
$$
g_{i,j}=\sum_{k=1}^i g_{i-k,j-1}k!\\
h_{i}=i!-\sum_{j=1}^{n-1} 2f_j(i-j)!-\sum_{j=4}^n g_{i,j}h_j
$$
类似刚才的想法，我们接着容斥求没有长度 $>m$ 的连续段数量。

若根为析点，那么我们要要求前后缀节点长度 $\ge n-m$，否则我们乘上 $g'_{n,i}$ 作为系数，表示 $1\sim n$ 分成 $i$ 个 $\le m$ 的连续段。

最终答案就是：
$$
g'_{i,j}=\sum_{k=1}^{\min(m,i)} g_{i-k,j-1}k!\\
\mathrm{Answer}=n!-2\sum_{i=1}^{n-m}\sum _{j=1}^{n-m} f_if_j(n-i-j)!-\sum_{i=4}^n h_ig'_{n,i}
$$
时间复杂度 $\mathcal O(n^3)$.

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=405,MOD=1e9+7;
ll fac[MAXN],f[MAXN],g[MAXN][MAXN],h[MAXN],tg[MAXN][MAXN];
signed main() {
	int n,m;
	scanf("%d%d",&n,&m);
	for(int i=fac[0]=1;i<=n;++i) fac[i]=fac[i-1]*i%MOD;
	f[1]=1;
	for(int i=2;i<=n;++i) {
		f[i]=fac[i];
		for(int j=1;j<i;++j) f[i]=(f[i]+MOD-f[j]*fac[i-j]%MOD)%MOD;
	}
	g[0][0]=1;
	for(int i=1;i<=n;++i) for(int j=1;j<=i;++j) {
		for(int k=1;k<=i;++k) g[i][j]=(g[i][j]+g[i-k][j-1]*fac[k])%MOD;
	}
	h[1]=1,h[2]=2,h[3]=0;
	for(int i=4;i<=n;++i) {
		h[i]=fac[i];
		for(int j=1;j<i;++j) h[i]=(h[i]+MOD-2*f[j]*fac[i-j]%MOD)%MOD;
		for(int j=4;j<i;++j) h[i]=(h[i]+MOD-h[j]*g[i][j]%MOD)%MOD;
	}
	tg[0][0]=1;
	for(int i=1;i<=n;++i) for(int j=1;j<=i;++j) {
		for(int k=1;k<=i&&k<=m;++k) tg[i][j]=(tg[i][j]+tg[i-k][j-1]*fac[k])%MOD;
	}
	ll ans=fac[n];
	for(int i=4;i<=n;++i) ans=(ans+MOD-h[i]*tg[n][i]%MOD)%MOD;
	for(int i=n-m;i<=n;++i) for(int j=n-m;j<=n-i;++j) {
		ans=(ans+MOD-2*f[i]*f[j]%MOD*fac[n-i-j]%MOD)%MOD;
	}
	printf("%lld\n",ans);
	return 0;
}
```
