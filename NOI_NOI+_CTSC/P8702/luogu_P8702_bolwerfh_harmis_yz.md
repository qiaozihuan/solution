## 分析

记 $X = \lceil\frac{x}{10}\rceil,Y = \lceil\frac{y}{10}\rceil$。

显然，士兵是没有用的，因为攻击士兵对二元组 $(X,Y)$ 不产生影响。

问题变成每次等概率将 $X$ 或 $Y$ 减少 $1$。问 $Y$ 在 $X$ 之前减到 $0$ 的概率。

设 $Y$ 减到 $0$ 时操作了 $n$ 次。那么满足 $n  < X+Y$，概率为 $\frac{\binom{n-1}{Y-1}}{2^n}$。

那么答案就是 $\sum\limits_{n=(Y-1)}^{X+(Y-1)}\frac{\binom{n}{(Y-1)}}{2^{n+1}}$。这个也可以写成 $\frac{1}{2^{X+(Y-1)}}\sum\limits_{i=0}^{X-1}\binom{X+(Y-1)}{i}$。相当于取到 $Y$ 操作到 $0$ 的时刻，前面对应一种操作，后面无论怎么取都是合法的，与概率和为 $1$。

记 $n = X+(Y-1),m = X-1$。问题变成求 $\frac{1}{2^n}\sum\limits_{i=0}^{m}\binom{n}{i}$。

$\binom{n}{m}\bmod p = \prod\binom{n_i}{m_i}\bmod p$，其中 $n_{1\sim k},m_{1\sim k}$ 分别为 $n,m$ 的 $p$ 进制表示。

那么用数位 DP 就就可以了。时间复杂度 $O(Tp\log_p x)$。


## 代码

```cpp
const int N = 1e4 + 10;
int x, y, mod, k;
int fac[N], inv[N];
int f[N][2];
int a[N], b[N], len;

il void add(int &x, int y){ x = (x + y) % mod; }
il int C(int n, int m){
	if(n < m || m < 0) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
il int dfs(int u, bool flg){
	if(!u) return 1;
	if(~f[u][flg]) return f[u][flg];
	int sum = 0, lim = (flg ? a[u] : mod - 1);
	U(x, 0, lim){
		int v = C(b[u], x);
		if(!v) continue;
		add(sum, v * dfs(u - 1, flg && (x == lim)));
	}
	return f[u][flg] = sum;
}

il void solve(){ 
	x = (rd - 1) / 10 + 1, y = (rd - 1) / 10 + 1, mod = rd, k = rd;
	while(k --) rd;
	{
		fac[0] = 1;
		U(i, 1, mod - 1) fac[i] = fac[i - 1] * i % mod;
		U(i, 0, mod - 1) inv[i] = qmi(fac[i], mod - 2, mod);
	}
	int n = x + y - 1, m = x - 1;
	int S1 = qmi(qmi(2, n, mod), mod - 2, mod);
	len = 0;
	int v1 = n, v2 = m;
	while(len < 30){
		++ len;
		b[len] = v1 % mod, v1 /= mod;
		a[len] = v2 % mod, v2 /= mod;
	}
	U(x, 0, 30) U(y, 0, 1) f[x][y] = -1;
	int S2 = dfs(len, 1);
	cout << S1 * S2 % mod << "\n";
	return ;
}
```
