居然没有题解，我来写一发。
## 思路
先观察样例，发现答案全是 $2$ 的次幂减 $1$。

以为有什么性质，发现如果 $a$ 是偶数的话，当 $x \ge p$ 的时候 $a^x \equiv 0 \pmod {2^p}$，所以只需统计 $x^a \equiv 0 \pmod {2^p}$ 的个数即可。

而 $\le p$ 的情况只需暴力即可。

接下来考虑奇数。

这种情况下没有什么数论性质可以分析了，方程本身足够离谱且无法计算余数，想到暴力。

相信方程的解数不多的情况下，想到依次计算 $2^1$，$2^2$ 到 $2^p$ 情况下的答案。

对于 $a^x \equiv x^a \pmod {2^p}$，有 $a^x \equiv x^a \pmod {2^{p-1}}$，故前者的解一定为后者的解或后者的解加上 $2^{p-1}$。每次从 $i$ 的解中暴力找出 $i+1$ 的解即可。

接下来就是信仰的事情了。
## 代码
以下为代码参考。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int t;
ll a,p,mod,ans;
set<ll> st,st1;
ll pk(ll x,ll y)
{
	ll ret=1;
	while (y)
	{
		if (y&1)ret*=x,ret%=mod;
		x*=x,x%=mod;
		y>>=1;
	}
	return ret;
}
int main()
{
	scanf("%d",&t);
	while (t--)
	{
		ans=0;
		scanf("%lld%lld",&a,&p);
		mod=(1ll<<p);
		if (a%2==0)
		{
			for (int i=1;i<=p;i++)
			{
				if (pk(a,i)==pk(i,a))ans++;
			}
			ll now=p/a;
			if (p%a!=0)now++;
			ans+=(mod/(1ll<<now))-(p/(1ll<<now));
		}
		else 
		{
			st.clear();
			st.insert(1);
			for (int i=2;i<=p;i++)
			{
				st1.clear();
				mod=(1ll<<i);
				for (ll j : st)
				{
					if (pk(a,j)==pk(j,a))st1.insert(j);
					if (pk(a,j+(1ll<<(p-1)))==pk(j+(1ll<<(p-1)),a))st1.insert(j+(1ll<<(p-1)));
				}
				st=st1;
			}
			ans=st.size();
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```
