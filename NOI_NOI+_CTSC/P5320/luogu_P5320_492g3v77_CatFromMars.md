文化课，喵喵，文化课，喵喵，文化课，喵喵。

令 $f(n)$ 为 $2\times n$ 矩阵用 $1\times 2$ 的骨牌覆盖的方案数，$g(n)$ 为 $3\times n$ 矩阵用 $1\times 2$ 骨牌覆盖方案数。

$f(n)$ 的递推公式我们很熟悉，$f(0) = 1, f(1) = 1, f(n) = f(n - 1)+ f(n-2)$，即考虑最后一列的放置方法。

对于 $g(n)$ 我们不熟悉，除了高妙的分析之外还可以这么做：设 $g(n, S)$ 为最后一列的防止状态为 $S$ 前 $(1\times n -1)$ 列全部放完的方案。$g(n - 1, S)$ 到 $g(n, S)$ 的转移是一个线性齐次递推，又由于 $g(n, 7)$ 只有 $n$ 为偶数才会非 $0$，于是大胆猜测 $g(n, 7)$ 实际上是关于 $g(n - 2, 7), g(n - 4, 7), \dots, g(n - 2k, 7)$ 的一个线性齐次递推。猜测相关项数不多，然后待定系数解一下。不过这个做法听起来比较搞笑。

为了方便描述，接下来我们认为 $g(n)$ 为原来的 $g(2n)$，这是因为只有偶数的 $g$ 非零。

另一种考虑方法是：类似于 $2\times n$ 的考虑方法，注意到为什么直接那么做是对的：如果第 $(n - 1)$ 项没有完全被填完那么最后填的骨牌一定没办法把“空”补上。总之就是考虑最后一个“极大”的完整矩形。仿照这个思路，我们也考虑一个被完整填完的，且**极小**的 $3\times m$ 矩形形态。注意到，$m = 2$ 有 $3$ 种，而 $m > 2$ 则只有 $2$ 种形态。分别像这样：

```
第一种
AABBCCDD
EFFGGHHL
EIIJJKKL
第二种
EFFGGHHL
EIIJJKKL
AABBCCDD
```
不难证明只有这两种可能的形态。于是就有 $g(n) = 3g(n - 1) + 2\sum\limits_{i = 0}^{n - 2}g(i)$。将 $g(n)$ 的式子减去 $g(n - 1)$ 的式子，整理可得 $g(0) = 1, g(1) = 3, g(n) = 4g(n - 1) - g(n - 2)$。

---
考虑对式子化简。对于这种含二项式系数，并且下指标均为 $k$，自然联想到考虑将 $\dfrac{1}{k!}$ 提出后，用第一类斯特林数，将下降幂转化为标准幂，再来求解。

那么就有：
$$\sum\limits_{n = L}^R\binom{f(n)}{k} \\ = \dfrac{1}{k!}\sum\limits_{n = L}^R f(n)^{\underline{k}}\\ = \dfrac{1}{k!}\sum\limits_{n = L}^R\sum\limits_{i = 0}^k(-1)^{k - i} \begin{bmatrix}k\\i\end{bmatrix}f^i(n)\\ \dfrac{1}{k!}\sum\limits_{i = 0}^k (-1)^{k - i}\begin{bmatrix}k\\ i\end{bmatrix}\sum\limits_{n = L}^R f^i(n)$$

如何化简 $\sum\limits_{n = L}^R f^i(n)$？注意到，两项的常系数线性齐次递推，通项一定能写成 $f(n) = pa^n + qb^n$ 的形式（推导放在最后），于是我们将 $f(n) = pa^n + qb^n$ 带入。

$$\sum\limits_{n = L}^R f^i(n) = \sum\limits_{n = L}^R\sum\limits_{j = 0}^i\binom{i}{j}(pa^n)^j(qb^n)^{i - j}\\ = \sum\limits_{j = 0}^i p^jq^{i - j}\binom{i}{ j}\sum\limits_{n = L}^R a^{nj}b^{n(i - j)}$$


---
如何对于 $f(n), g(n)$ 的通项进行推导？这是相当经典的。

以 $f(n)$ 为例，令 $F$ 为 $f(n) = <1, 1, 2, 3, 5, \dots>$ 的 gf，那么就易得 $xF+x^2F+1 = F$，于是就有 $F = \dfrac{x}{1 - x - x^2}$。待定系数将 $F$ 拆成 $F = \dfrac{p}{1 - ax} + \dfrac{q}{1 - bx}$ 的形式即可。$g(n)$ 同理。这里过程略去，结果上有：

- 对于 $f(n)$，有 $p = \dfrac{5 + \sqrt 5}{10}, q = \dfrac{5 + -\sqrt{5}}{10}, a = \dfrac{\sqrt 5 + 1}{2}, b = \dfrac{ - \sqrt 5 + 1}{2}$。
- 对于 $g(n)$，有 $p = \dfrac{3+\sqrt 3}{6}, q = \dfrac{3 - \sqrt 3}{6}, a = 2+\sqrt 3, b = 2- \sqrt 3$。

带入上述式子即可。

