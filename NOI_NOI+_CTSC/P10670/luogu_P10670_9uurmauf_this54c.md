为啥题解区稀里糊涂出来一个 $\mu$ 了。实际上对于形如 $\sum [\gcd=k]$ 的式子，我们可以不利用莫反直接以 $O(V\ln V)$ 的时间复杂度预处理。

题目中说输入一个实数，但是由于是除法下取整，所以你一开始直接把 $x$ 当作下取整以后的整数来做是一样的。证明略。

这个整除无论怎么整除分块都没啥道理，考虑经典等式。

$$ \lfloor \frac{a}{b} \rfloor = \frac{a-(a \bmod b)}{b} $$

证明显然，$a\bmod b$ 的部分会被整除掉，所以减去即可。

那么对于本题类似，我们分为两部分来做。

首先，$\sum_{n=1}^{N}\sum_{m=1}^{M}\sum_{k=0}^{m-1}\frac{nk+x}{m}$ 这部分改成枚举 $m$ 的形式，就是自然数前缀和的形式，预处理或者直接算即可。

着重考虑以下式子。

$$ \sum_{m=1}^{M}\sum_{n=1}^{N}\sum_{k=0}^{m-1}\frac{(nk+x)\bmod m}{m} $$

先考虑固定 $n,m$。

观察到，$k$ 实际上取遍了整个 $[0,m)$。

这个过程实际上可以看作在一个长度为 $m$ 环上，每次步长为 $n$，走 $m$ 步。

这么说比较直观，而根据裴蜀定理，这样走实际上等同于每次步长为 $\gcd(n,m)$ 的走，走 $m$ 步。同时，每个点都被经过了 $\gcd(n,m)$ 次，总共有 $\frac{m}{\gcd(n,m)}$ 个点。

由于我们有一个 $+x$ 这个部分。我们钦定起始点是所有点中最小的那一个，这就意味着我们不需要跨过这个环从 $m-1$ 走向 $0$ 的边。换句话说，从这里开始枚举，我们就不用处理 $\bmod m$ 了。显然我们每次往前倒退 $\gcd(n,m)$ 长度，最终会退回到 $x\bmod \gcd(n,m)$。

改写一下式子形式，由于这里不会越过 $m$，可以拆掉 $m$ 了。

$$ \sum_{k=0}^{m-1}\frac{(nk+x)\bmod m}{m} = \frac{\gcd(n,m)}{m}\sum_{i=0}^{\frac{m}{\gcd(n,m)}-1} i\gcd(n,m)+(x\bmod \gcd(n,m)) $$

前面部分是等差数列求和，后面部分是常数，于是我们式子变成如下形式。

$$ \frac{\gcd(n,m)}{m}(\frac{(m-\gcd(n,m)(\frac{m}{\gcd(n,m)}))}{2}+\frac{m (x\bmod \gcd(n,m))}{\gcd(n,m)}) = \frac{m-\gcd(n,m)}{2} + (x\bmod \gcd(n,m)) $$

到这里已经够简洁了，这个式子显然只跟 $\gcd(n,m)$ 的值有关，也就是说我们可以转变枚举方向，枚举 $d$ 并计算 $\gcd(n,m)=d$ 的个数。

由于我们需要预处理所有 $d$ 的答案，于是选择进行单步容斥。我们先处理如下数组。

$$b_d=\sum_{d|\gcd(n,m)}=\sum_{d|n,d|m}=\sum_{d|n}\sum_{d|m}=\lfloor \frac{n}{d} \rfloor \lfloor \frac{m}{d} \rfloor$$

然后我们考虑 $a_d=\sum_{d=\gcd(n,m)}$。显然，对于一个 $b_d$，它计算了所有 $\gcd$ 是 $d$ 的倍数的答案，也就是 $b_d=\sum_{d|p} a_p$。换句话说，$a_d=b_d-\sum_{d|p,d\neq p} a_p$。所以我们只需要倒着枚举 $d$，计算完了 $(d,V]$ 的答案之后用 $b_d$ 减去是 $d$ 的倍数的 $a_p$ 即可。

没有莫反预处理 $\mu$ 的部分，即使附带空格，也只有不到 $1KB$ 的代码。

```cpp
#include <bits/stdc++.h>
#define N 500010
#define int long long
#define mod 998244353
#define inv2 499122177
using namespace std;
int n, m, x, mx;
int p[N], d[N];
int ans;
int inv[N];
signed main()
{
	cin >> n >> m >> x, mx = max(n, m);
	inv[1] = 1;
	for (int i = 1; i <= mx; i++) p[i] = (p[i - 1] + i) % mod;
	for (int i = 2; i <= m; i++) inv[i] = (mod - mod / i) * inv[mod % i] % mod;
	for (int i = 1; i <= m; i++) ans = (ans + n * x + p[n] * p[i - 1] % mod * inv[i]) % mod;
	for (int i = m; i; i--)
	{
		d[i] = (n / i) * (m / i) % mod;
		for (int j = i + i; j <= m; j += i) d[i] = (d[i] - d[j] + mod) % mod;
	}
	ans = (ans - n * p[m] % mod * inv2 % mod + mod) % mod;
	for (int i = 1; i <= m; i++) ans = (ans - x % i * d[i] % mod + mod + i * d[i] % mod * inv2 % mod) % mod;
	cout << ans;
	return 0;
}
```
