假设所有真币的质量为 $0$，假币质量为 $t$（$t>0$）。这显然与原题意不相冲突。

单次测量可能给出的结果是 $[-k,k]$ 范围中的任一整数。令第 $i$ 次测量的结果为 $a_i$，则可以用一个长为 $m$ 的结果序列 $[a_1,a_2,\dots,a_m]$ 来唯一标记一个假币袋。

然而，考察以下两个结果序列：

$$
r_1=[1,2,3]\\
r_2=[2,4,6]
$$

这两种结果序列实际上**不能被区分**。因为，对于第二种测量结果，我们无法确定假币质量为 $2$，或是 $1$，或是别的可以通过乘法得到这些整数的实数。显然，只能通过计算这些结果的**最大公因数**来得到一个估计的假币质量。

这样，问题转化为计算值域为 $[-k,k]$，长度为 $m$ 且所有非零元素的最大公因数为 $1$ 的序列数量。特别的，认为全零序列满足要求。

根据 $\mu$ 函数的定义不难写出如下计算式：

$$
\sum_{i=0}^m\binom{m}{i}2^{m-i}\sum_{l=1}^k\mu(l)\lfloor\frac{k}{l}\rfloor^{m-i}
$$

其中，算式的左半部分

$$
\sum_{i=0}^m\binom{m}{i}2^{m-i}
$$

枚举了序列中 $0$ 的数量，排列数计算了 $i$ 个 $0$ 在序列中的排布方案数。$2^{m-i}$ 的存在是因为每个非 $0$ 数都可以独立地选择正或者负，且都可以被认为是不同情况。

而算式的右半部分

$$
\sum_{l=1}^k\mu(l)\lfloor\frac{k}{l}\rfloor^{m-i}
$$

是长度为 $m-i$ 的合法正整数序列数量。通过 $\mu$ 函数的定义

$$
\sum_{d\mid n}\mu(d)=[n=1]
$$

我们可以得知上述的式子筛去了所有最大公因数不为 $1$ 的序列。

然而，在不进行任何优化的情况下，上述的式子难以在可接受的时间内进行计算。考虑优化。

调换求和顺序并合并指数相同的元素得到

$$
\sum_{l=1}^k\mu(l)\sum_{i=0}^m\binom{m}{i}(2\lfloor\frac{k}{l}\rfloor)^{m-i}
$$

不难发现对于右侧式子，将 $m-i$ 改为 $i$ 并不影响运算结果。

$$
\sum_{l=1}^k\mu(l)\sum_{i=0}^m\binom{m}{i}(2\lfloor\frac{k}{l}\rfloor)^i
$$

回忆二项式定理的意义：

$$
(a+b)^n=\sum_{i=0}^n\binom{n}{i}a^{n-i}b^i
$$

令 $a=1,b=2\lfloor\frac{k}{l}\rfloor$，不难发现上式可以被简化为

$$
\sum_{l=1}^k\mu(l)(2\lfloor\frac{k}{l}\rfloor+1)^m
$$

由此，利用线性筛，我们已经可以在 $O(k)$ 的时间内完成上式的运算。

然而，上式并不是最终答案。回忆初始的式子

$$
\sum_{i=0}^m\binom{m}{i}2^{m-i}\sum_{l=1}^k\mu(l)\lfloor\frac{k}{l}\rfloor^{m-i}
$$

发现上式认为 $i=m$ 时存在 $\displaystyle\sum_{l=1}^k\mu(l)$ 种方案，但实际上只有一种。

在输出答案前修正即可。

时间复杂度 $O(k)$。

```c++
#include <iostream>
using namespace std;
const int N = 1e6 + 10, mod = 998244353;
int m, k, idx, mu[N], pr[N], res;
bool vis[N];
inline int adm(int x, int y)
{
	return (x + y >= mod ? x + y - mod : x + y);
}
inline int fsp(int x, int y)
{
	int res = 1;
	while (y)
	{
		if (y & 1)
			res = 1ll * res * x % mod;
		x = 1ll * x * x % mod;
		y >>= 1;
	}
	return res;
}
int main()
{
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(0);
	cin >> m >> k;
	mu[1] = 1;
	for (int i = 2; i <= k; i++)
	{
		if (!vis[i])
			pr[++idx] = i, mu[i] = mod - 1;
		for (int j = 1; j <= idx and i * pr[j] <= k; j++)
		{
			vis[i * pr[j]] = true;
			if (i % pr[j] == 0)
			{
				mu[i * pr[j]] = 0;
				break;
			}
			mu[i * pr[j]] = (mu[i] ? mod - mu[i] : 0);
		}
	}
	for (int i = 1; i <= k; i++)
	{
		if (!mu[i])
			continue;
		res = (res + 1ll * mu[i] * fsp(2 * (k / i) + 1, m)) % mod;
	}
	for (int i = 1; i <= k; i++)
		res = adm(res, mod - mu[i]);
	cout << adm(res, 1) << '\n';
}
```
