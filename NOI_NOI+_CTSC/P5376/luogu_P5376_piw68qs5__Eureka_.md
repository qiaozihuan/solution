[P5376 [THUPC 2019] 过河卒二 - 洛谷](https://www.luogu.com.cn/problem/P5376)

申请添加题解理由：本文提出了一种部分新的做法，相较于此题的一般做法来说，不需要将题意转化为从 $(1, 1)$ 到 $(n + 1, m + 1)$，而需要推更多的组合数式子。诚然更繁琐了，但确实是有启发性的做法。未在题解区找到相似做法。

### Solution

**这是不好的做法。**

玄幻推组合式子题。推了有两三天。

WowWowWow 题目要求不经过特定点，且 $k < 20$ 那么可以自然地想到容斥原理（交转补的并），于是问题变成求 至少经过特定点集的路径 的数量。首先，若点集中的点不是单调偏序的，则数量为 $0$；否则，路径由三部分组成，$(1, 1)$ 到点集中第一个点，点集中的点与点之间，点集中的点到边界。

对于开头部分和中间部分，我们尝试找出一个组合式子求出两顶点之间路径的方案数。设横坐标差为 $n$，纵坐标差为 $m$ 则我们可以枚举斜着走的数量 $i$，得到式子。

$$\sum\limits_{i = 0}^{\min(n, m)} \binom{n + m - 2i}{m - i}\binom{n + m - i}{i}$$

这个其他题解已经解释的很详细了，这里不赘述。

![](https://cdn.luogu.com.cn/upload/image_hosting/lrqw7rix.png)

**但是，我们还要处理结尾部分的方案数**

这时，我们会尝试对边界上的所有点都使用上述式子，但至少我没有得到出路。

我们发现，刚才我们是将（边界上的点的枚举）套在了（斜走步数的枚举）的外面，我们考虑把它反过来。将（斜走步数的枚举）套在（边界上的点的枚举）的外面。

那么，我们先考虑从一个点到上边界的方案数，类似地，我们先设 $n = N - x, m = M = y$。然后类似于上式地枚举斜走步数 $i$，从所有存在向上效果（向上和向斜）的步数（$m$）选出 $i$ 步作为斜着走，然后枚举横着走几步 $j$，在已经确定的 $m$ 步中插入 $j$ 个步数。（这里需要用到插板法中的无间隔插板，即把 $n$ 个物品分成 $k$ 份，每份可以为空，则方案数为 $\binom{n + k - 1}{k - 1}$）于是可得式子。

$$\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}\sum\limits_{j = 0}^{n - i}\binom{m + j + 1 - 1}{j + 1 - 1}$$

即

$$\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}\sum\limits_{j = 0}^{n - i}\binom{m + j}{j}$$

不看 $\sum_i$，我们发现，后面的这个组合数下面是一个变量，而上面是这个变量再加上一个常数，于是，我们借助组合数的对称性，将下方变成常数。

$$\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}\sum\limits_{j = 0}^{n - i}\binom{m + j}{m}$$

用 $j + m$ 替代 $j$ 得。

$$\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}\sum\limits_{j = m}^{n + m - i}\binom{j}{m}$$

于是可以上指标求和，好像需要前缀和作差？事实上，需要减去的部分一定是 $0$，

$$\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}(\binom{n + m - i + 1}{m + 1} - \binom{m}{m + 1})$$

$$\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}\binom{n + m - i + 1}{m + 1}$$

WowWowWow 我们现在可以 $O(m)$ 求出一个点到上边界得方案数了，对于上边界中的每个点，我们都可以把它向上或者向斜走一步，以走出网格。而对于右边界，我们可以类似处理。于是得到从一个点走出网格的方案数式子。（注意，此式子仍不正确）

$$2\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}\binom{n + m - i + 1}{m + 1} + 2\sum\limits_{i = 0}^{\min(n, m)}\binom{n}{i}\binom{n + m - i + 1}{n + 1}$$

但是，我们发现 $(N, M)$ 既存在于上边界中有存在于右边界中，所以会计重，而他可以通过向上，向斜向右上种方式走出网格，所以只会多记一次（记了 $4$ 次，只要 $3$ 次）。得到最终狮子。

