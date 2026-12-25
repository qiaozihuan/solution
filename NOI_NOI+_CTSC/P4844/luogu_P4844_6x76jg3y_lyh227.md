[link](https://www.luogu.com.cn/problem/P4844)

将式子列出来，可以得到答案为：
$$\sum_{i=1}^{n}\sum_{j=1}^{n}\sum_{k=1}^{n}[ik+jk=ij][\gcd(i,j,k)=1]$$
$$=\sum_{i=1}^{n}\sum_{j=1}^{n}\sum_{k=1}^{n}[(i+j)k=ij][\gcd(i,j,k)=1]$$
我们发现 $(i+j)k=ij$ 的 $(i,j,k)$ 个数等于 $i+j\mid ij$ 的 $(i,j)$ 个数，所以变为：
$$\sum_{i=1}^{n}\sum_{j=1}^{n}[i+j\mid ij][\gcd\left(i,j,\frac{ij}{i+j}\right)=1]$$
令 $g=\gcd(i,j)$，设 $i=ag,j=bg$，则我们将枚举中的条件推理一下可得：
$$\begin{matrix}i+j\mid ij\Rightarrow ag+bg\mid abg^2\Rightarrow a+b\mid abg&(11.0)\end{matrix}$$
$$\begin{matrix} \gcd\left(i,j,\frac{ij}{i+j}\right)=1\Rightarrow \gcd\left(ag,bg,\frac{abg}{a+b}\right)=1\Rightarrow  g\perp\frac{abg}{a+b}&(11.1)\end{matrix}$$

因为 $a\perp b$，可得 $a+b\perp a$ 且 $a+b\perp b$，所以：

$$
\begin{matrix}a+b\perp ab & (11.2) \end{matrix}$$

由 $(11.0)$ 和 $(11.2)$，可得 $a+b\mid g$。

由 $(11.1)$ 和 $(11.2)$，可得 $g\mid a+b$。

综上，原条件是 $a+b=g$ 的充分条件。

类似的，容易证明必要性，所以原条件等价于 $a+b=g$，此时我们就可以回到那个式子了，答案变为：
$$\sum_{g=1}^{\sqrt{2n}}\sum_{a=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\sum_{b=1}^{\left\lfloor\frac{n}{g}\right\rfloor}[a+b=g][a\perp b]$$

用 $\epsilon$ 换掉 $[a\perp b]$：

$$\sum_{g=1}^{\sqrt{2n}}\sum_{a=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\sum_{b=1}^{\left\lfloor\frac{n}{g}\right\rfloor}[a+b=g]\epsilon(\gcd(a,b))$$

$$=\sum_{g=1}^{\sqrt{2n}}\sum_{a=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\sum_{b=1}^{\left\lfloor\frac{n}{g}\right\rfloor}[a+b=g]\sum_{d\mid a,d\mid b}\mu(d)$$

调换枚举顺序：

$$\sum_{g=1}^{\sqrt{2n}}\sum_{d=1}^{\left\lfloor\frac{n}{g}\right\rfloor}\mu(d)\sum_{a=1}^{\left\lfloor\frac{n}{dg}\right\rfloor}\sum_{b=1}^{\left\lfloor\frac{n}{dg}\right\rfloor}[ad+bd=g]$$

此时我们发现只有 $d\mid g$ 时 $[ad+bd=g]$ 才可能发生，我们就可以进一步缩小枚举范围：

$$\sum_{g=1}^{\sqrt{2n}}\sum_{d\mid g}\mu(d)\sum_{a=1}^{\left\lfloor\frac{n}{dg}\right\rfloor}\sum_{b=1}^{\left\lfloor\frac{n}{dg}\right\rfloor}\left[a+b=\frac{g}{d}\right]$$

后两个求和知道 $d,g$ 是可以 $O(1)$ 算的，我们只要枚举 $d$，再枚举 $d$ 的倍数 $g$ 即可，时间复杂度 $O(\sum_{i=1}^{\sqrt{2n}}\frac{\sqrt{2n}}{i})=O(\sqrt{n}\ln n)$。

> **后两个求和怎么求**
>
> 将原式变化一下，可得 $b=\frac{g}{d}-a$，接着将 $a,b$ 的范围带入：
> $$\begin{cases}1\le \frac{g}{d}-a \le \left\lfloor\frac{n}{dg}\right\rfloor\\1\le a\le \left\lfloor\frac{n}{dg}\right\rfloor\end{cases}$$
>
> 解得：
> $$\begin{cases}\frac{g}{d}-\left\lfloor\frac{n}{dg}\right\rfloor\le a \le \frac{g}{d}-1 \\1\le a\le \left\lfloor\frac{n}{dg}\right\rfloor\end{cases}$$
> 此时即求满足上述式子的 $a$ 的个数。~~要是你还是不会那还来做这题？~~

代码如下
```cpp
#include<iostream>
#include<stdio.h>
#include<math.h>
#include<string.h>
using namespace std;
long long n,ans;
long long p[2100000],idx;
long long mu[2100000];
bool np[2100000];
void init(int n) // 线性筛
{
	mu[1]=1;
	for(int i=2;i<=n;i++)
	{
		if(!np[i])
		{
			p[++idx]=i;
			mu[i]=-1;
		}
		for(int j=1;j<=idx&&p[j]*i<=n;j++)
		{
			np[p[j]*i]=true;
			if(i%p[j]==0)
			{
				mu[i*p[j]]=0;
				break;
			}
			mu[i*p[j]]=-mu[i];
		}
	}
}
long long calc(long long d,long long g) //对于给定的 d,g 计算 a 的个数
{
	long long l=max(1ll,g/d-n/d/g),r=min(n/d/g,g/d-1);
	if(r<l) return 0;
	return r-l+1;
}
int main()
{
	init(2000000);
	scanf("%lld",&n);
	long long mx=sqrt(2*n);
	for(int i=1;i<=mx;i++) //枚举 d
	{
		for(int j=1;i*j<=mx;j++) //枚举 g
		{
			ans+=mu[i]*calc(i,i*j);
		}
	}
	printf("%lld",ans);
	return 0;
}
```
