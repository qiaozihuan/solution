# P14367 [JOISC 2018] 帐篷 / Tents 题解

[题目传送门](https://www.luogu.com.cn/problem/P14367)。

这是一篇**纯**计数题解！

## 题意

称一个元素被限制了，当且仅当存在另一个元素在其同一行或同一列。

每个元素只能被限制一次，被限制后只有 $1$ 种状态，否则有 $4$ 种。

求状态总数。

## 思路

发现不被限制当且仅当每行每列有且仅有一个元素，有限制的话再在其它地方加元素。

枚举满足“**每行每列有且仅有一个**”的元素的个数 $i$，再枚举有 $j$ 个元素被限制了。（注意此时元素总数为 $i+j$。）

- 考虑每行每列有且仅有一个的怎么算方案数，显然是 $\binom n i\binom m i i!$。

- 考虑把这些元素占据的 $i\times i$ 个位置拼在一起直接移到左上角，显然是可以这样做的，便于思考。

- 此时考虑一个元素如果被限制了，限制它的那个元素能放在哪？显然是 $(n-i)+(m-i)$。

- 考虑再限制一个元素，由于“**上一个限制别人的元素**”已经选走了一个位置了，又因为这个元素与“**上一个限制别人的元素**”不能互相限制，所以只能有 $(n-i)+(m-i)-1$ 种选法。

- 以此类推，限制 $j$ 个元素，方案数是：

$$\begin{aligned}
&(n+m-2i)(n+m-2i-1)\cdots(n+m-2i-j+1)\\
=&\dfrac{(n+m-2i)!}{(n+m-2i-j)!}=\binom{n+m-2i}{j}j!
\end{aligned}$$

- 1. 没被限制的元素有 $4$ 种状态，所以还要乘 $4^{i-j}$；
  3. 要选择哪些被限制了，还要乘 $\binom i j$；
  4. 然后直接算会算重，因为两个互相限制的元素，会在两个位置分别算一次，这样就多算了一次，因此乘上 $\dfrac1{2^j}$。

做完了，总式子为：

$$\sum_{i=1}^{\min\{n,m\}}\binom n i\binom m i i!\left(\sum_{j=0}^{i}\binom i j \binom{n+m-2i}j j!\times 4^{i-j}\times \dfrac1{2^j}\right)$$

直接做就是 $O(\min\{n,m\}^2)$ 的。

## AC 代码

预处理阶乘和组合数，以及 $4^k$ 和 $\dfrac 1 {2^k}$ 能 $O(\min\{n,m\}^2)$，但是我比较懒，代码是 $O(\min\{n,m\}^2\log)$ 的。

注意组合数要预处理到 $n+m$，因此数组要开两倍。

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
#define int long long
int in()
{
	int k=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=6010,mod=1e9+7;
int invf[N],jc[N];
void init(int n)
{
	invf[0]=invf[1]=1,jc[0]=1;
	for(int i=2;i<=n;i++)invf[i]=(mod-mod/i)*invf[mod%i]%mod;
	for(int i=1;i<=n;i++)jc[i]=jc[i-1]*i%mod,invf[i]=invf[i-1]*invf[i]%mod;
}
int C(int n,int m)
{
	if(n<m)return 0;
	return jc[n]*invf[m]%mod*invf[n-m]%mod;
}
int ksm(int a,int b)
{
	int res=1;
	for(;b;a=a*a%mod,b>>=1)if(b&1)res=res*a%mod;
	return res;
}
signed main()
{
	int n=in(),m=in(),ans=0;
	init(n+m);
	for(int i=1;i<=min(n,m);i++)
	{
		int cnt=C(n,i)*C(m,i)%mod*jc[i]%mod;
		int sum=0;
		for(int j=0;j<=i;j++)
			sum=(sum+C(i,j)*C(n-i+m-i,j)%mod*jc[j]%mod*ksm(4,i-j)%mod*ksm(ksm(2,mod-2),j)%mod)%mod;
		ans=(ans+cnt*sum%mod)%mod;
	}
	out(ans);
	return 0;
}
```
