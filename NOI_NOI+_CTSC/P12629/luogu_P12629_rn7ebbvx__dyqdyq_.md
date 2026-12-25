看到题解区大家要么侧重于讲解优化 $O(n^2)$，要么在用 $O(n^2)$ 加编译器优化在洛谷上过不去，我作为最短代码来展开说说。

首先题目要求我们求出剩余序列合法的期望，我们根据公式：$E[T] = \sum_{t\le0}P(T > t)$ 和 $P(T > t) = 1-P(T \le t)$。设剩下的气球数为 $i$ 得到我们最终要求的期望为：
$$E[T] = \sum_{i=1}^{n}(1-P_i) = n-\sum_{i=1}^{n}P_i$$

我们成功将不太好求的期望推导成了好求的期望，然后我们再认真看题，发现气球是随机爆炸的，那么等价序列是随机的且气球是顺序爆炸的（如果没发现的可以手玩几组样例，这里就不证明了）。所以题目就转化为：对于原串每个长度为 $i$ 的子序列合法的概率是多少。

下面就简单了，这是一个很典的计数问题，我们只需求出长度为 $i$ 的合法子序列个数，这里有一个很显然的性质，合法子序列的任意子序列都合法，所以设 $f[0/1/2][i]$ 为选出 $i$ 个气球，结尾分别为蓝，黄，红的合法子序列数量，转移很显然为：$f[0][j] = f[0][j] + f[0][j - 1]$，$f[1][j] = f[1][j] + f[0][j - 1] + f[1][j - 1]$，$f[2][j] = f[2][j] + f[0][j - 1] + f[1][j - 1] + f[2][j - 1]$。对于每一个新加入的气球，都要向前枚举 $j$ 转移状态。对于每个长度 $i$ 概率就是：
$$P_i = \frac{f[0][i] + f[1][i] + f[2][i]}{\binom{n}{i}}$$
答案就是：
$$E[T] = n - \frac{1}{n!}\sum_{i = 1}^{n}(f[0][i] + f[1][i] + f[2][i]) \times (n - i)! \times i!$$

直接做一定是 $O(n ^ 2)$，如果我是大神一定会用一些方法来优化转移了，但是我是区区，所以我仔细观察了时限为 $15s$。而且 $n \le 2\times10^5$。我说不一定过不了，我选择卡卡常。首先发现每次更新贡献时没必要从 $i$ 一直枚举到 $1$，只需统计当前位置之前的蓝色气球与黄色气球数为 $cnt1$ 和 $cnt2$，在转移蓝色气球时，只需将上界设为 $cnt1$，黄色气球上界为 $cnt1 + cnt2$，红色还是 $i$，可是还是有点卡，这里介绍一个取模小技巧，我们发现最多有四个数相加，所以总和不会超过 $4 \times mod$，我们可以先判断其是否大于 $2 \times mod$，取一次模数，再对 $mod$ 取模，这样甚至只用了一半的时间，详见代码。~~注意到题解区那位是改了编译器参数的，但洛谷不支持。~~

code：

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
using namespace std;
const int maxn = 2e5 + 10;
const uint mod = 998244353,mod2 = mod * 2u;
inline uint qpow(int a,int b)
{
	uint res = 1;
	while(b)
	{
		if(b & 1u)
		{
			res = (ull)res * a % mod;
		}
		a = (ull)a * a % mod;
		b >>= 1;
	}
	return res;
}
uint fac[maxn],inv;
inline void init(int n)
{
	fac[0] = 1;
	for(int i = 1;i <= n;i++)
	{
		fac[i] = (ull)fac[i - 1] * i % mod;
	}
	inv = qpow(fac[n],mod - 2);
}
uint a[maxn],b[maxn],c[maxn];
char s[maxn];
inline uint re2(uint x) 
{
	return x >= mod ? x - mod : x;
}
inline uint re4(uint x) 
{
	if (x >= mod2)
		x -= mod2;
	return re2(x);
}
signed main()
{
	scanf("%s",s + 1);
	int n = strlen(s + 1);
	init(n);
	a[0] = 1;
	int cnt1 = 0,cnt2 = 0,cnt3 = 0;
	for(int i = 1;i <= n;i++)
	{
		if(s[i] == 'B')
		{
			cnt1 ++;
			cnt2 ++;
			for(int j = cnt1;j >= 1;j--)
			{
				a[j] = re2(a[j] + a[j - 1]);
			}
		}
		else if(s[i] == 'Y')
		{
			cnt2 ++;
			for(int j = cnt2;j >= 1;j--)
			{
				b[j] = re4(b[j] + a[j - 1] + b[j - 1]);
			}
		}
		else
		{
			for(int j = i;j >= 1;j--)
			{
				c[j] = re4(c[j] + a[j - 1] + b[j - 1] + c[j - 1]);
			}
		}
	}
	uint ans = 0;
	for(int i = 1;i <= n;i++)
	{
		uint sum = re4(a[i] + b[i] + c[i]);
		uint res = (ull)sum * fac[i] % mod;
		res = (ull)res * fac[n - i] % mod;
		ans = re2(ans + res);
	}
	ans = (ull)ans * inv % mod;
	ans = re2((uint)n + mod - ans);
	cout << ans << "\n";
	return 0;
}
```
