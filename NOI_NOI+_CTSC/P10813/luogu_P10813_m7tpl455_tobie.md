- 和 [ARC160F](https://www.luogu.com.cn/problem/AT_arc160_f) 异曲同工。

弱化：如果 $a$ 序列内的所有数只有 $0$ 和 $1$ 就是笨蛋题，直接暴力枚举所有可能情况然后模拟判断即可。

那考虑对 $a$ 序列离散化后对值域扫描线，假设当前扫到 $x$，那么将数组中所有小于 $x$ 的数标记为 $0$，剩下的标记为 $1$。那么最开始所有数都是 $0$，然后每次 $x$ 变化时都会有若干 $0$ 变成 $1$。所以一个“变化序列”可以对应一个唯一的 $a$ 数组内部大小关系。

那如何判断 $a$ 数组合法呢？你发现变化序列是一个 $01$ 序列，所以 $a$ 数组合法等价于变化序列的所有时刻都能完成题目描述中的排序操作。而这就是上文所述的弱化版。

考虑对变化序列进行状压 dp：$dp_{i,S}$ 表示当前变化了 $i$ 次，此时的 $01$ 序列为 $S$ 的方案数。那么有转移 $dp_{i,S}\rightarrow dp_{i+1,T}$，其中 $S\subseteq T$。

直接转移是 $O(n3^n)$ 的，可以使用高维前缀和的技巧优化到 $O(n^22^n)$。

我们发现 dp 状态中的 $i$ 恰好对应了 $a$ 数组中不同数字的个数，而所有数字的大小关系已经确定，所以答案就是 $\sum \binom{V} i dp_{i,\{1,1,\cdots,1\}}$。

以下是代码

```cpp
#include<iostream>
#include<cstdio>
using namespace std;
#define int long long
const int N=18,M=509,mod=1e9+7;
int n,V,m;
int p[M],q[M];
int pd[1<<N],dp[N+2][1<<N];
int fz[N+2];
bool check(int x)
{
	for(int i=0;i<n;i++) fz[i]=((x>>i)&1);
	for(int i=1;i<=m;i++)
	if(fz[p[i]]>fz[q[i]]) swap(fz[p[i]],fz[q[i]]);
	for(int i=1;i<n;i++)
	if(fz[i]==0&&fz[i-1]==1) return 0;
	return 1;
}
int ksm(int x,int y){int z=1;for(;y;x=x*x%mod,y>>=1) if(y&1) z=z*x%mod;return z;}
int C(int x,int y)
{
	if(x<y||y<0) return 0;
	int ans=1;
	for(int i=x;i>=x-y+1;i--) ans=ans*i%mod;
	for(int i=1;i<=y;i++) ans=ans*ksm(i,mod-2)%mod;
	return ans;
}
signed main()
{
	scanf("%lld%lld%lld",&n,&V,&m);
	for(int i=1;i<=m;i++) scanf("%lld%lld",&p[i],&q[i]),p[i]--,q[i]--;
	for(int i=0;i<(1<<n);i++) pd[i]=check(i);
	dp[0][0]=1;
	int ans=0;
	for(int i=1;i<=n;i++)
	{
		for(int j=0;j<(1<<n);j++) dp[i][j]=dp[i-1][j];
		for(int k=0;k<n;k++)
		for(int j=0;j<(1<<n);j++)
		if(!((j>>k)&1)) (dp[i][j|(1<<k)]+=dp[i][j])%=mod;
		for(int j=0;j<(1<<n);j++) (dp[i][j]+=mod-dp[i-1][j])%=mod;
		for(int j=0;j<(1<<n);j++) if(!pd[j]) dp[i][j]=0;
		(ans+=C(V,i)*dp[i][(1<<n)-1]%mod)%=mod;
	}
	printf("%lld\n",ans);
}
```
