所以这题的难点在哪里，暂时还没有找出来。

我们首先考虑：有多少个长度为 $m$ 的、序列中的值在 $[1,k]$ 的整数序列？

序列有着单调不降的性质，所以我们只需要考虑每个数在序列中出现了多少次。这就相当于：把 $m$ 个无区别的小球丢进 $k$ 个有区别的盒子（盒子可以为空），方案数。那么这个问题又等价于：把 $m+k$ 个无区别的小球丢进 $k$ 个有区别的盒子（盒子不能为空），方案数。设 $f_{i,j}$ 表示 $i$ 个小球丢进 $j$ 个盒子（盒子不能为空）的方案数。对于第 $i$ 个小球，它要么新开一个盒子，要么丢进一个已有的盒子，所以

$$
f_{i,j}=f_{i-1,j-1}+f_{i-1,j}
$$

但是我们注意到：

$$
\dbinom{i}{j}=\dbinom{i-1}{j-1}+\dbinom{i-1}{j}
$$

但是我们发现本题中

$$
\begin{matrix}
f_{1,1}=1\\
f_{2,1}=1&f_{2,2}=1\\
f_{3,1}=1&f_{3,2}=2&f_{3,3}=1\\
\end{matrix}
$$

然而：

$$
\begin{matrix}
\dbinom{0}{0}=1\\
\dbinom{1}{0}=1&\dbinom{1}{1}=1\\
\dbinom{2}{0}=1&\dbinom{2}{1}=2&\dbinom{2}{2}=1\\
\end{matrix}
$$

所以，$f_{i,j}=\dbinom{i-1}{j-1}$。

于是长度为 $m$ 的、序列中的值在 $[1,k]$ 的整数序列有 $s=f_{m+k,k}=\dbinom{m+k-1}{k-1}=\dbinom{m+k-1}{m}$ 种。

我们又要整出 $n$ 个这样的序列（且互不相同），所以答案是

$$
A_{s}^{n}=\prod_{i=1}^{n}(s-i+1)
$$

但是很不幸的是，$p$ 并非质数，我们怎么求 $\dbinom{m+k-1}{m}$ 呢？

我们考虑把 $m+k-1,m+k-2,\dots,k$ 和 $1,2,\dots,m$ 质因数分解，最后把分解的结果乘起来再对 $p$ 取模即可。

代码：

```cpp
#include <cstdio>
#include <unordered_map>
std::unordered_map<int, int> c; // c[i] 表示质因数分解后，i 的次数
int n = 200006, m, k, mod, sum = 1, ans = 1, cp, p[200007];
bool np[200007];
inline int qpow(int a, int b)
{
	int res = 1;
	for (; b; a = (long long)(a) * a % mod, b >>= 1)
		if (b & 1)
			res = (long long)(res) * a % mod;
	return res;
}
void work(int x, bool isneg) // isneg 表示这个数是否在分母（就是是否要被除）
{
	for (int i = 1; i <= cp && p[i] * p[i] <= x; ++i)
		while (x % p[i] == 0)
			x /= p[i], isneg ? --c[p[i]] : ++c[p[i]];
	x > 1 && (isneg ? --c[x] : ++c[x]);
}
int main()
{
	for (int i = 2; i <= n; ++i) // 埃氏筛
		if (!np[i] && (p[++cp] = i))
			for (int j = i << 1; j <= n; j += i)
				np[j] = true;
	scanf("%d%d%d%d", &n, &m, &k, &mod);
	for (int i = 1; i <= m; ++i)
		work(i, true), work(k + m - i, false); // 质因数分解
	for (std::unordered_map<int, int>::iterator iter = c.begin(); iter != c.end(); ++iter)
		sum = (long long)(sum) * qpow(iter->first, iter->second) % mod; // 计算质因数分解结果
	if (sum < n)
		return putchar('0'), 0;
	for (int i = 1; i <= n; ++i)
		ans = (long long)(ans) * (sum - i + 1) % mod;
	printf("%d", ans);
	return 0;
}
```
