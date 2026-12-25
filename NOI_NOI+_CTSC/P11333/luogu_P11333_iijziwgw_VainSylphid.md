有点好玩但不多的题。

考虑 dp，在确定连续段时计算这一段对它自己以及后面所有人的贡献，这些贡献是与后面怎么分段无关的。容易写出转移方程：

$$f_i\leftarrow \min(f_j+(n-j)\times\max_{j+1\leq p\leq i}T_p)$$

这样就可以 $O(n^2)$ dp 了。

这个 $\max$ 看上去很难处理，我们试着贪心一下把它去掉。你发现，如果说我们分出了一个连续段 $[l,r]$，此时 $M_k=\max_{l\leq p\leq r}T_p$，如果 $T_{r+1}\leq M_k$，那么我们把 $T_{r+1}$ 也分到这一段来，下一段的最大值 $M_{k+1}$ 以及下一段贡献的人数 $(n-r)$ 都只变小不变大。

因此，我们分段的时候，每一段的最后一个人 $T_p$ 一定是整个 $T$ 序列的前缀最大值。我们把所有不是前缀最大值的人，全部绑到它左边的第一个前缀最大值的人身上。那么我们得到了一个新序列，序列中的第 $i$ 个位置代表了 $C_i$ 个人，等待时间为 $M_i$。

记 $S_i=\sum\limits_{p=1}^i{C_i}$，此时我们进行分段，最大值就是每一段的最后一个 $M_i$ 了。我们写出新的转移：

$$f_i\leftarrow \min(f_j+(S_n-S_j)\times M_i)$$

$$f_i\leftarrow \min(f_j-S_j\times M_i)+S_n\times M_i$$

这个 dp 显然可以直接斜率优化，[你还没学过的话](https://oi-wiki.org/dp/opt/slope/)，先做[模板题](https://www.luogu.com.cn/problem/P3195)吧。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define ld long double
using namespace std;
ll n,t[1000005],pos,s[1000005],m[1000005],Q[1000005],dp[1000005];
ll Y(ll i)
{
	return dp[i];
}
ll X(ll i)
{
	return s[i];
}
ll slope(ll i,ll j)
{
	return (ld)(Y(j) - Y(i)) / (X(j) - X(i));
}
int main()
{
	scanf("%lld",&n);
	for(ll i = 1;i <= n;i++)
	{
		scanf("%lld",&t[i]);
		if(t[i] > m[pos])
			pos++,s[pos] = s[pos - 1] + 1,m[pos] = t[i];
		else
			s[pos]++;
	}
	ll ql = 1,qr = 1;
	for(ll i = 1;i <= pos;i++)
	{
		while(ql < qr && slope(Q[ql],Q[ql + 1]) < m[i])
			ql++;
		dp[i] = dp[Q[ql]] + m[i] * (s[pos] - s[Q[ql]]);
		while(ql < qr && slope(Q[qr - 1],Q[qr]) > slope(Q[qr - 1],i))
			qr--;
		Q[++qr] = i;
	}
	printf("%lld\n",dp[pos]);
	return 0;
}
```
