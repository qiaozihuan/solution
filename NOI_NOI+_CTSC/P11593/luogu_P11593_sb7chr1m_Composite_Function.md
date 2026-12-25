首先先考虑一个 poly 做法。将原来格子 $(x,y)$ 上的值称作 $a_{x,y}$。

注意到一个点的值特别大是没有意义的。下面记仅保留 $\ge i$ 的点时 $(x,y)$ 处的四联通分量大小是 $f(x,y,i)$（若 $a_{x,y} < i$ 则视作 $0$）。那么 $(x,y)$ 的点的大小对 $f(x,y,i)+i-1$ 取 min 是不影响结果的。这很简单，因为在已经拿了 $i$ 个金币的前提下要想最终拿到 $(x,y)$ 上的金币至多把当前联通分量给取完。我们记此时的值为 $a'_{x,y}$。

然后可以开始大胆猜结论：答案就是经过所有上述操作后的边界最大值。

正确性证明（口胡）：

首先答案不会超过上述最大值。只用说明可以取到上述最大值即可。

起点是不重要的，因为一开始身上没有金币，想走到哪里都可以。只用保证终点在边界处即可。事实上终点是 $(x,y)$ 的答案就是 $a'_{x,y}$。

考虑仅保留 $\ge i$ 的格子时 $(x,y)$ 所在联通分量，当 $i$ 从小往大的收缩的过程。如果确实收缩了至少一个尚未被删除的格子。那么我们取一个收缩边界上的点即可。此时不影响结果。

反之，我们就沿着此时联通分量的边界上取一个，然后视作把这个格子删掉，由边界可知其余点不会因为这个点的删去联通性改变。假设一共连续进行了上述 $k$ 次，即第 $i,...,i+k-1$ 个金币都需要从这个联通分量里取。因为 $i+k-1 \le a'_{x,y} = \min\{f(x,y,i)+i-1\}$ 可知着一定是可行的。

当然比赛时这不重要。我们暴力作上面的操作得到一个 $\Theta(nmd^2\alpha)$。使用可撤销并查集有 $\Theta(nm(\log(nm)+d)\alpha)$ 的做法。直接倒着做只用可以得到一个 $\Theta(nmd\alpha)$ 的做法。

这很 naive。注意到 CF571D Campus 的做法。考虑建立一颗 kruskal 重构树，每次只用在根节点处加入一个 chkmin 的 tag，最后 dfs 扫一遍即可。但根节点数量可能很多，这里的 trick 是每次只用在合并的时候打 tag。因为 $f(x,y,i)\not=f(x,y,i-1)$ 只有在加入所有 $i-1$ 点的时候 $(x,y)$ 处有连通分量被合并了才发生，而如果 $f(x,y,i)=f(x,y,i-1)$ 那么 $f(x,y,i)+i-1>f(x,y,i-1)+i-1-1$，所以加入 $i$ 的格子对 $(x,y)$ 是没有用的。

这样就得到一个复杂度 $\Theta(nm\alpha)$ 的做法。

---

以下 Sol1 是 $\Theta(nmd\alpha)$ 的做法，Sol2 是 $\Theta(nm\alpha)$ 的做法。

