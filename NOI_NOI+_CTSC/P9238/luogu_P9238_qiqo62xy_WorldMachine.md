这个东西有点牛啊，刷新认知了。

从左往右考虑每个硬币 $n$，若 $n$ 朝下就把 $n$ 的所有倍数翻转，手玩一下发现恰会在无平方因子数处操作，考虑证明。

用数学归纳法，设 $n=p_1^{c_1}\dots p_k^{c_k}$ 以前均满足上述条件，若 $n$ 为无平方因子数，则 $n$ 已经在之前被翻了 $2^k-1$ 次，这是奇数，因此 $n$ 一定会翻一次；若 $n$ 不是，则被翻了 $2^k$ 次，这是偶数，因此 $n$ 一定不会翻。边界情况 $n=1$ 显然成立。

因此有答案为 $\sum\limits_{i=1}^n\mu^2(i)$，这个东西我之前只知道有 $\mathcal O(n^{2/3})$ 的杜教筛做法，但事实上还能够更优。

考虑换种方式描述“无平方因子”，对于 $n=p_1^{c_1}\dots p_k^{c_k}$，令 $m=p_1^{\lfloor c_1/2\rfloor}\dots p_k^{\lfloor c_k/2\rfloor}$，那么 $\mu^2(n)=[m=1]=\sum\limits_{d\mid m}\mu(d)=\sum\limits_{d^2\mid n}\mu(d)$，由此可得：
$$
\sum_{i=1}^n\mu^2(n)=\sum_{i=1}^n\sum_{d^2\mid i}\mu(d)=\sum_{d=1}^{\lfloor\sqrt n\rfloor}\mu(d)\left\lfloor\dfrac{n}{d^2}\right\rfloor
$$
直接枚举 $i$ 计算即可做到 $\mathcal O(\sqrt n)$ 的时间复杂度。

考虑进一步优化，这是一个整除分块的形式，对于左端点 $l$，其对应段的值为 $\left\lfloor\dfrac{n}{l^2}\right\rfloor$，其对应右端点为 $r=\left\lfloor\sqrt{\left\lfloor\dfrac{n}{\lfloor n/l^2\rfloor}\right\rfloor}\right\rfloor$，更广义的情况可以看 [oi-wiki](https://oi-wiki.org/math/number-theory/sqrt-decomposition/#%E4%BB%BB%E6%84%8F%E6%8C%87%E6%95%B0%E6%95%B0%E8%AE%BA%E5%88%86%E5%9D%97)。

这样分块只会有 $\mathcal O(n^{1/3})$ 段（考虑分 $i\le n^{1/3}$ 和 $i>n^{1/3}$ 讨论），对于每一段采用杜教筛计算 $\mu$ 的前缀和，考虑分析复杂度。

我们会在整除分块的每个 $r$ 处调用杜教筛，类似普通整除分块的分析，分 $r\le n^{1/3}$ 和 $r>n^{1/3}$ 讨论，有 $r\in\left\{1,2,\dots,n^{1/3},\left\lfloor\sqrt{\left\lfloor\dfrac{n}{n^{1/3}}\right\rfloor}\right\rfloor,\left\lfloor\sqrt{\left\lfloor\dfrac{n}{n^{1/3}+1}\right\rfloor}\right\rfloor,\dots,\lfloor\sqrt n\rfloor\right\}$，预处理 $\le n^a$（要求 $a\ge\dfrac13$）的 $\mu$ 的前缀和，这样仅会在 $r>\sqrt{\left\lfloor\dfrac{n}{n^{1-2a}}\right\rfloor}\approx\dfrac{\sqrt n}{n^{1/2-a}}$ 时递归处理，使用积分估计复杂度：
$$
\int\sqrt{\dfrac{\sqrt{n}}x}\text{d}x=2n^{1/4}\sqrt x\Rightarrow \int_1^{n^{1/2-a}}\sqrt{\dfrac{\sqrt{n}}x}\text{d}x=\mathcal O(n^{(1-a)/2})
$$
总复杂度为 $\mathcal O(n^a+n^{1/2-a}\cdot n^{(1-a)/2})=\mathcal O(n^a+n^{1-3a/2})$，令 $a=1-\dfrac 32a$ 即 $a=\dfrac25$ 时有最优复杂度 $\mathcal O(n^{2/5})$。

tips：为啥不是 $\mathcal O(n^{1/3})$？因为只有询问值全为 $\left\lfloor\dfrac mi\right\rfloor$ 形式时才能够使用杜教筛 $\mathcal O(m^{2/3})$ 预处理块筛然后查询，但这里的 $r$ 显然不是这种形式。

貌似有一些鬼畜的做法可以做到 $\mathcal O\left(\dfrac{n^{2/5}}{\log n}\right)$？彻底不会了。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
const int N = 1.6e7 + 5;
int lim, tot, pri[N], mu[N]; bool vis[N];
gp_hash_table<int, int> mp;
void sieve(int n) {
	mu[1] = 1;
	for (int i = 2; i <= n; i++) {
		if (!vis[i]) pri[++tot] = i, mu[i] = -1;
		for (int j = 1, k; j <= tot && (k = i * pri[j]) <= n; j++) {
			vis[k] = 1; if (!(i % pri[j])) { mu[k] = 0; break; } mu[k] = -mu[i];
		}
	}
	for (int i = 1; i <= n; i++) mu[i] += mu[i - 1];
}
int djs(int n) {
	if (n <= lim) return mu[n];
	if (mp[n]) return mp[n];
	int s = 1;
	for (int l = 2, r, x; l <= n; l = r + 1) r = n / (x = n / l), s -= (r - l + 1) * djs(x);
	return mp[n] = s;
}
int main() {
	ll n, ans = 0; cin >> n, sieve(lim = pow(n, 0.4));
	for (ll l = 1, r, x; l * l <= n; l = r + 1) r = sqrt(n / (x = n / (l * l))), ans += x * (djs(r) - djs(l - 1));
	cout << ans;
}
```
