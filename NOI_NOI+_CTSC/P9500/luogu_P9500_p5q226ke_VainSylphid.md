搞笑大猩猩做法。

首先在首尾各放一个 $1$ 满足无前导 $0$，从 $a,b$ 中减掉贡献。

考虑取一些连续段满足正着是 $mod$ 的倍数，倒着是 $2^k$，我们直接从小到大枚举 $mod$ 的倍数，设为 $x\times mod$，然后为了每个数占据的位置独立再乘上 $10^{20k+1}$，判断 $\text{rev}(x\times mod)\times 10^{20k+1}$ 是否等于 $2^k$ 即可。这个 $x$ 的范围不太有保障，但是直接硬打表不需要很久就能跑出来（可能对于正赛还是比较久，但是有办法优化），最大是不超过 $5\times 10^9$ 的。

然后拆位就行了。这种方法的长度下界是 $2\log_{2}V(\log_{10}V+\log_{10}mod)$ 的，没有优势，优势是打表以后时间复杂度几乎变成滚木（ $O(\log^2V)$）。

打表的时候 $\text{rev}$ 可以写个预处理到 $V^{\frac{1}{3}}$ 然后劈成三半。实际上好像还可以做类似于 BSGS 的工作，枚举的时候看看和 $2^k$ 的差是否在已经枚举过的集合里，但是我懒了。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll mod = 998244353;
ll ht[30] = {
150229127,
2241025844,
371929528,
904589902,
32483781,
1692239611,
3393251276,
778644334,
901525962,
1954315992,
4058251,
2162093309,
1259202891,
569802413,
1047108262,
3630303824,
1350373346,
4351036136,
541792368,
4865001,
793773606,
2299625428,
168137913,
269858587,
687397729,
1152025062,
969495682,
146485627,
4774005848,
1308996095
};
ll T,C,ta,tb,a,b,n = 1666,th[25],ans[2005],pw[2005];
void solve()
{
	scanf("%lld%lld",&ta,&tb);
	memset(ans,0,sizeof ans),ans[0] = ans[n] = 1;
	a = (ta - 1 - pw[n] + mod) % mod;
	b = (tb - 1 - pw[n] + mod) % mod;
	for(ll i = 0;i < 30;i++)
	{
		
		if((a >> i) & 1)
		{
			ll tmp = ht[i] * mod,tp = 0;
			while(tmp) th[++tp] = tmp % 10,tmp /= 10;
			for(ll j = 1 + i * 20,k = tp;k;j++,k--)
				ans[j] = th[k];
		}
		if((b >> i) & 1)
		{
			ll tmp = ht[i] * mod,tp = 0;
			while(tmp) th[++tp] = tmp % 10,tmp /= 10;
			for(ll j = n - 1 - i * 20,k = tp;k;j--,k--)
				ans[j] = th[k];
		}
	}
	for(ll i = n;i >= 0;i--)
		printf("%lld",ans[i]);
	printf("\n");
}
int main()
{
	scanf("%lld%lld",&T,&C);
	pw[0] = 1;
	for(ll i = 1;i <= 2001;i++) pw[i] = pw[i - 1] * 10 % mod;
	while(T--) solve();
	return 0;
}
```
