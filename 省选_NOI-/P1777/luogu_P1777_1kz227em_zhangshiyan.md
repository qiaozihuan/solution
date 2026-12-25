# P1777 帮助
[R179778418 记录详情](https://www.luogu.com.cn/record/179778418)

## Main Idea
问题求从书架上取出 $k$ 本书再放入，求最大化书架上连续相同高度的段数。

## Solution
### 思路
对于取出来的书，如果在没取出来的书中出现了同样高度，肯定是塞到一起最优，这样就不会增加混乱度。

如果在没取出来的书中没有出现了同样高度，就塞到整堆书最后，同时把同样高度的书塞到一起。

这样的话，每种状态的混乱度就为没取出的书的混乱度加取出的书在未取出的书中没出现过的高度的种类数（因为相同高度的书塞在一起只加 $1$）。

### 状态
又注意到每本书的高度是 $25$ 到 $32$ 间的整数，高度差不会超过 $8$，设 $h_i$ 为每本书的的高度减 $25$ 所以考虑用状态压缩动态规划。

再考虑转移时需要用到哪些状态。

1. 首先第一维决策到哪本书和第二维已经取出那本书肯定要有。

1. 在算不取出的书的混乱值时还要知道前面一本不取的书的高度。

1. 而最后放书时增加的混乱度与前面不取的书的种类有关，那么这也要定义到状态里面。

所以设状态 $dp_{i,j,k,l}$ 为选到第 $i$ 本书，不取的书的高度种类的状压状态是 $j$，已经取了 $k$ 本书，不取的书的最后一本高度是 $l$，**不取的书**的最小混乱度。

### 初始化
注意由于初始状态不好定义，对于第一本不取的书直接赋值，$dp_{i+1,1 \operatorname{shl} h_{i+1},i,h_{i+1}} \gets 1(i \le k)$。

### 转移
考虑到取书和放书是相对独立的两个操作，可以分开讨论。

不取第 $i+1$ 本书：$dp_{i+1,j \cup \{1 \operatorname{shl} h_{i+1}\},k,h_{i+1}} \gets \min (dp_{i+1,j \cup \{1 \operatorname{shl} h_{i+1}\},k,h_{i+1}}, dp_{i,j,k,l}+(l != h_{i+1}))$。

取第 $i+1$ 本书：$dp_{i+1,j,k+1,l} \gets \min( dp_{i+1,j,k+1,l},dp_{i,j,k,l}$)。

### 答案
最后，对于每个最终的状态，还要加上取出的书造成的混乱度：$ans \gets \min(ans,dp_{n,j,k,l}+cnt_{S \oplus j})$。

其中，$S$ 为所有书的高度种类的状压状态。$cnt_{i}$ 为 $i$ 二进制中 $1$ 的个数。

### 优化
所以最终的时间复杂度是 $O(n \times 2 ^ h \times k \times h)$，刚好可以过，但是会超空间限制，怎么办呢？肯定是用滚动数组来优化空间复杂度。

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

inline ll read()
{
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9')
	{
		if(c == '-') f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9')
	{
		x = (x << 1) + (x << 3) + c - '0';
		c = getchar();
	}
	return x * f;
}

ll n, k;
ll a[505];
ll cnt[(1 << 8) + 5];
ll dp[2][(1 << 8) + 5][105][10];

int main()
{
	ll n, kkk;
	ll ca = 0;
	while(cin >> n >> kkk && n != 0 && kkk != 0)
	{
		memset(dp, 0x3f, sizeof(dp));
		for(ll i = 1; i < (1 << 8); i++)
		{
			cnt[i] = cnt[i & (i - 1)] + 1;
		}
		ll S = 0;
		for(ll i = 1; i <= n; i++)
		{
			a[i] = read();
			a[i] -= 25;
			S |= (1 << a[i]);
		}
		ll cur = 0;
		for(ll i = 1; i <= n; i++)
		{
			cur ^= 1;
			memset(dp[cur], 0x3f, sizeof(dp[cur]));
			if(i - 1 <= kkk)
			{
				dp[cur][1 << a[i]][i - 1][a[i]] = 1;
			}
			for(ll j = 1; j <= (1 << 8) - 1; j++)
			{
				for(ll k = 0; k <= kkk; k++)
				{
					for(ll l = 0; l < 8; l++)
					{
						dp[cur][j | (1 << a[i])][k][a[i]] = min(dp[cur][j | (1 << a[i])][k][a[i]], dp[cur ^ 1][j][k][l] + (l != a[i])) ;
						dp[cur][j][k + 1][l] = min(dp[cur][j][k + 1][l], dp[cur ^ 1][j][k][l]) ;
					}
				}
			}
		}
		ll ans = 1e9;
		for(ll i = 0; i < (1 << 8); i++)
		{
			for(ll j = 0; j <= kkk; j++)
			{
				for(ll l = 0; l < 8; l++)
				{
					ans = min(ans, dp[cur][i][j][l] + cnt[S ^ i]);
				}
			}
		}
		printf("Case %lld: %lld\n\n", ++ca, ans);
	}
	return 0;
}
```