$$2\sum\limits_{i = 0}^{\min(n, m)}\binom{m}{i}\binom{n + m - i + 1}{m + 1} + 2\sum\limits_{i = 0}^{\min(n, m)}\binom{n}{i}\binom{n + m - i + 1}{n + 1} - f(n, m)$$

其中 $f(n, m)$ 是用来计算横坐标纵坐标差分别为 $n, m$ 的两点之间路径的方案数，也就是第一个式子。

于是，对于每个关键点预处理这个式子。最后在容斥中将三个部分相乘再乘上容斥系数相加即可。当然，要用 Lucas 求组合数。

### Gain

- 多考虑组合式的对称性，在对称式中找性质，特别是下方和上方有着相同结构的变量时。
- 小数据范围，多限制，要求至少满足一个，考虑容斥。
- 从不同角度考虑计数的组合意义，得到不同的狮子。
- $\binom{n + k - 1}{k - 1}$ 无间隔插板。
- 将走出网格转化为，走到右上角的右上，可行性在于，对于每种方案，他的扩展方案是唯一的。

### Code

```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long; 

const int K = 21, S = 1 << K, V = 6e4 + 5, MOD = 59393;

struct Node{
	int x, y;
};

ll n, m, k, ans; 
ll fac[V], inv[V], f[S], w[K];
Node d[K];
ll dist[K][K]; 

ll Pow(ll a, ll b) {
	ll ans = 1;
	for (; b; b >>= 1, a = a * a % MOD) {
		if (b & 1) ans = ans * a % MOD;
	}
	return ans;
} 

void Init() {
	fac[0] = 1;
	for (int i = 1; i < MOD; i++) fac[i] = fac[i - 1] * i % MOD;
	inv[MOD - 1] = Pow(fac[MOD - 1], MOD - 2);
	for (int i = MOD - 1; i >= 1; i--) inv[i - 1] = inv[i] * i % MOD;
	return ;
}

ll C(ll n, ll m, ll p) {
	if (n < m || m < 0) return 0;
	if (n < p) return fac[n] * inv[m] % p * inv[n - m] % p;
	return C(n % p, m % p, p) * C(n / p, m / p, p) % p;
}

ll Calc(int n, int m) {
	ll ans = 0;
	for (int i = 0; i <= min(n, m); i++) {
		ans = (ans + C(n + m - i, i, MOD) * C(n + m - 2 * i, m - i, MOD)) % MOD;
	}
	return ans;
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0); 
	Init(); 
	cin >> n >> m >> k;
	for (int i = 1; i <= k; i++) {
		cin >> d[i].x >> d[i].y;
	} 
	sort(d + 1, d + 1 + k, [](Node a, Node b) {
		if (a.x != b.x) return a.x < b.x;
		return a.y < b.y;
	});
	d[0].x = d[0].y = 1;
	for (int i = 0; i <= k; i++) {
		for (int j = i + 1; j <= k; j++) {
			if (d[i].x <= d[j].x && d[i].y <= d[j].y) {
				dist[i][j] = Calc(d[j].x - d[i].x, d[j].y - d[i].y);
			}
		}
	} 
	for (int i = 0; i <= k; i++) {
		ll _n = n - d[i].x, _m = m - d[i].y; 
		for (int j = 0; j <= min(_n, _m); j++) {
			w[i] = (w[i] + C(_m, j, MOD) * C(_n + _m - j + 1, _m + 1, MOD) % MOD) % MOD; 
		}
		 for (int j = 0; j <= min(_n, _m); j++) {
			w[i] = (w[i] + C(_n, j, MOD) * C(_n + _m - j + 1, _n + 1, MOD) % MOD) % MOD; 
		}
		w[i] = (2 * w[i] % MOD - Calc(_n, _m) + MOD) % MOD;
	}
	f[0] = -1;
	for (int i = 1; i < 1 << k; i++) {
		f[i] = f[i >> 1] * (i & 1 ? -1 : 1); 
		vector<int> v; 
		for (int j = 0; j < k; j++) {
			if (i >> j & 1)	v.push_back(j + 1);
		}
		ll res = dist[0][v[0]];
		for (int j = 0; j + 1 < v.size(); j++) {
			res = res * dist[v[j]][v[j + 1]] % MOD;
		}
		ans = (ans + f[i] * res % MOD * w[v.back()] % MOD) % MOD;
	} 
	cout << (w[0] - ans + MOD) % MOD;
	return 0; 
}
```
