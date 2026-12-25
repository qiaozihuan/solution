非常好题目，使我大脑旋转。

注意到一条合法的路径一定是从一个天际点（我们规定 $(0,0)$ 也是一个天际点）开始到达终点，令此距离为 $dis_i$。而此前的运动轨迹也一定是从一天际点开始，运动若干步后散入天际。

基于此，我们可以求出从一个天际点开始的期望答案 $ans_i= f_i  \times k + g_i $。其中，$k$ 是掉入天际后从新开始的期望答案，$k$ 可以表示为 $ i=\sum_{i = 1}^nx_i/sum  \times ans_i $，而 $sum$ 代表着掉入天际的概率。

我们考虑求解 $f,g$ 数组，求出两数组后，便可回代入 $k$ 的表达式中，进而求出最终的答案。

我们将调入天际的期望步数记为 $op$，$op$ 有两种计算方式，分别为 $op=\sum_{i = 1}^\infty q^i  \times i $ 与 $op=\sum_{i = 0}^\infty (1-q)^i $，$q$ 为单次调入天际的概率。我们使用第二个式子和等比数列求和公式求出 $op$。

现在，我们来求解 $f,g$ 数组，$f$ 数组的求解是简易的，我们先正着求能到达天际点的概率（即为 $(1-q)^{dis}$）乘上 $dis$ 步内的行走方案到达终点的概率)，再用 $1$ 去作差即可。我们用上面的第一个式子求解 $g$，注意到减去能到达的概率会让 $i$ 在大于等于 $dis$ 的时候全部乘上 $1-f_i$，再加上能到达一部分的权值后，发现 $g_i=op-(1-f_i) \times op$，便可以此求解出 $g$ 数组。

代码如下（主要变量名与上述相同，部分过程中变量未定义）。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const ll mod = 998244353;
int n, m, d[105], a[10005][105], flg[10005];
ll f[10005], x[10005], dis[10005], jie[10000007], inv[10000007], sum, op, g[10005];
// 第i个点的期望步数为 f[i]*点开始期望步数 + g[i]
ll ksm(ll p, ll q = mod - 2) {
	ll base = 1;
	while (q) {
		if (q & 1) base = base * p % mod;
		q >>= 1;
		p = p * p % mod;
	}
	return base;
}
inline ll C(int p, int q) {
	if (p < q) return 0;
	return jie[p] * inv[q] % mod * inv[p - q] % mod;
}
const ll ei = ksm(100000000);
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> d[i];
	}
	jie[0] = 1;
	for (int i = 1; i <= 10000000; i++) {
		jie[i] = jie[i - 1] * i % mod;
	}
	inv[10000000] = ksm(jie[10000000]);
	for (int i = 10000000 - 1; i >= 0; i--) {
		inv[i] = (inv[i + 1] * (i + 1)) % mod;
	}
	for (int i = 1; i <= m; i++) {
		for (int j = 1; j <= n; j++) {
			cin >> a[i][j];
			if (a[i][j] > d[j]) flg[i] |= 1;
			dis[i] += d[j] - a[i][j];
		}
		cin >> x[i];
		sum = (sum + x[i]) % mod;
	}
	m++;
	for (int j = 1; j <= n; j++) {
		dis[m] += d[j];
	}
	op = 100000000 * ksm(sum) % mod;
	ll ccnt;
	for (int i = 1; i <= m; i++) {
		if (flg[i]) {
			f[i] = 1;
			g[i] = op;
			continue;
		}
		f[i] = 1;
		ll cnt = dis[i];
		for (int j = 1; j <= n; j++) {
			f[i] = f[i] * C(cnt, d[j] - a[i][j]) % mod;
			cnt -= d[j] - a[i][j];
		}
		f[i] = f[i] * ksm(ksm(n, dis[i])) % mod;
		f[i] = f[i] * ksm((100000000 - sum) * ei % mod, dis[i]) % mod;
		g[i] = op;
		g[i] = (g[i] + mod - f[i] * op % mod) % mod;
		f[i] = (1 - f[i] + mod) % mod;
	}
	ll p = 1, q = 0;
	sum = ksm(sum);
	for (int i = 1; i <= m; i++) {
		p = (p - sum * x[i] % mod * f[i] % mod + mod) % mod;
		q = (q + sum * x[i] % mod * g[i] % mod) % mod;
	}
	q = q * ksm(p) % mod;
	cout << (f[m]*q % mod + g[m]) % mod;
	return 0;
}
```
