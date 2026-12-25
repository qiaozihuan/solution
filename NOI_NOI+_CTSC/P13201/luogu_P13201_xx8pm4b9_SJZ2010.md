::::warning{open}
本题解介绍的是一种可以通过的乱搞，如想学习正确性有保证的算法可以跳过。
::::

首先考虑要干什么，手玩一下发现要邻接矩阵凑“正方形”。当然这个正方形不是真长这样，是整理后，变成了一堆 $x \times x$，不交的“车连通块”（这里的车是象棋那个车）。

![](https://cdn.luogu.com.cn/upload/image_hosting/h04k211a.png)

上图有两个车连通块。

所以，连向的机器有交的我们先合并起来，这样我们得到了一堆工人数为宽，机器数为长的矩形。对于没有工人开的极其，我们也加进去一个 $(0, 1)$。

我们的目标是用这堆矩形凑正方形，最小化总面积。

**看起来这个啥算法都不对，又有 $n$ 很小，直接爆搜**。

先把已经是正方形的东西丢掉。然后剩下由于我们要凑一个大正方形，所以相当于是一个**整数分解**。**方案数不是很多**，好像大约 $2000$ 种，确实可以搜。

然后我们就是要选矩形凑正方形，直接跑一个背包，然后选出一些东西丢掉，递归进入下一层。

显然这是假的，因为你可能丢错东西。但是！为了避免丢错东西影响太大，我们 `shuffle` 大概 $10$ 次，看起来就可以避免这种问题，正确率似乎相当高。加几个剪枝跑得飞快。

```cpp
mt19937 seed(random_device{}());

const int N = 26;

int n, ans, G[N], fa[N], sz[N], st[N];

int find(int x) {
	return fa[x] == x ? x : fa[x] = find(fa[x]);
}
void merge(int x, int y) {
	if ((x = find(x)) == (y = find(y))) return;
	fa[x] = y;
	sz[y] += sz[x];
	st[y] |= st[x];
}

bool f[N][N];
pii from[N][N];

inline void init(vector < pii > &obj, int len) {
	memset(f, 0, sizeof f);
	f[0][0] = 1;
	for (auto [x, y] : obj) {
		R(u, len, x) {
			R(v, len, y) {
				if (!f[u][v] && f[u - x][v - y]) {
					f[u][v] = 1;
					from[u][v] = {x, y};
				}
			}
		}
	}
}

inline void dfs(int len, vector < pii > obj, int last, int sum) {
	if (sum + len > ans) return;
	if (len <= last || sz(obj) < 4) {
		ans = min(ans, sum + len * len);
		return;
	}
	if (len == 0) {
		ans = min(ans, sum);
		return;
	}
	init(obj, len);
	vi F(len + 1);
	vector < vector < pii > > From(len + 1);
	L(i, 0, len) F[i] = f[i][i];
	L(i, 0, len) From[i] = vector < pii >(from[i], from[i] + len + 1);
	L(x, last, len) {
		if (!F[x] || sum + x * x + len - x > ans) continue;
		auto tmp = obj;
		int u = x, v = x;
		while (u || v) {
			auto [du, dv] = From[u][v];
			tmp.erase(find(all(tmp), (pii){du, dv}));
			u -= du, v -= dv;
		}
		dfs(len - x, tmp, x, sum + x * x);
	}
}

void solve(int T) {
	cin >> n;
	ans = 1e9;
	int all = 0, add = 0;
	L(i, 0, n - 1) {
		G[i] = 0;
		L(j, 0, n - 1) {
			char ch;
			cin >> ch;
			G[i] |= (ch - '0') << j;
			add -= ch - '0';
		}
		all |= G[i];
		sz[i] = 1, fa[i] = i, st[i] = G[i];
		L(j, 0, i - 1) {
			if (G[i] & G[j]) merge(i, j);
		}
	}

	vector < pii > obj;
	int occ = 0;
	L(i, 0, n - 1) {
		if (fa[i] == i) {
			int x = sz[i], y = popc(st[i]);
			if (x == y) add += x * x, occ += x;
			else obj.pb({x, y});
		}
	}
	L(i, 0, n - 1) {
		if (!(all >> i & 1)) obj.pb({0, 1});
	}

	dfs(n - occ, obj, 1, 0);
	sort(all(obj));
	dfs(n - occ, obj, 1, 0);
	reverse(all(obj));
	dfs(n - occ, obj, 1, 0);
    L(_, 1, 8) {
    	shuffle(all(obj), seed);
    	dfs(n - occ, obj, 1, 0);
    }

	cout << "Case #" << T << ": " << ans + add << '\n';
}
```
