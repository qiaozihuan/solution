0.5h 秒了。/oh

---

首先做一步转化，把点权和约束换成要删去的点权和约束。考虑对于每一个连通分支单独处理。考虑一颗搜索树，能根据这棵树的约束得到这个连通分支中所有点要减去的点权关于其中一个点的值。

有点抽象。具体一点，其中钦定一个点的要减去的点权，假设为 $u$ 要删去的 $x$，那么根据所有连着这个点的边，假设 $(u,v,w)$ 表示 $u$ 要删去的点权和 $v$ 要删去的点权和为 $w$，那么这指出 $v$ 要删去的点权是 $-x+w$。

那么根据一颗搜索树，可以得到所有在 $u$ 点所在的连通分支中的点 $v$ 可以表示为 $\pm x+q_v$。然后把这些值加起来可以得到该连通分支的要删去的点权和，其本质是一个关于 $x$ 的一次函数。那么我们只用考虑 $x$ 的上下界和是否有解。

注意到还有很多非树边没处理，这对应了很多线性方程。这约束了 $x$ 的范围。同时还有每个点删去的不能超过每个点本身的权值。以上就是全部约束。

---

```cpp
const int N = 5e5 + 10, M = 6e6 + 10;
const ll inf = LLONG_MAX;
int n, m, p[N];
int ver[M], cst[M], hd[N], nxt[M], nE;
ll a[N], b[N], lx, rx, sa, sb, mn, mx;
bool vis[N], flag = true;
inline void add(int u, int v, int w) {
	ver[++nE] = v;
	cst[nE] = w;
	nxt[nE] = hd[u];
	hd[u] = nE;
}
void dfs(int u) {
	sa += a[u], sb += b[u];
	vis[u] = true;
	if (a[u] == 1) {
		lx = max(lx, -b[u]);
		rx = min(rx, p[u] - b[u]);
	} else {
		lx = max(lx, b[u] - p[u]);
		rx = min(rx, b[u]);
	}
	for (int e = hd[u]; ~e; e = nxt[e]) {
		int v = ver[e], w = cst[e];
		if (vis[v] == false) {
			a[v] = -a[u];
			b[v] = w - b[u];
			dfs(v);
		} else {
			if (a[v] + a[u] == 0) {
				if (b[v] + b[u] != w) flag = false;
			} else {
				if ((b[v] + b[u] - w) & 1) flag = false;
				else {
					ll x = -(b[v] + b[u] - w) / (a[v] + a[u]);
					lx = max(lx, x);
					rx = min(rx, x);
				}
			}
		}
	}
}
signed main() {
	rin >> n >> m;
	for (int i = 1; i <= n; ++i) rin >> p[i];
	memset(hd, -1, sizeof(hd));
	for (int i = 1, u, v, w; i <= m; ++i) {
		rin >> u >> v >> w;
		add(u, v, p[u] + p[v] - w);
		add(v, u, p[u] + p[v] - w);
	}
	for (int i = 1; i <= n; ++i)
		if (vis[i] == false) {
			a[i] = 1, b[i] = 0;
			lx = 0, rx = inf;
			sa = sb = 0;
			dfs(i);
			if (lx > rx) flag = false;
			if (sa >= 0) {
				mn += sa * lx + sb;
				mx += sa * rx + sb;
			} else {
				mn += sa * rx + sb;
				mx += sa * lx + sb;
			}
		}
	if (flag == false) cout << "NIE" << endl;
	else cout << mn << " " << mx << endl;
	return 0;
}
```
