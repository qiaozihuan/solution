[传送门](https://www.luogu.com.cn/problem/P3598)

做这道题打了一些草稿，感觉写得还算详细，所以就搬过来加几句话当题解了。

### 题意

给定 $x,N$ 和序列 $a_{1 \sim N}$，定义函数 $\displaystyle f(n) = \sum_i^n x^i$，求 $\text{lcm}\big(f(a_1),f(a_2),\dots,f(a_n)\big)$，其中 $1 \le N \le 100$，$2 \le x \le 10^{18}$，$0 \le a \le 10^9$。

### 思路

由于题目保证 $x \not\equiv 1 \pmod{10^9+7}$，根据等比数列求和公式，有 $\displaystyle f(n) = \sum_{i=0}^{n} x^i = \frac{x^{n+1}-1}{x-1}$。

设 $g(n) = (x-1) \cdot f(n) = x^{n+1}-1$。

根据辗转相除法，可知 $\gcd(x^n-1,x^{kn+a}-1) = \gcd\big(x^n-1,x^{kn+a}-1-x^{(k-1)n+a}(x^n-1)\big) = \gcd(x^n-1,x^{(k-1)n+a}-1)，k,a \in N_+$。

注意到 $x^n - 1$ 这个形式没有变化，而指数在进行正常的辗转相除，因此：$\gcd(x^n-1,x^m-1) = x^{\gcd(n,m)}-1$。

又有 $\text{lcm}\big(f(a_1),f(a_2),\dots,f(a_n)\big) = \frac{\text{lcm}\big(g(a_1),g(a_2),\dotsb,g(a_n)\big)}{x-1}$，考虑求出 $\text{lcm}\big(g(a_1),g(a_2),\dots,g(a_n)\big)$，再除以 $x-1$ 即可得到答案。

设可重集 $S = \{a_1 + 1,a_2 + 1,\cdots,a_n + 1\}$，根据 [min-max 反演经典结论](https://oi-wiki.org/math/combinatorics/inclusion-exclusion-principle/#min-max-%E5%AE%B9%E6%96%A5) 及 [莫比乌斯反演扩展形式](https://oi-wiki.org/math/number-theory/mobius/#%E6%8B%93%E5%B1%95%E5%BD%A2%E5%BC%8F) 可知：

$$
\begin{aligned}

\displaystyle\text{lcm}\big(g(a_1),g(a_2),\dotsb,g(a_n)\big) &= \prod_{\varnothing \subset T \subseteq S} \gcd_{i \in T}\big(g(a_i)\big)^{(-1)^{|T|-1}} \\

\displaystyle &= \prod_{\varnothing \subset T \subseteq S} (x\uarr\bigg(\gcd_{i \in T}(a_i)\bigg)-1)^{(-1)^{|T|-1}} \\

\displaystyle &= \prod_{\substack{i \in N_+ \\ \varnothing \subset T \subseteq S}} [\gcd_{w \in T}(a_w) = i](x^i-1)^{(-1)^{|T|-1}} \\

\displaystyle &= \prod_{i,j \in N_+} (x^i-1) \uarr\bigg(\mu(j)\sum_{k=1}^{m = \sum_{w=1}^{n} [ij \mid a_w]} \Big(\binom{m}{k} \cdot (-1)^{k-1}\Big)\bigg)

\end{aligned}
$$

其中 $a \uarr b =a^b$；$|S|$ 表示可重集 $S$ 中的元素个数；设有命题 $P$，$[P] = 1$ 当且仅当 $P$ 为真命题，否则 $[P] = 0$。

考虑直接算 $\displaystyle\sum_{k=1}^{m} \binom{m}{k} \cdot (-1)^{k-1}$，设 $p = \displaystyle\sum_{k=1}^{m} \binom{m}{k} \cdot (-1)^{k-1}$。

$$
\begin{aligned}

\displaystyle -p &= \sum_{k=1}^{m} \binom{m}{k}\cdot (-1)^{k} \\

\displaystyle 1-p &= \sum_{k=0}^{m} \binom{m}{k} \cdot (-1)^{k} \\

1-p &= (1-1)^m \\

p &= 1-[m = 0] \\

p &= [m \ne 0]

\end{aligned}
$$

因此：

$$
\begin{aligned}

\displaystyle\text{lcm}\big(g(a_1),g(a_2),\dotsb,g(a_n)\big) &= \prod_{i,j \in N_+} (x^i-1) \uarr\bigg(\mu(j) \cdot [\exist x \in S，ij \mid x]\bigg) \\

&= \prod_{i \in N_+} (x^i-1) \uarr\bigg(\sum_{j \in N_+} \mu(j) \cdot [\exist x \in S，ij \mid x]\bigg)

\end{aligned}
$$

我们考虑枚举所有可能的 $ij$，当 $ij$ 对答案有贡献时，$ij$ 必然是 $S$ 中某个元素的因数，我们考虑求出所有满足条件的 $ij$。

由于正整数 $x$ 最多有一个大于 $x^{\frac{1}{2}}$ 的质因数，考虑线性筛求出所有比 $V^{\frac{1}{2}}$ 小的质数，再对 $a_i$ 分解质因数。又由于素数密度约为 $\frac{1}{\log V}$，对这 $n$ 个数分解质因数的复杂度约为 $O(\frac{n V^{\frac{1}{2}}}{\log V} + n \log V)$。分解完每个数的质因数，就可以不重不漏地将这个数的所有因数遍历一遍，$V$ 的因数个数量级为 $O(V^{\frac{1}{3}})$，因此将 $n$ 个数中每个数的因数遍历一遍复杂度即为 $O(n V^{\frac{1}{3}})$。

对于当前我们枚举的 $ij$，设 $p(x)$ 为 $x$ 的不同质因数个数，根据 $\mu$ 函数的定义，若 $j$ 分解质因数后存在一个质因数的次数大于 $1$，一定有 $\mu(j) = 0$，否则 $\mu(j) = (-1)^{p(j)}$。由于 $\mu(j) = 0$ 时 $(x^{i} - 1)\uarr\bigg(\mu(j) \cdot [\exist x \in S，ij \mid x]\bigg) = 1$，对答案没有贡献，因此只考虑 $\mu(j) \ne 0$ 时的 $j$ 就可以了！于是对当前的 $ij$ 分解质因数，再枚举一遍 $j$ 含有的不同质因数状态，打表可知 $\max_{i=1}^{V} p(i) = 9$，这一部分的复杂度为 $O(n V^\frac{1}{3}(\frac{V^\frac{1}{2}}{\log V} + 2^{\max_{i=1}^{V} p(i)} \log V))$ ，精细实现可以大大减少快速幂带来的常数，但还是无法摆脱它作为复杂度瓶颈。

总复杂度 $O(n V^\frac{1}{3}(\frac{V^\frac{1}{2}}{\log V} + 2^{\max_{i=1}^{V} p(i)} \log V))$，事实上，这个方法的效率相当高，最大点仅用 5ms，因为因数个数去重后会远小于上界，每次分解质因数时不可能跑满，枚举 $j$ 的质因数状态时也不可能跑满。

### Code

```cpp
#include<bits/stdc++.h>
#define __builtin_popcount bpt
#define ull unsigned long long
using namespace std;
const ull mod=1e9+7;
int n,sj,a[105],cnt,zs[32005],sl,s[400005],ns[10],cs[10];
ull x,ans=1,ny=1;
bool z[32005]={0};
ull ksm(ull x,ull y)
{
	ull sum=1;
	while(y>0)
	{
		if(y%2==1)
		{
			sum=sum*x%mod;
		}
		x=x*x%mod;
		y/=2;
	}
	return sum;
}
void dfs(int x,int now)
{
	if(x==sj+1)
	{
		sl++;
		s[sl]=now;
		return;
	}
	for(int i=0;i<=cs[x];i++)
	{
		dfs(x+1,now);
		now*=ns[x];
	}
	return;
}
void cl(int x,int gs,ull now)
{
	if(x==sj+1)
	{
		if((sj-gs)%2==1)
		{
			ny=ny*(now-1)%mod;
		}
		else
		{
			ans=ans*(now-1)%mod;
		}
		return;
	}
	cl(x+1,gs,now);
	cl(x+1,gs+1,ksm(now,ns[x]));
	return;
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>x>>n;
	for(int i=2;i<=32000;i++)
	{
		if(z[i]==0)
		{
			z[i]=1;
			cnt++;
			zs[cnt]=i;
		}
		for(int j=1;j<=cnt&&i*zs[j]<=32000;j++)
		{
			z[i*zs[j]]=1;
			if(i%zs[j]==0)
			{
				break;
			}
		}
	}
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		a[i]++;
	}
	for(int i=1;i<=n;i++)
	{
		sj=0;
		int na=a[i];
		for(int j=1;zs[j]*zs[j]<=na&&j<=cnt;j++)
		{
			if(na%zs[j]==0)
			{
				sj++;
				ns[sj]=zs[j];
				cs[sj]=0;
				while(na%zs[j]==0)
				{
					na/=zs[j];
					cs[sj]++;
				}
			}
		}
		if(na!=1)
		{
			sj++;
			ns[sj]=na;
			cs[sj]=1;
		}
		dfs(1,1);
	}
	sort(s+1,s+sl+1);
	s[0]=0;
	for(int i=1;i<=sl;i++)
	{
		if(s[i]!=s[i-1])
		{
			sj=0;
			int na=s[i],cj=1;
			for(int j=1;zs[j]*zs[j]<=na&&j<=cnt;j++)
			{
				if(na%zs[j]==0)
				{
					sj++;
					na/=zs[j];
					ns[sj]=zs[j];
					while(na%zs[j]==0)
					{
						na/=zs[j];
						cj=cj*zs[j];
					}
				}
			}
			if(na!=1)
			{
				sj++;
				ns[sj]=na;
			}
			cl(1,0,ksm(x%mod,cj));
		}
	}
	cout<<ans*ksm(ny,mod-2)%mod*ksm((x-1)%mod,mod-2)%mod;
	return 0;
}
```
