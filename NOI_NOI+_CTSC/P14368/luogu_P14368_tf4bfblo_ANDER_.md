**考察：容斥。**

答案等价于恰有 $k - 1$ 个位置 $i$ 满足 $P_i > P_{i + 1}$ 的排列的个数。

套路地考虑容斥，设 $f_i$ 为恰有 $i$ 个位置 $j$ 满足 $P_j > P_{j + 1}$ 的方案数，$g_i$ 为至少 $i$ 个的方案数。二项式反演，有：
$$
f_i = \sum_{j = i}^{n - 1}(-1)^{j - i}\binom{j}{i}g_j
$$
考虑怎么算 $g_i$，发现它的等价于把 $n$ 个元素划分为 $n - i$ 个有标号的集合。可以理解为，把集合中的元素降序排列后，按照集合标号重排为排列，这和 $g_i$ 双射。

显然这里的集合非空，于是可以再次容斥空集个数计算方案数：
$$
g_i = \sum_{j = 0}^{n - i}(-1)^j\binom{n - i}{j}(n - i - j)^n
$$
最终答案就是要求 $f_{k - 1}$，带入，记 $t = n - i - j$，化简答案：
$$
\begin{aligned}
&\sum_{i = k - 1}^{n - 1}(-1)^{i - k + 1}\binom{i}{k - 1}\sum_{j = 0}^{n - i}(-1)^j\binom{n - i}{j}(n - i - j)^n\\
=&\sum_{t = 1}^{n - k + 1}(-1)^{n - t - k + 1}t^n\sum_{i = k - 1}^{n - 1}\binom{i}{k - 1}\binom{n - i}{t}\\
=&\sum_{t = 1}^{n - k + 1}(-1)^{n - t - k + 1}t^n\binom{n + 1}{t + k}
\end{aligned}
$$
最后一步是因为，你发现可以把求和上界换成更好看的 $n$，而多出来的总是 $0$，然后直接范德蒙德卷积。

时间单 $\log$，空间线性。

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>

// #define MSOD
using namespace std;
using ll = long long;

const int N = 1e5 + 5;
const ll M = 1e9 + 7;

int n, k;
ll fac[N], inv[N];
ll bin(ll a, ll b) {
	return (a < 0 || b < 0 || a < b ? 0ll : fac[a] * inv[b] % M * inv[a - b] % M);
}
ll qp(ll a, ll b) {
	ll res = 1;
	while(b) {
		if(b & 1) res *= a, res %= M;
		a *= a, a %= M, b >>= 1;
	}
	return res;
}
void TEST() {
	cin>>n>>k;
	ll ans = 0;
	for(int t = 1, cof = (((n - k) & 1) ? M - 1 : 1) ; t <= n - k + 1 ; t ++, cof = M - cof) ans += qp(t, n) * bin(n + 1, t + k) % M * cof % M, ans %= M;
	cout<<ans;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	fac[0] = fac[1] = inv[0] = inv[1] = 1;
	for(int i = 2 ; i <= 100001 ; i ++) fac[i] = fac[i - 1] * i % M, inv[i] = (M - M / i) * inv[M % i] % M;
	for(int i = 2 ; i <= 100001 ; i ++) inv[i] = inv[i - 1] * inv[i] % M;
	while(TC --) TEST();
	return 0;
}
```
::::