---
于是出现一个严肃的问题：在模 $998244353$ 的意义下，$\sqrt{5}$ 和 $\sqrt{3}$ 均没有定义。于是我们扩域，将一个数拆成 $a + \sqrt{b}$ 的形式，再来进行运算。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 501, Mod = 998244353;
int S[N + 3][N + 3];
void upd(int &x, int y) {
	x = ((x + y >= Mod) ? (x + y - Mod) : (x + y));
}
int modint(ll x, ll y) {
	// return ((x + y) % Mod);
	return ((x + y >= Mod) ? (x + y - Mod) : (x + y));
} 
int qpow(ll n, ll m) {
	n %= Mod;
	int res = 1;
	while(m) {
		if(m & 1ll) res = 1ll * res * n % Mod;
		n = 1ll * n * n % Mod;
		m >>= 1ll;
	}
	return res;
}
int ffac[N + 10], invf[N + 10];
int C(int n, int m) {
	if(m > n) return 0;
	return 1ll * ffac[n] * invf[n - m] % Mod * invf[m] % Mod;
}

int stand = 0;
struct fac {
	int a, b;
};
fac operator + (const fac &A, const fac &B) {
	return (fac){modint(A.a, B.a), modint(A.b, B.b)};
}
fac operator - (const fac &A, const fac &B) {
	return (fac){modint(A.a, Mod - B.a), modint(A.b, Mod - B.b)};
}
fac operator * (const fac &A, const fac &B) {
	return (fac){modint(1ll * A.a * B.a % Mod, 1ll * stand * A.b % Mod * 1ll * B.b % Mod),
				modint(1ll * A.a * B.b % Mod, 1ll * A.b % Mod * B.a % Mod)};
}
fac operator / (const fac &A, const fac &B) {
	int inv = modint(1ll * B.a * B.a % Mod, Mod - 1ll * B.b * B.b % Mod * 1ll * stand % Mod);
	inv = qpow(inv, Mod - 2);
	fac tmp = (A * ((fac){B.a, Mod - B.b}));
	tmp.a = 1ll * tmp.a * inv % Mod;
	tmp.b = 1ll * tmp.b * inv % Mod;
	return tmp;
}
fac qqpow(fac n, ll m) {
	fac res = (fac){1, 0};
	while(m) {
		if(m & 1ll) res = res * n;
		n = n * n;
		m >>= 1ll;
	}
	return res;
}
fac p, q, a, b;
fac calc(ll t) {
	fac tmp = (p * qqpow(a, t)) + (q * qqpow(b, t));
	return tmp;
}
fac work(int k, ll L, ll R) {
	fac sum = (fac){0, 0};
	for(int i = 1; i <= k; i++) {
		int t = ((k - i) % 2 == 0 ? 1 : (Mod - 1));
		t = 1ll * t * S[k][i] % Mod;
		
		for(int j = 0; j <= i; j++) {
			fac t1 = qqpow(p, j) * qqpow(q, i - j);
			fac t2 = qqpow(qqpow(a, 1ll * (R + 1)), j) * qqpow(qqpow(b, 1ll * (R + 1)), (i - j));
			fac t3 = qqpow(qqpow(a, 1ll * L), j) * qqpow(qqpow(b, 1ll * L), i - j);
			fac t4 = qqpow(a, 1ll * j) * qqpow(b, i - j);
			t4.a = modint(t4.a, Mod - 1);
			t3 = t2 - t3;
			t3 = t3 / t4;
			t3 = t3 * t1;

			if(!t4.a && !t4.b) {
				t3.a = 1ll * t1.a * ((R - L + 1) % Mod) % Mod;
				t3.b = 1ll * t1.b * ((R - L + 1) % Mod) % Mod; 
			}
			t3.a = 1ll * t3.a * C(i, j) % Mod * t % Mod;
			t3.b = 1ll * t3.b * C(i, j) % Mod * t % Mod;
			sum = sum + t3;

		}
	}
	sum.a = 1ll * sum.a * invf[k] % Mod;

	return sum;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	S[0][0] = 1;
	for(int i = 1; i <= N; i++) {
		S[i][0] = 0;
		for(int j = 1; j <= i; j++)
			S[i][j] = (1ll * (i - 1) * S[i - 1][j] % Mod + S[i - 1][j - 1]) % Mod;
	}
	ffac[0] = 1;
	for(int i = 1; i <= N; i++) ffac[i] = 1ll * ffac[i - 1] * i % Mod;
	invf[N] = qpow(ffac[N], Mod - 2);
	for(int i = N - 1; i >= 0; i--) invf[i] = 1ll * invf[i + 1] * (i + 1) % Mod;

	int T, type;
	cin >> T >> type;
	if(type == 2) {
		stand = 5;
		p = (fac){1ll * 5 * qpow(10, Mod - 2) % Mod, qpow(10, Mod - 2)};
		q = (fac){1ll * 5 * qpow(10, Mod - 2) % Mod, Mod - qpow(10, Mod - 2)};
		a = (fac){qpow(2, Mod - 2), qpow(2, Mod - 2)};
		b = (fac){qpow(2, Mod - 2), Mod - qpow(2, Mod - 2)};
	}
	else {
		stand = 3;
		p = (fac){qpow(2, Mod - 2), qpow(6, Mod - 2)};
		q = (fac){qpow(2, Mod - 2), Mod - qpow(6, Mod - 2)};
		a = (fac){2, 1};
		b = (fac){2, Mod - 1};
	}

	while(T--) {
		int k; ll L, R;
		cin >> L >> R >> k;
		fac r;
		if(stand == 3)
			r = work(k, ((L % 2ll == 0) ? (L / 2ll) : (L + 1ll) / 2ll), ((R % 2ll == 0) ? (R / 2ll) : ((R - 1ll) / 2ll)));
		else r = work(k, L, R);
		r.a = 1ll * r.a * qpow(R - L + 1, Mod - 2) % Mod;
		cout << r.a << '\n';
	}
}
```
