首先枚举首都 $rt$ 为根，每个点要么不选，要么选但是他的子树内没有其他点被选。

那么可以用树形背包算出答案，设 $f_{u,i}$ 表示以 $u$ 为根的子树中选了 $i$ 个次级城市的方案数，可以在 $O(n^2)$ 的时间内算出一个 $rt$ 的答案，加上枚举 $rt$ 的复杂度，总复杂度为 $O(n^3)$。

所以我们考虑换根 dp，因为树上背包可以写成生成函数卷积的形式，设 $F_u$ 表示 $f_u$ 的普通生成函数，$g_{u,i}$ 表示以 $u$ 为根选了 $i$ 个次级城市的方案数，$G_u$ 表示 $g_u$ 的普通生成函数。

我们发现对于每个 $u$，$G_u$ 的次数都是 $n-1$ 次，所以无论如何都无法均摊到 $O(n^2)$，只能运用多项式科技来优化，应该可以做到 $O(n^2\log n)$，但是很难写，模数还不是 NTT 模数，常数特别大。

所以我们考虑换一个角度，用点值表示多项式，所以我们只要求出所有的 $G_u(i)$ 就可以用 Lagrange 插值求得答案。

我们发现点值是很好换根的，枚举 $i$，换根 dp 求出 $G_u(i)$，加上求逆元的复杂度，总时间复杂度 $O(n^2\log n)$，常数小，又好写。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int MaxN = 3005, Mod = 1e9 + 7;

int n, ans[MaxN], f[MaxN], g[MaxN], y[MaxN], p[MaxN], q[MaxN], fac[MaxN];
vector<int> t[MaxN];

int Fpow(long long a, int b, long long r = 1) {
	for (; b; b >>= 1, a = a * a % Mod) {
		if (b & 1) r = r * a % Mod;
	}
	return r;
}

void Dfs(int u, int fa, int x) {
	f[u] = 1;
	for (int v : t[u]) {
		if (v != fa) {
			Dfs(v, u, x);
			f[u] = 1LL * f[u] * (f[v] + x) % Mod;
		}
	}
}

void Dfs2(int u, int fa, int x) {
	for (int v : t[u]) {
		if (v != fa) {
			g[v] = 1LL * g[u] * Fpow(f[v] + x, Mod - 2) % Mod;
			g[v] = 1LL * (g[v] + x) * f[v] % Mod;
			Dfs2(v, u, x);
		}
	}
}

int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n;
	for (int i = 1, u, v; i < n; i++) {
		cin >> u >> v;
		t[u].push_back(v);
		t[v].push_back(u);
	}
	for (int i = 1; i <= n; i++) {
		Dfs(1, 0, i);
		g[1] = f[1];
		Dfs2(1, 0, i);
		for (int j = 1; j <= n; j++) {
			y[i] = (y[i] + g[j]) % Mod;
		}
	}
	fac[0] = 1;
	for (int i = 1; i <= n; i++) {
		fac[i] = 1LL * fac[i - 1] * i % Mod;
	}
	p[0] = 1;
	for (int i = 1; i <= n; i++) {
		for (int j = i; j; j--) {
			p[j] = (p[j - 1] - 1LL * i * p[j] % Mod + Mod) % Mod;
		}
		p[0] = Mod - 1LL * i * p[0] % Mod;
	}
	for (int i = 1, a; i <= n; i++) {
		a = 1LL * y[i] * Fpow(1LL * fac[n - i] * fac[i - 1] % Mod, Mod - 2) % Mod;
		if ((n - i) % 2) a = Mod - a;
		q[n - 1] = 1;
		for (int j = n - 2; ~j; j--) {
			q[j] = (1LL * i * q[j + 1] + p[j + 1]) % Mod;
		}
		for (int j = 0; j < n; j++) {
			ans[j] = (ans[j] + 1LL * a * q[j]) % Mod;
		}
	}
	for (int i = 0; i < n; i++) {
		cout << ans[i] << ' ';
	}
	return 0;
}
```
