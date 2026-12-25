## 分析

考虑将排列看成 $[0,1)$ 间的随机实数列（由于实数列离散化一下就变成排列了，所以可以对应上），考虑对实数列 $p$ 做差分并取小数部分，即 $a_i=[p_i<p_{i-1}]+p_i-p_{i-1}$，求和可得 $\sum{a_i}=p_n+\sum{[p_i<p_{i-1}]}$，后面那个求和是题目要求是 $k$ 的东西，$p_n\in[0,1)$，故题目实际在求符合条件的 $a$ 序列个数：$\forall a_i\in[0,1)$，$(\sum a_i)\in[k-1,k)$。

容斥一手，实际上在求 $\forall a_i\in[0,1)$，$(\sum a_i)<k$ 的序列个数，考虑对 $a$ 前缀和得到数组 $s$，则 $s$ 应是 $[0,k)$ 的 $n$ 个随机数，满足从小到大排后相邻相差小于 $1$。

先考虑求 $[0,k)$ 的随机数选出 $n$ 个小于 $k$ 的数和还是小于 $k$ 的概率是 $\frac {k^n}{n!}$（$n!$ 用来去重，因为前缀和是递增的），所以如果指定 $i$ 个数 $\ge 1$，其余数正常的话，方案数是 $\binom n i\times (k-i)^n\times \frac 1 {n!}$，所以容斥下来结果就是 $\frac 1 {n!}\times \left(\displaystyle\sum_{i=0}^{k-1}(-1)^i\binom n i(k-i)^n\right)$。

记上式为 $f(n,k)$，则答案为 $f(n,k)-f(n,k-1)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1e9+7;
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
int fac[100010],ifac[100010];
inline int C(int n,int m)
{
	return fac[n]*ifac[m]%mod*ifac[n-m]%mod;
}
inline int solve(int n,int k)
{
	int ans=0;
	for(int i=0,f=1;i<k;i++,f=-f) ans+=C(n,i)*qpow(k-i,n)*f%mod,ans+=mod,ans%=mod;
	return ans;
}
signed main()
{
	int n,k;
	cin>>n>>k;
	fac[0]=ifac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	ifac[n]=qpow(fac[n],mod-2);
	for(int i=n-1;i;i--) ifac[i]=ifac[i+1]*(i+1)%mod;
	cout<<(solve(n,k)-solve(n,k-1)+mod)%mod;
}
