# 前言

本题较为简单，但仍需要基础知识。

- [P3846 【模板】BSGS](https://www.luogu.com.cn/problem/P3846)。

当然，开了这道题的您应当会这个板子**及其本质**，对吧？

注：本文所有数字均为整数。

我们称 $g^x\equiv a\pmod p$ 的解（$x$）为 $a$ 在模 $p$ 意义下对 $g$ 的离散对数，在本文记作 $\ln a$。

# 题意

解方程 $g^x\equiv n\pmod p$，其中 $p$ 为质数，$g$ 为 $p$ 的原根。给定 $p,g$，有 $q$ 组对 $x$ 的询问。

$1\le g,y_i<p\le 10^9+7,1\le q\le 5\times 10^5$。

# 解

首先，我们先考虑一下如何加速 BSBS。

设块长为 $B$，其实际复杂度应当为 $O(\dfrac{p}{B}+qB)$，故最佳块长为 $O(\sqrt{\dfrac{p}{q}})$，此时时间复杂度为 $O(\sqrt{pq}+q)$。

在此之后，我们看一下本题。可以发现，直接使用上述方法理论可过，但是卡常与调块长过于繁琐，故在此寻找更优解。

由题目名称，我们先预处理 $[1,L],1<L<p$ 的离散对数值。对于询问，如果 $n\in[1,L]$，则直接输出。否则，必有 $n>L$。

注意到

$$g^ag^b\equiv g^{a+b}\pmod p$$

由费马小定理，原式等效于


$$\ln g^a+\ln g^b\equiv \ln g^ag^b\pmod {p-1}$$

所以，通过将 $n$ 转化为积和商，便可以计算其解了。

使用线性求逆元时使用的套路，令 $p=qn+r,0\le r<n$。根据前文所讨论的，$n>L$，则必有 $q\le \left \lfloor \dfrac{p}{L}\right \rfloor$。其可以转化为 $(p-1)r\equiv qn\pmod p$。根据费马小定理，有

$$\ln n\equiv\ln(p-1)+\ln r-\ln q\pmod {p-1}$$

现在，$\ln(p-1)$ 可以提前预处理（实际上，其等于 $\dfrac{p-1}{2}$），由于 $q\le \left \lfloor \dfrac{p}{L}\right \rfloor$，若令 $L=\left \lfloor \sqrt{p}\right \rfloor+1$，则可知 $\ln q$ 已经被预处理。只剩下 $\ln r$ 需要计算。可是，只能保证 $0< r<n$，此时可能无解。直接递归计算可能会超时。怎么办呢？

注意到

$$n-r\equiv(q+1)n\pmod p$$

$$\ln n\equiv \ln(n-r)-\ln(q+1)\pmod {p-1}$$

其中，$\ln(q+1)$ 已经预处理，而所求的 $\ln(n-r)$ 似乎也无法求解……？

注意到 $\min(r,n-r)\le \dfrac{n}{2}$。所以每次都取较小值递归下去，每次递归 $n$ 都减小到至多一半，故递归次数是 $\log p$  的。

于是，我们就可以使用 $O(\sqrt{Lp}+q\log p)=O(\sqrt{\sqrt{p}p}+q\log p)$ 的复杂度完成。可是预处理复杂度还是有一点高，怎么办呢？

仍然使用离散对数性质，一边线性筛，质数直接 BSGS，合数直接加即可。时间复杂度可以优化至 $O(\dfrac{p^{\frac{3}{4}}}{\log^{\frac{1}{2}}p}+q\log p)$，足以通过。

# 代码实现

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <unordered_map>
#include <bitset>
#include <cmath>

using namespace std;
const int maxn=1e5+10;
typedef long long ll;
ll p,g;
unordered_map<ll,ll> mp;
ll ksm(ll a,ll b,ll p)
{
	ll r=1ll%p;
	while(b)
	{
		if(b&1)
		{
			r=r*a%p;
		}
		a=a*a%p;
		b>>=1;
	}
	return r;
}
constexpr ll B=1500;
ll t;
ll g_1;
void BSGS_INIT()
{
	g_1=ksm(g,p-2,p);
	ll gt=ksm(g,B,p);
	ll w=1ll;
	for(ll i=0ll;i<p-1ll;i+=B)
	{
		mp[w]=i;
		w=w*gt%p;
	}
}
ll BSGS(ll a)
{	
	ll w=a;
	for(ll i=0ll;i<B;++i)
	{
		if(mp.count(w))
		{
			return mp[w]+i;
		}
		w=w*g_1%p;
	}
	return 0ll;
}

ll ans[maxn];
ll lgg(ll n)
{
	if(n<=t)
	{
		return ans[n];
	}
	ll q=p/n;
	ll r=p%n;
	if(r<n/2)
	{
		return (((p-1)/2+lgg(r)-ans[q])%(p-1)+(p-1))%(p-1);
	}
	return ((lgg(n-r)-ans[q+1])%(p-1)+(p-1))%(p-1);
}
bitset<maxn> bs;
ll Prime[maxn];
int pcnt;
int main()
{
//	p=1e9+7,g=5;
	scanf("%lld %lld",&p,&g);
	BSGS_INIT();
//	printf("?\n");
	t=sqrt(p)+1ll;
	ans[1]=0ll;
	for(ll i=2ll;i<=t;++i)
	{
		if(!bs[i])
		{
			ans[i]=BSGS(i);
			Prime[++pcnt]=i;
		}
		for(int j=1;j<=pcnt&&i*Prime[j]<=t;++j)
		{
			bs[i*Prime[j]]=1;
			ans[i*Prime[j]]=(ans[i]+ans[Prime[j]])%(p-1);
			if(i%Prime[j]==0)break;
		}
	}
//	return 0;
	int q;
	scanf("%d",&q);
	while(q--)
	{
		ll a;
		scanf("%lld",&a);
		printf("%lld\n",lgg(a));
	}
	return 0;
}
```
