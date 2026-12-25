观察一个长度为 $k$ 的非降的子序列 $S$，删掉 $S$ 以外的所有数有 $(n-k)!$ 种方案，但是其中一些方案在删到只剩 $S$ 之前可能已经是一个非降的子序列了，所以会多算。

考虑容斥，注意到如果在删到只剩 $S$ 之前已经是一个非降的子序列了，那么之后就会一直是一个非降的子序列。因此考虑删到最后一步时是非降的子序列的情况，如果有 $c$ 个长度为 $k+1$ 的非降子序列包含 $S$，那么会多算 $c\times(n-k-1)!$ 种情况。

接下来只需要算贡献，显然一个长度为 $k$ 的非降子序列恰包含 $k$ 个长度为 $k-1$ 的非降子序列，因此贡献为 $f_k\times(1-k)\times (n-k)!$，其中 $f_k$ 表示长为 $k$ 的非降子序列个数。特别地，对于长度为 $1$ 的非降子序列，其贡献为 $n!$。

离散化之后用树状数组优化求 $f_k$ 的过程即可，最终的答案为 $n!-\sum\limits_{i=2}^{n}{f_i\times(i-1)\times(n-i)!}$，时间复杂度 $O(n^2\log n)$，代码很好写。


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int mod = 1000000007;
struct Bit{
	int d[2005],sz;
	void insert(int x,int v)
	{
		while(x <= sz)
			d[x] = (d[x] + v) % mod,x += (x & (-x));
	}
	int query(int x)
	{
		int ret = 0;
		while(x)
			ret = (ret + d[x]) % mod,x -= (x & (-x));
		return ret;
	}
}t[2005];
int n,a[2005],b[2005],dp[2005];
ll sc[2005];
int fac[2005];
int main()
{
	scanf("%d",&n);
	for(int i = 1;i <= n;i++)
		scanf("%d",&a[i]),b[i] = a[i];
	sort(b + 1,b + 1 + n);
	int m = unique(b + 1,b + 1 + n) - b - 1;
	for(int i = 1;i <= n;i++)
		t[i].sz = m;
	for(int i = 1;i <= n;i++)
		a[i] = lower_bound(b + 1,b + 1 + m,a[i]) - b;
	for(int i = 1;i <= n;i++)
	{
		dp[1] = 1;
		for(int j = i;j > 1;j--)
			dp[j] = t[j - 1].query(a[i]);
		for(int j = 1;j <= i;j++)
			sc[j] = (sc[j] + dp[j]) % mod,t[j].insert(a[i],dp[j]);
	}
	fac[0] = 1;
	for(int i = 1;i <= n;i++)
		fac[i] = (ll)fac[i - 1] * i % mod;
	ll ans = fac[n];
	for(ll i = 1;i <= n;i++)
		ans = (ans - (i - 1) * sc[i] % mod * fac[n - i] % mod + mod) % mod;
	printf("%lld",ans);
	return 0;
}
```
