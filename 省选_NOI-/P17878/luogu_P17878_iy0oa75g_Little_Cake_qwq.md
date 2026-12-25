对于中位数考虑二分答案。假设判定 $mid$ 时，连通块权值 $\ge mid$ 的个数为 $a$，$\lt mid$ 的个数为 $b$。最后需要最大化 $a-b$ 使得其 $\gt0$。

最大化 $a-b$ 时，考虑树形 DP。令 $1$ 为根。对于每个节点，我们维护状态 $(f_u,D_u)$ 表示 $u$ 子树内的 $a-b$ 的最大值、$u$ 连通块的权值和。

显然在没有任何儿子的时候状态为 $(0,w_u)$。对于每条树边 $(u,v)$。对于儿子 $v$，要么合并：$f_u\leftarrow S_v,D_u\leftarrow D_v$；或者断开：$f_u\leftarrow S_v+val(D_v)$。

然鹅只需要保留最大的 $f_u$ 和 $f_u-1$ 对应的 $(f_u,D_u)$。因为操作后 $f_u$ 无论 $D_u$ 怎么选都可以断开这条边来保证 $(f_u-1,0)$ 的贡献。

发现上面这个相当于是对 $f_u$ 的奇偶分别求解，那就可以用一个类似于背包的转移来搞了。时间复杂度 $O(n\log V)$。

:::success[AC code]
```cpp
#define go(u) for(int i = hd[u]; i; i = G[i].nxt)
const int N = 1e5 + 8;
int n;
ll w[N];
struct edge {
	int v, nxt;
}G[N << 1];
int tot, hd[N];
void addedge(int u, int v) {
	G[++tot].v = v;
	G[tot].nxt = hd[u];
	hd[u] = tot;
} 
int cnt, dfn[N], seq[N];
void dfs(int u, int fa) {
	dfn[u] = ++cnt;
	seq[cnt] = u;
	go(u) {
		int v = G[i].v;
		if(v == fa) continue;
		dfs(v, u);
	}
}
PLL mx[N][2], tmp[N][2];
PLL get(PLL x, PLL y) {
	if(x.fir == y.fir) return x.sec > y.sec? x: y;
	return x.fir > y.fir? x: y;
}
int val(ll x) {
	return x >= 0? 1: -1;
}
bool chk(ll mid) {
	req(i, n, 1) {
		int u = seq[i];
		mx[u][0] = mkp(0, w[u]);
		mx[u][1] = mkp(-INF, -INF);
		go(u) {
			int v = G[i].v;
			if(dfn[v] < dfn[u]) continue;
			tmp[u][0] = mx[u][0];
			tmp[u][1] = mx[u][1];
			mx[u][0] = mx[u][1] = mkp(-INF, -INF);
			rep(j, 0, 1) rep(k, 0, 1) {
				mx[u][(j + k) & 1] = get(mx[u][(j + k) & 1], 
					mkp(tmp[u][j].fir + mx[v][k].fir, tmp[u][j].sec + mx[v][k].sec));
				mx[u][(j + k + 1) & 1] = get(mx[u][(j + k + 1) & 1], 
					mkp(tmp[u][j].fir + mx[v][k].fir + val(mx[v][k].sec - mid), tmp[u][j].sec));
			}
		}
	}
	return mx[1][0].fir + val(mx[1][0].sec - mid) > 0;
}
void init() {
	tot = cnt = 0;
	rep(i, 1, n) hd[i] = 0;
}
void solve() {
	init();
	read(n);
	rep(i, 1, n) read(w[i]);
	rep(i, 2, n) {
		int u, v;
		read(u), read(v);
		addedge(u, v);
		addedge(v, u);
	}
	dfs(1, 0);
	ll l = -INF, r = INF, ans;
	while(l <= r) {
		ll mid = (l + r) >> 1;
		if(chk(mid)) l = mid + 1, ans = mid;
		else r = mid - 1;
	}
	print(ans); print('\n');
}
signed main()
{
	int C, T; read(C), read(T);
	while(T--) solve();
	return 0;
}
```
:::
