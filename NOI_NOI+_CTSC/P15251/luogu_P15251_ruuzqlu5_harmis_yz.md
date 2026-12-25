## 分析

记 $x = {a_1}^{p_1} {a_2}^{p_2}\dots$，$y = {a_1}^{q_1}{a_2}^{q_2}\dots$

那么只要 $\min(p_i,q_i)\le 1$ 就是自由的。枚举 $k^2$，那么只要 $(k^2) |\gcd(a_i,a_j)$，$(i,j)$ 就是假的。此时秩序满足 $(k^2)|a_i,(k^2)|a_j$，然后容斥。

问题变成查询 $x$ 倍数的数量。对每个数枚举约数，那么变成查询 $x$ 的数量。此时 $x$ 有 $10^2$ 种，但是一个数包含约数 $k^2$ 的数量只有最多 $11$ 个。那么上分块，复杂度为 $O(\alpha n \frac{n}{B} + \beta n B),\alpha = 11,\beta = 100$ 。显然不对。

但是当我们只枚举满足 $p_i \le 3$ 的 $x$ 时，$\beta$ 就变成 $61$ 了，然后就能过了。

实现写的树状数组，复杂度是 $O(\beta n\log n)$ 的。

## 代码

```cpp
const int N = 3e5 + 10, M = 62;
int n, m, a[N];
bool vis[N];
int pri[N], idx;
int del[N], len;
int c[N];
struct BIT{
	int tr[N];
	il void add(int x, int y){
		while(x <= n) tr[x] += y, x += x & (-x);
		return ;
	}
	il int Q(int x){
		int s = 0;
		while(x) s += tr[x], x -= x & (-x);
		return s;
	}
}T[M];

il void init(){
	vis[1] = 1;
	UU(i, 2, N){
		if(! vis[i]) pri[++ idx] = i;
		for(re int j = 1; j <= idx && 1ll * pri[j] * i < N; ++ j){
			vis[pri[j] * i] = 1;
			if(i % pri[j] == 0) break;
		}
	}
	U(i, 2, 100){
		int u = i, flg = 0;
		U(j, 1, idx){
			if(u % pri[j] == 0) u /= pri[j], ++ c[i];
			if(u % pri[j] == 0) flg = 1;
		}
		if(! flg) del[++ len] = i; 
	}
	return ;
}

il void solve(){
	init();
	n = rd, m = rd;
	U(i, 1, n){
		a[i] = rd;
		U(j, 1, len) if(a[i] % (del[j] * del[j]) == 0) T[j].add(i, 1);
	} 
	while(m --){
		char C; cin >> C;
		if(C == 'U'){
			int i = rd, x = rd;
			U(j, 1, len){
				if(a[i] % (del[j] * del[j]) == 0) T[j].add(i, -1);
				if(x % (del[j] * del[j]) == 0) T[j].add(i, 1);
			} a[i] = x;
		}
		else{
			int l = rd, r = rd;
			ll res = 1ll * (r - l + 1) * (r - l + 1 - 1) / 2 + (r - l + 1);
			U(j, 1, len){
				int cnt = T[j].Q(r) - T[j].Q(l - 1);
				if(c[del[j]] & 1) res -= 1ll * cnt * (cnt - 1) / 2 + cnt;
				else res += 1ll * cnt * (cnt - 1) / 2 + cnt;
			} printf("%lld\n", res);
		}
	}
	return ;
}
```
