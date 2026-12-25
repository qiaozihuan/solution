[题目链接](https://www.luogu.com.cn/problem/P4963)



------------
题目大意：先从 $1$ 到 $n$ 之间选一个数，然后：


> 设现在已经使用了的颜料编号构成的集合为 $A$，若$\ \exists\ i,\ j\notin A,\ i,\ j\in [1,\ n],\gcd(A,\ i)>\gcd(A,\ j)$，那么就不能选择颜料 $j$。

根据这个，那么每次选择颜料之后的 gcd 之和就是确定唯一的。

------------

设当前 $\gcd$ 为 $x$， $x$ 的最小质因子是 $p_1$，那么下一次的 $\gcd$ 为 $\frac{x}{p_1}$ （每次取到一种 $\gcd$ 就尽量取完）。

设 $f_i$ 为当前为 $i$ 时取到的下一种 $\gcd$， $g_i$ 为从 $i$ 开始取的答案，那么就有：

$$
g_i=g_{f_i}-f_i\times \min \{ \lfloor \frac{n}{i} \rfloor,m\}+i\times\min \{ \lfloor \frac{n}{i} \rfloor ,m\}
$$

这样就可以直接用线性筛算 $f$ 和 $g$ 了，但是空间开不下，然后怎样可以不存下 $f$ 和 $g$。

然后就考虑刷表，对于 $i$，增加一个小于等于其最小质因子的质数，这样就只用开质数筛的数组了。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int p[2000001];
bool isp[10000001];
/*
int f[10000001];
long long g[10000001];
bool x12;
inline long long check(int x)
{
	long long num=0,ret=0;
	if(n/x>=m)return g[x]=1ll*x*m;
	return g[x]=g[f[x]]+(x-f[x])*(n/x);
}
*/
//被卡掉的水做法
long long ans=0;
inline void dfs(int u,long long ret)
{
	ans=max(ans,ret);
	for(int i=1;i<=p[0] and p[i]*u<=n;i++)
	{
		dfs(u*p[i],ret+(u*p[i]-u)*min(m,n/(u*p[i])));
		if(u%p[i]==0)return;
	}
	return;
}
//其实水程度差不多的做法（换了 DP 方式）
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=2;i<=n;i++)
	{
		if(!isp[i])p[++p[0]]=i;
		for(int j=1;j<=p[0] and p[j]*i<=n;j++)
		{
			isp[p[j]*i]=1;
			if(i%p[j]==0)break;
		}
	}
//	for(int i=1;i<=n;i++)ans=max(ans,check(i));
	dfs(1,m);
	printf("%lld\n",ans);
	return 0;
}
```
