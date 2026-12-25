## 分析

首先 $l_i,r_i$ 重排之前的顺序是唯一确定的，这个模拟一遍单调栈就行了。

然后 $i$ 向 $l_i, r_i$ 连边（$0$ 和 $n+1$ 不连）得到的图应该是 DAG。就是问这个 DAG 的拓扑序数量。

如果 $l_i \ne 0 \land r_i \ne n+1$，那一定有 $r_{l_i} = r_i \lor l_{r_i} = l_i$。不妨设 $p_i > p_{l_i} > p_{r_i}$。如果 $r_{l_i}\in [l_i+1,i]$，那么由于 $p_{i} > p_{l_i}>p_{r_{l_i}}$，且 $l_i < r_{l_i} < i$，那么应该有 $l_i = r_{l_i}$，不可能；如果 $r_{l_i}\in [i,r_i - 1]$，同理应该有 $r_i = r_{l_i}$，不可能。其余情况一致。

则如果 $i$ 向 $l_i,r_i$ 都连了边，那一定可以把它缩成 $i \to l_i \to r_i$ 或 $i \to r_i \to l_i$ 的形式。则原 DAG 不存在出度为 $2$ 的点。这个跑一遍拓扑就行了。

则 DAG 可以变成一个内向树构成的森林，建一个虚点变成内向树。然后就是普通计数问题了。时间复杂度 $O(n)$。

## 代码

```cpp
const int N = 1e6 + 10, mod = 998244353;
int n;
int c1[N], c2[N];
int l[N], r[N];
int st[N], top;
pii E[N]; int d[N];
int f[N], siz[N];
int fac[N], inv[N];
int dp[N];

il int C(int n, int m){
	if(n < m || m < 0) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}

il void solve(){ 
	n = rd;
	fac[0] = 1;
	UU(i, 1, N) fac[i] = fac[i - 1] * i % mod;
	UU(i, 0, N) inv[i] = qmi(fac[i], mod - 2, mod);
	U(i, 1, n) ++ c1[rd], l[i] = 0;
	U(i, 1, n) ++ c2[rd], r[i] = n + 1;
	st[top = 0] = 0;
	U(i, 1, n){
		while(c2[i] --) r[st[top --]] = i;
		st[++ top] = i;
	}
	st[top = 0] = n + 1;
	D(i, n, 1){
		while(c1[i] --) l[st[top --]] = i;
		st[++ top] = i;
	}
	U(i, 1, n) E[i] = {l[i], r[i]}, ++ d[l[i]], ++ d[r[i]];
	queue<int> q;
	U(i, 1, n) if(d[i] == 0) q.push(i);
	while(! q.empty()){
		int u = q.front(); q.pop();
		-- d[l[u]], -- d[r[u]];
		if(l[u] >= 1 && r[u] <= n){
			if(r[l[u]] == r[u]) f[u] = l[u];
			else f[u] = r[u];
		}
		else if(l[u] >= 1) f[u] = l[u];
		else if(r[u] <= n) f[u] = r[u];
		if(l[u] >= 1 && d[l[u]] == 0) q.push(l[u]);
		if(r[u] <= n && d[r[u]] == 0) q.push(r[u]);
	}
	memset(d, 0, sizeof(d)); dp[0] = 1;
	U(i, 1, n) ++ d[f[i]], dp[i] = 1;
	U(i, 0, n) if(! d[i]) q.push(i), siz[i] = 1;
	while(! q.empty()){
		int u = q.front(), v = f[u]; q.pop();
		dp[v] = dp[v] * dp[u] % mod;
		dp[v] = dp[v] * C(siz[v] + siz[u], siz[u]) % mod;
		siz[v] += siz[u];
		-- d[v];
		if(v && ! d[v]) q.push(v), ++ siz[v];
	}
	cout << dp[0] << "\n";
	return ;
}
```
