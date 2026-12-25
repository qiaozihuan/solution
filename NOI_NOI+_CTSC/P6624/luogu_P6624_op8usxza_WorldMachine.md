看到 $\gcd$，条件反射做欧拉反演：
$$
\begin{aligned}
\text{ans}&=\sum_{T}\left(\sum_{i=1}^{n-1}w_{e_i}\right)\left(\sum_{\forall 1\le i<n,d|w_{e_i}}\varphi(d)\right)\\
&=\sum_{d=1}^V\varphi(d)\sum_{\forall 1\le i<n,d|w_{e_i}}w_{e_i}
\end{aligned}
$$
枚举 $d$，将边权为 $d$ 的倍数的边加入图中，考虑如何计算所有生成树的边权的和之和。

将每条边表示成 $1+wx$ 的形式，考虑其乘法：$(1+w_1x)(1+w_2x)=1+(w_1+w_2)x+w_1w_2x$，发现其一次项系数加在了一起，即 $1+wx$ 相乘等同于一次项相加，那么只需求所有生成树的 $1+wx$ 的积之和即可，计算时只需要保留常数项和一次项。

加减乘都很简单，考虑逆元怎么求：
$$
\begin{aligned}
(a+bx)(p+qx)&=1\pmod{x^2}\\
ap+(aq+bp)x&=1\pmod{x^2}
\end{aligned}
$$
那么 $p=\dfrac1a,q=-\dfrac{b}{a^2}$。

因此 $\dfrac{a+bx}{c+dx}\equiv\dfrac ac+\dfrac{bc-ad}{c^2}\pmod{x^2}$。

注意对每个 $d$ 都求行列式的复杂度是 $\mathcal O(n^3\sum\tau(w))$ 的，大概是 $72n^5$ 这个量级，应该难以通过；如果只对可能合法的 $d$（边数不小于 $n-1$）求行列式，那么复杂度就变成了 $\mathcal O(n^2\sum\tau(w))$，即 $72n^4$，可以通过。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 35, M = 440, V = 152505, p = 998244353;
int n, m, tot, pri[V], phi[V], cnt[V], ans;
bool vis[V];
struct edge { int u, v, w; } e[M];
int qpow(int a, int b) {
	int c = 1;
	while (b) { if (b & 1) c = (ll)c * a % p; a = (ll)a * a % p, b >>= 1; }
	return c;
}
void sieve(int n) {
	phi[1] = 1;
	for (int i = 2, k, p; i <= n; i++) {
		if (!vis[i]) pri[++tot] = i, phi[i] = i - 1;
		for (int j = 1; j <= tot && (k = i * (p = pri[j])) <= n; j++) {
			vis[k] = 1;
			if (!(i % p)) { phi[k] = phi[i] * p; break; }
			phi[k] = phi[i] * (p - 1);
		}
	}
}
struct node { int a, b; node(int a = 0, int b = 0): a(a), b(b) {} } a[N][N];
node operator+(node a, node b) { return node((a.a + b.a) % p, (a.b + b.b) % p); }
node operator-(node a, node b) { return node((a.a - b.a + p) % p, (a.b - b.b + p) % p); }
node operator*(node a, node b) { return node((ll)a.a * b.a % p, ((ll)a.a * b.b + (ll)a.b * b.a) % p); }
node operator/(node a, node b) { int i = qpow(b.a, p - 2); return node((ll)a.a * i % p, ((ll)a.b * b.a - (ll)a.a * b.b % p + p) % p * i % p * i % p); }
int gauss() {
	node ans = 1;
	for (int i = 1; i < n; i++) {
		if (!a[i][i].a) {
			for (int j = i + 1; j < n; j++) {
				if (a[j][i].a) { ans = 0 - ans, swap(a[i], a[j]); break; }
			}
		}
		node inv = 1 / a[i][i];
		for (int j = i + 1; j < n; j++) {
			node alp = a[j][i] * inv;
			for (int k = i; k <= n; k++) a[j][k] = a[j][k] - alp * a[i][k];
		}
		ans = ans * a[i][i];
	}
	return ans.b;
}
int solve(int d) {
	memset(a, 0, sizeof(a));
	for (int i = 1, u, v, w; i <= m; i++) {
		u = e[i].u, v = e[i].v, w = e[i].w;
		if (!(w % d)) {
			a[u][u] = a[u][u] + node(1, w), a[u][v] = a[u][v] - node(1, w);
			a[v][v] = a[v][v] + node(1, w), a[v][u] = a[v][u] - node(1, w);
		}
	}
	return gauss();
}
int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1, w; i <= m; i++) {
		scanf("%d%d%d", &e[i].u, &e[i].v, &e[i].w), w = e[i].w;
		for (int j = 1; j * j <= w; j++) {
			if (w % j) continue;
			cnt[j]++;
			if (j * j != w) cnt[w / j]++;
		}
	}
	sieve(V - 1);
	for (int i = 1; i < V; i++) {
		if (cnt[i] >= n - 1) ans = (ans + (ll)phi[i] * solve(i)) % p;
	}
	printf("%d", ans);
}
```
