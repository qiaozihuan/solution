给个 $O(n \log^2 n)$ 的垃圾做法。

令 $w_0 = 0$，则答案为 
$$\sum_{v \in subtree(v)} dis(u,v) \times a_v$$。看到距离，考虑点分治，设当前连通块的重心为 $c$，从 $c$ 向原树儿子方向遍历当前连通块，求出 $b_i=\sum_{dis(c, v)=i} a_v$。从 c 沿原树父亲向上走，求出仍在当前连通块内的链 $(u_0,\ldots,u_k)$。$ans_{u_i}=\sum_{j>0}b_j \times w_{i+j}$。注意到这是一个差卷积的形式，NTT 即可。点分治递归 $O(\log n)$ 层，每层复杂度为 $O(n \log n)$，总时间复杂度为 $O(n \log ^ 2 n)$。需要卡常才能通过。

```cpp

inline int get(int s) {
	int cnt = 1, res = s, best = n;
	q[1] = s, par[s] = 0;
	for (int i = 1; i <= cnt; i ++) {
		int u = q[i];
		sz[u] = 1;
		for (int e = head[u]; e; e = nxt[e]) {
			int v = to[e];
			if (!vis[v] && v != par[u])
				par[v] = u, q[++ cnt] = v;
		}
	}
	for (int i = cnt; i; i --) {
		int u = q[i], mx = cnt - sz[u];
		for (int e = head[u]; e; e = nxt[e]) {
			int v = to[e];
			if (!vis[v] && par[v] == u)
				mx = max(mx, sz[v]);
		}
		if (mx < best) best = mx, res = u;
		sz[par[u]] += sz[u];
	}
	return res;
}
inline void solve(int s) {
	int c = get(s), h = 0, cnt = 1, k = 0;
	q[1] = c, b[0] = a[c];
	for (int i = 1; i <= cnt; i ++) {
		int u = q[i];
		for (int e = head[u]; e; e = nxt[e]) {
			int v = to[e];
			if (vis[v] || v == fa[u]) continue;
			q[++ cnt] = v;
			int d = dep[v] - dep[c];
			if (d > h) b[++ h] = 0;
			b[d] += a[v];
			if (b[d] >= mod) b[d] -= mod;
		}
	}
	for (int u = fa[c]; u && !vis[u]; u = fa[u]) k ++;
	int len = 1, lg = 0;
	while (len <= h + k) len <<= 1, lg ++;
	if (min(h, k) <= 16 || (ll)(h + 1) * (k + 1) <= 4096) {
		for (int d = 0, u = c; d <= k; d ++, u = fa[u]) {
			unsigned long long sum = ans[u];
			for (int t = 0; t <= h; t ++) {
				sum += (ll)b[t] * w[t + d];
				if ((t & 15) == 15) sum %= mod;
			}
			ans[u] = sum % mod;
		}
	} else {
		if (wt[lg].empty()) {
			wt[lg].assign(w, w + len);
			ntt(wt[lg].data(), len);
		}
		for (int i = 0; i <= h; i ++) f[i] = b[h - i];
		fill(f + h + 1, f + len, 0);
		ntt(f, len);
		for (int i = 0; i < len; i ++)
			f[i] = (ll)f[i] * wt[lg][i] % mod;
		intt(f, len);
		for (int d = 0, u = c; d <= k; d ++, u = fa[u]) {
			ans[u] += f[h + d];
			if (ans[u] >= mod) ans[u] -= mod;
		}
	}
	vis[c] = 1;
	for (int e = head[c]; e; e = nxt[e])
		if (!vis[to[e]]) solve(to[e]);
}
int main() {
	n = io.read();
	for (int i = 1; i < n; i ++) {
		int u = io.read(), v = io.read();
		add(u, v), add(v, u);
	}
	for (int i = 1; i <= n; i ++) a[i] = io.read();
	for (int i = 1; i <= n; i ++) w[i] = io.read();
	int cnt = 1;
	q[1] = 1;
	for (int i = 1; i <= cnt; i ++)
		for (int e = head[q[i]]; e; e = nxt[e]) {
			int u = q[i], v = to[e];
			if (v != fa[u])
				fa[v] = u, dep[v] = dep[u] + 1, q[++ cnt] = v;
		}
	rt[1] = 1;
	for (int k = 1; (1 << k) < n; k ++) {
		int z = qpow(3, (mod - 1) >> (k + 1));
		for (int i = 1 << (k - 1); i < (1 << k); i ++)
			rt[i << 1] = rt[i], rt[i << 1 | 1] = (ll)rt[i] * z % mod;
	}
	solve(1);
	for (int i = 1; i <= n; i ++) io.write(ans[i]);
	fwrite(io.o, 1, io.p, stdout);
	return 0;
}
```
