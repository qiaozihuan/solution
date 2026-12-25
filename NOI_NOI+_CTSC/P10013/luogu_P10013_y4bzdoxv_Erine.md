好题，考虑令 $f_{u,i}$ 为考虑了 $u$ 及 $u$ 子树**之外**的点，$u$ 的排名是 $i$ 的方案数，其中 $i\in (dep_u,n-siz_u+1]$。考虑从 $f_{u,i}$ 向 $f_{v,j}$ 转移。

![](https://cdn.luogu.com.cn/upload/image_hosting/69svdn0a.png)

那么我们会发现原本在 $u$ 时，有绿色部分的点；拓扑序在 $[1,i]$ 范围内的点**不会改变拓扑序**。$[i+1,n-siz_u+1]$ 范围内的点就会单独拎出来。而对于红色部分的点，首先可以通过众所周知的方法计算出子树拓扑序数（对于一棵有 $|V|$ 个结点的树，拓扑序数为 $\dfrac{|V|!}{\prod_{u\in V}siz_u}$），记为 $g_u$。那么我们发现你要把 $u\to v',v\neq v'$ 的 $v'$ 拿出来，$g_{v'}$ 乘在一起。其次，我们还需要在 $[i+1,n-siz_v+1]$ 中，先钦定 $j$ 位置上填的是 $v$，再将原来的 $[i+1,n-siz_u+1]$ 和除了 $v$ 之外的 $siz_{v'}$ 进行排列。所以转移式子为：

$$f_{v,j}\gets f_{u,i}\cdot \dfrac{(n-siz_v-i)!\prod_{u\to v', v'\neq v}g_{v'}}{\prod_{u\to v', v'\neq v}siz_{v'}!}$$

不难发现对于特定的 $(u,v,i)$ 转移系数都是固定的。于是差分优化转移即可。

对于统计答案，仍然考虑 $[i+1,n]$ 才会发生改变。所以点 $u$ 的答案是

$$ans_u=\sum_{i=dep_u+1}^{n-siz_u+1}b_if_{u,i}g_u\dbinom{n-i}{siz_u-1}$$

综上，我们 $\Theta(n^2)$ 解决了此题。

```cpp
f[1][1] = 1;
per(u, n, 1) {
	g[u] = fac[siz[u] - 1];
	for (int v : tr[u]) g[u] = g[u] * g[v] % mod * ifac[siz[v]] % mod;
	ig[u] = power(g[u], mod - 2);
}
rep(u, 1, n) {
	rep(i, dep[u] + 1, n - siz[u] + 2) (f[u][i] += f[u][i - 1]) %= mod;
	rep(i, dep[u] + 1, n - siz[u] + 1) {
		int mul = ifac[n - siz[u] - i + 1];
		for (int v : tr[u]) mul = mul * ifac[siz[v]] % mod * g[v] % mod;
		for (int v : tr[u]) {
			int x = f[u][i] * mul % mod * fac[n - siz[v] - i] % mod * fac[siz[v]] % mod * ig[v] % mod;
			(f[v][i + 1] += x) %= mod, (f[v][n - siz[v] + 2] += mod - x) %= mod;
		}
	}
	int ans = 0;
	rep(i, dep[u] + 1, n - siz[u] + 1) (ans += b[i] * f[u][i] % mod * C(n - i, n - siz[u] - i + 1) % mod * g[u] % mod) %= mod;
	write(ans), pc(' ');
}
```
