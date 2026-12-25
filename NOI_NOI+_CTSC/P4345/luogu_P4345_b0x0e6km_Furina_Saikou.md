这道题代码无难度，难就难在推式子。

# 思路

简化题意：给定两个整数 $n,k$，求 $\displaystyle\sum_{i=0}^kC_n^i\bmod{2333}$。

看到这巨大的数据范围加上组合数，不难想到跟 Lucas 定理有关，因为 $2333$ 是素数，所以不需要用 exLucas 来做。

设题目要求的是 $F_n^k$，则有

$$
\displaystyle\begin{aligned}F_n^k&=\sum_{i=0}^kC_n^i\\&=\sum_{i=0}^kC_{n/p}^{i/p}\times C_{n\bmod p}^{i\bmod p}\end{aligned}
$$

看到这个 $n/p$ 和 $n\bmod p$，不难想这其实就是整除分块，我们将式子拆成 $k/p-1$ 个整块和剩下的一块，则式子

$$
\displaystyle\begin{aligned}
&=\sum_{i=0}^{k/p-1}(C_{n/p}^i\times\sum_{j=0}^{p-1}C_{n\bmod p}^j)+C_{n/p}^{k/p}\times \sum_{i=0}^{k\bmod p}C_{n\bmod p}^i
\\&=\sum_{i=0}^{k/p-1}C_{n/p}^i\times\sum_{i=0}^{p-1}C_{n\bmod p}^i+C_{n/p}^{k/p}\times \sum_{i=0}^{k\bmod p}C_{n\bmod p}^i
\\&=F_{n/p}^{k/p-1}\times F_{n\bmod p}^{p-1}+C^{k/p}_{n/p}\times F^{k\bmod p}_{n\bmod p}
\end{aligned}
$$

于是我们就可以递归的解决这个问题，当 $n,k$ 都小于 $p$ 时，因为 $p$ 只有 $2333$ 所以直接预处理组合数与前缀和即可。

```cpp
#include<cstdio>
#define int long long
const int p=2333;
int t,n,k,c[p+1][p+1],sum[p+1][p+1];
int lucas(int n,int m)
{
	return !m||n==m?1:lucas(n/p,m/p)*c[n%p+1][m%p+1]%p;
}
int F(int n,int k)
{
	return n<p?sum[n+1][k+1]:(F(n/p,k/p-1)*F(n%p,p-1)%p+lucas(n/p,k/p)*sum[n%p+1][k%p+1]%p)%p;
}
signed main()
{
	scanf("%lld",&t);
	++t;
	c[1][1]=1;
	for(int i=2;i<=p;++i)for(int j=1;j<=i;++j)c[i][j]=(c[i-1][j]+c[i-1][j-1])%p;
	for(int i=1;i<=p;++i)for(int j=1;j<=p;++j)sum[i][j]=(c[i][j]+sum[i][j-1])%p;
	while(--t)
	{
		scanf("%lld%lld",&n,&k);
		printf("%lld\n",F(n,k));
	}
	return 0;
}
```