```cpp
#include <bits/stdc++.h>
using namespace std;

inline int read() {
	int res = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9') ch = getchar();
	while (ch >= '0' && ch <= '9') res = (res << 1) + (res << 3) + (ch ^ 48), ch = getchar();
	return res;
}

const int N = 1e6 + 10;
int n, m, tot, mx, a[N];
inline int id(int x, int y) {
	return (x - 1) * m + y;
}
namespace Sol1 {
	const int dx[] = {-1, 0, 0, 1};
	const int dy[] = {0, -1, 1, 0};
	int fa[N], siz[N];
	bool ok[N];
	inline int getfa(int x) {
		return fa[x] == x? x : fa[x] = getfa(fa[x]);
	}
	inline void merge(int x, int y) {
		x = getfa(x), y = getfa(y);
		if (x != y) siz[y] += siz[x], fa[x] = y;
	}
	void solve() {
		for (int i = 1; true; ++i) {
//			cout << i << " : " << endl;
//			for (int x = 1; x <= n; ++x, cout << endl)
//				for (int y = 1; y <= m; ++y) cout << a[id(x, y)] << " ";
			bool flag = false;
			for (int x = 1; x <= n; ++x)
				for (int y = 1; y <= m; ++y)
					flag |= (ok[id(x, y)] = a[id(x, y)] >= i) && (x == 1 || x == n || y == 1 || y == m);
			if (!flag) {
				cout << i - 1 << endl;
				break;
			}
			for (int j = 1; j <= tot; ++j) fa[j] = j, siz[j] = 1;
			for (int x = 1; x <= n; ++x)
				for (int y = 1; y <= m; ++y) {
					if (!ok[id(x, y)]) continue;
					for (int k = 0; k < 4; ++k) {
						int X = x + dx[k], Y = y + dy[k];
						if (X >= 1 && X <= n && Y >= 1 && Y <= m && ok[id(X, Y)]) merge(id(x, y), id(X, Y)); 
					}
				}
			for (int j = 1; j <= tot; ++j) a[j] = min(a[j], i + siz[getfa(j)] - 1);
		}
	}
}
namespace Sol2 {
	const int dx[] = {-1, 0, 0, 1};
	const int dy[] = {0, -1, 1, 0};
	int fa[N << 1], siz[N << 1], mn[N << 1], cnt;
	bool ok[N];
	int to[N << 1][2];
	vector<pair<int, int> > pos[N];
	inline int getfa(int x) {
		return fa[x] == x? x : fa[x] = getfa(fa[x]);
	}
	inline void merge(int x, int y, int i) {
		x = getfa(x), y = getfa(y);
		if (x != y) {
			mn[x] = siz[x] + i;
			mn[y] = siz[y] + i;
			++cnt, fa[x] = fa[y] = fa[cnt] = cnt;
			siz[cnt] = siz[x] + siz[y];
			to[cnt][0] = x;
			to[cnt][1] = y;
//			cout << i << " : " << cnt << " -> " << x << " " << y << endl;
		}
	}
	inline void dfs(int u) {
//		cout << u << " " << mn[u] << endl;
		if (to[u][0]) {
			mn[to[u][0]] = min(mn[to[u][0]], mn[u]);
			dfs(to[u][0]);
			mn[to[u][1]] = min(mn[to[u][1]], mn[u]);
			dfs(to[u][1]);
		}
	}
	void solve() {
		for (int x = 1; x <= n; ++x)
			for (int y = 1; y <= m; ++y)
				pos[min(a[id(x, y)], tot)].push_back({x, y});
		for (int i = 1; i <= tot; ++i) fa[i] = i, siz[i] = 1;
		memset(mn, 0x3f, sizeof(mn)), cnt = tot;
		for (int i = tot; i >= 1; --i) {
			for (pair<int, int> pr : pos[i]) {
				int x = pr.first, y = pr.second;
				for (int k = 0; k < 4; ++k) {
					int X = x + dx[k], Y = y + dy[k];
					if (X >= 1 && X <= n && Y >= 1 && Y <= m && ok[id(X, Y)])
						merge(id(x, y), id(X, Y), i);
				}
				ok[id(x, y)] = true;
			}
		}
		mn[cnt] = tot, dfs(cnt);
		int ans = 0;
		for (int x = 1; x <= n; ++x)
			for (int y = 1; y <= m; ++y)
				if (x == 1 || x == n || y == 1 || y == m)
					ans = max(ans, min(a[id(x, y)], mn[id(x, y)]));
		cout << ans << endl;
	}
}
signed main() {
	n = read(), m = read(), tot = n * m;
	for (int i = 1; i <= tot; ++i) mx = max(mx, a[i] = read());
//	if (1ll * tot * mx <= 1e6) Sol1 :: solve();
	Sol2 :: solve();
	return 0;
}
```
