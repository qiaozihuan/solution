## Analysis

关于这题的思路其他题解已经讲的很清楚了，这里我简单带过然后详细说一下参考实现。

使用时间倒流，模 $k$ 的操作改为让 $i$ 变为 $kc+i$，其中 $k>i,c>0$。由于到 $b=i$ 之前所有操作都有 $k\le i$，所以中间的 $i+1\sim k-1$ 这些操作全部都不会改变 $b$ 值，总共带来 $2^{k-i-1}$ 的贡献。则令 $f_i$ 表示到达 $b=i$ 的方案数，转移是 $f_i\cdot2^{k-i-1}\xrightarrow{+}f_{kc+i}$。

设定阈值 $B$，对于 $i\le B$，枚举所有的 $kc+i$（这里不需要枚举 $k$，具体在后面实现过程讲），复杂度 $O(aB)$；对于 $i>B$，由于 $k>i,kc+i\le a$，有 $c\le \frac a i$，我们枚举 $c$，转成等差数列下标加等比数列值，复杂度 $O(\frac{a^2}B)$。取 $B=\sqrt a$，复杂度 $O(a\sqrt a)$。

具体实现分两部分，首先是 $i\le B$。我们发现可以把 $2^{k-i-1}$ 拆成 $2^k\cdot 2^{-(i+1)}$，这样我们就得到了一部分关于 $k$ 一部分关于 $i$ 的式子。由于我们在枚举 $i$，关于 $i$ 那部分可以直接算，所以只需要对于每个 $x=kc$，将 $2^k$ 加和算进一个以 $x$ 为下标的数组里面（可 $O(a\log a)$ 预处理）即可。这里要求 $k>i$，解决的办法就是在枚举 $i$ 时，先把所有 $x=ic$ 里面 $2^i$ 的贡献去掉，再计算 dp 值。

其次是 $i>B$，由于这是主动转移，我们应当在进入枚举 $i$ 时就把 $f_i$ 算出来，此时沿用上述拆幂的方法，得到一个关于 $k$ 一个关于 $i$ 的式子。关于 $i$ 的部分又可以在主动转移时累加到前缀和里面。具体地，我们对于每个 $i$，枚举 $c$ 后相当于对一段公差为 $c$ 的等差数列为下标的 $f$，全部加上 $f_i\times 2^{-(i+1)}$，我们就只需要在枚举到 $x$ 时把 $2^k$ 算出来就行。$k=\frac{x-i}c$ 且可以整除，不妨设 $x=pc+b,i=qc+b$，则 $\frac{x-i}c=p-q=\lfloor\frac x c\rfloor-\lfloor\frac i c\rfloor$。于是我们不再统计 $f_i\times 2^{-(i+1)}$ 而是统计 $f_i\times 2^{-(i+1+\lfloor\frac i c\rfloor)}$，这个直接给模 $c$ 的前缀和加上就行，真正枚举到 $x$ 要算 $f_x$ 时，还是枚举所有 $c$ 就可以直接得到正确的转移。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int p2[200010],invp2[200010],t[200010],f[200010],sum[200010][500];
int qpow(int b,int p)
{
	int ret=1;
	while(p)
	{
		if(p&1) ret=ret*b%mod;
		b=b*b%mod;
		p>>=1;
	}
	return ret;
}
void solve()
{
	int a,b,m,sq;
	cin>>a>>b>>m;
	sq=sqrt(a);
	for(int i=0;i<=a;i++)
	{
		t[i]=f[i]=0;
		for(int j=1;j<=a/sq;j++) sum[i][j]=0;
	}
	for(int i=1;i<=m;i++)
	for(int j=i;j<=a;j+=i)
	t[j]+=p2[i];
	f[b]=1;
	for(int i=1;i<=b;i++) for(int j=i;j<=a;j+=i) t[j]+=mod-p2[i],t[j]%=mod;
	for(int i=b;i<=sq;i++)
	{
		if(i>b&&i<=m)
		for(int j=i;j<=a;j+=i) t[j]+=mod-p2[i],t[j]%=mod;
		for(int j=i+1;j<=a;j++) f[j]+=f[i]*t[j-i]%mod*invp2[i+1]%mod,f[j]%=mod;
	}
	for(int i=max(sq+1,b);i<=a;i++)
	{
		for(int j=1;j<=min(a/sq,i);j++) sum[i][j]+=sum[i-j][j],sum[i][j]%=mod,f[i]+=sum[i][j]*p2[i/j]%mod,f[i]%=mod;
		if(i<m)
		for(int c=1;(i+1)*c+i<=a;c++)
		{
			sum[(i+1)*c+i][c]+=f[i]*invp2[i+1+i/c]%mod;
			sum[(i+1)*c+i][c]%=mod;
			if((m+1)*c+i<=a)
			{
				sum[(m+1)*c+i][c]+=mod-f[i]*invp2[i+1+i/c]%mod;
				sum[(m+1)*c+i][c]%=mod;
			}
		}
	}
	cout<<f[a]<<'\n';
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	p2[0]=1;
	for(int i=1;i<=2e5+1;i++) p2[i]=p2[i-1]*2%mod;
	invp2[200001]=qpow(p2[200001],mod-2);
	for(int i=2e5;~i;i--) invp2[i]=invp2[i+1]*2%mod;
	int t;
	cin>>t;
	while(t--) solve();
}
