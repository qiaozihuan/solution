如果 $\gcd(i, j) = 1$，从 $j$ 中取出最小质因子及其次数 $p^\alpha$，那么 $p^\alpha \nmid i + j$ 但 $p^\alpha \mid ij$，而不存在 $p^\alpha \nmid k$ 使得 $p^\alpha \mid k(i + j)$，所以 $\gcd(i, j) = 1 \Rightarrow i + j \nmid ij$。

$$
\begin{align*}
& \sum_{i = 1}^{n} \sum_{j = 1}^{i - 1} [i + j \mid ij] \\
= & \sum_{k = 1}^{n} \sum_{i = 1}^{n} \sum_{j = 1}^{i - 1} [\gcd(i, j) = k][i + j \mid ij] \\
= & \sum_{k = 1}^{n} \sum_{i = 1}^{\lfloor n / k \rfloor} \sum_{j = 1}^{i - 1} [\gcd(i, j) = 1] [k(i + j) \mid k^2ij] \\
= & \sum_{k = 1}^{n} \sum_{i = 1}^{\lfloor n / k \rfloor} \sum_{j = 1}^{i - 1} [\gcd(i, j) = 1] [i + j \mid kij] \\
= & \sum_{k = 1}^{n} \sum_{i = 1}^{\lfloor n / k \rfloor} \sum_{j = 1}^{i - 1} [\gcd(i, j) = 1] [i + j \mid k] \\
= & \sum_{i = 1}^{n} \sum_{j = 1}^{i - 1} \sum_{k = 1}^{n} \left[i \le \left\lfloor\dfrac{n}{k}\right\rfloor \right] [i + j \mid k] [\gcd(i, j) = 1] \\
= & \sum_{i = 1}^{n} \sum_{j = 1}^{i - 1} \sum_{k = 1}^{n} \left[k \le \left\lfloor\dfrac{n}{i}\right\rfloor \right] [i + j \mid k] [\gcd(i, j) = 1] \\
= & \sum_{i = 1}^{n} \sum_{j = 1}^{i - 1} [\gcd(i, j) = 1]\left\lfloor\dfrac{\lfloor n / i \rfloor}{i + j}\right\rfloor \\
= & \sum_{i = 1}^{n} \sum_{j = 1}^{i - 1} [\gcd(i, j) = 1]\left\lfloor\dfrac{n}{i(i + j)}\right\rfloor \\
= & \sum_{i = 1}^{\sqrt n} \sum_{j = 1}^{i - 1} [\gcd(i, j) = 1]\left\lfloor\dfrac{\lfloor n / i \rfloor}{i + j}\right\rfloor \\
= & \sum_{i = 1}^{\sqrt n} \sum_{j = 1}^{i - 1} \left\lfloor\dfrac{\lfloor n / i \rfloor}{i + j}\right\rfloor \sum_{d \mid i \wedge d \mid j} \mu(d) \\
= & \sum_{d = 1}^{\sqrt n} \mu(d) \sum_{i = 1}^{\lfloor \sqrt n / d \rfloor} \sum_{j = 1}^{i - 1} \left\lfloor\dfrac{\lfloor n / id \rfloor}{d(i + j)}\right\rfloor \\
= & \sum_{d = 1}^{\sqrt n} \mu(d) \sum_{i = 1}^{\lfloor \sqrt n / d \rfloor} \sum_{j = 1}^{i - 1} \left\lfloor\dfrac{\lfloor n / id^2 \rfloor}{i + j}\right\rfloor
\end{align*}
$$

枚举 $d$ 和 $i$ 的复杂度是 $O(\sqrt{n \log n})$ 的。

粗略分析对 $j$ 数论分块的复杂度：设 $\left\lfloor\dfrac{n}{id^2}\right\rfloor = x$，那么复杂度是所有 $x$ 的总和。对于 $x > \sqrt{n}$，说明 $id^2 \le \sqrt{n}$，这样的 $d$ 不会超过 $n^{1 / 4}$ 个，说明这样的 $x$ 也不会超过 $(n \log n)^{1 / 4}$ 个；对于 $x < \sqrt n$，有 $\sqrt x \le n^{1 / 4}$，所以这个算法的总复杂度不会超过 $O(n^{3 / 4} \log n)$。可以看出这个上界是非常松的。而且就算这个上界被严格卡满，也不一定过不去。

```cpp
#include <cmath>
#include <cstdio>
#include <vector>
#define int long long
const int MAXN = 5e4 + 7;
int n = 50000, ans, B, mnp[MAXN], mu[MAXN];
inline void sieve()
{
	static std::vector<int> p;
	mu[1] = 1;
	for (int i = 2, ij; i <= n; ++i)
	{
		!mnp[i] && (p.push_back(mnp[i] = i), mu[i] = -1);
		for (const int &j : p)
			if ((ij = i * j) > n)
				break;
			else if (j == mnp[i])
			{
				mnp[ij] = j;
				break;
			}
			else
				mnp[ij] = j, mu[ij] = -mu[i];
	}
}
signed main()
{
	sieve(), scanf("%lld", &n), B = sqrt(n) + 3;
	while (B * B > n)
		--B;
	for (int d = 1, res; d <= B; ++d)
	{
		if (!mu[d])
			continue;
		res = 0;
		for (int i = 1, iupb = B / d, v = n / (i * d * d); i <= iupb; ++i, v = n / (i * d * d))
			for (int l = i + 1, r = l; l <= v && r <= v && l < (i << 1); l = r + 1)
				r = std::min(v / (v / l), (i << 1) - 1), res += (r - l + 1) * (v / l);
		ans += mu[d] * res;
	}
	printf("%lld\n", ans);
	return 0;
}
// 逡巡者，壮歌唯一之顿挫
// 50
```
