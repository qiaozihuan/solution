首先在原牌堆中就已经连续的牌一定不会再拆开了，可以缩起来。

考虑一张牌能够移动的条件：

- 压着它的牌都能够移动；

- 压着 **比它恰好大一的牌** 的牌都能够移动；

注意 $n$ 不可移动。

这样我们根据 **$a, b, c \cdots$ 能够移动， $x$ 才能移动** 分别建出 $a, b, c \cdots \to x$ 的边。

显然游戏有解当且仅当图是一个 DAG，而最少步数就是缩后的牌数 $- 1$（大小为 $n$ 的牌不需要移动）。

然后就可以用拓扑排序判断游戏是否有解，同时顺便用 `bitset` 维护出第二问的答案。

瓶颈在于 `bitset` 维护第二问的答案，时间复杂度为 $\mathcal{O}(\frac{n^2}{\omega})$。

注意输出要求。

```cpp
# include <cstdio>
# include <vector>
# include <bitset>

const int MAXN = 5e4 + 5;

int n, m;

std::vector<int> vec[MAXN << 1], G[MAXN << 1];

int fa[MAXN << 1];
int mp[MAXN << 1], nxt[MAXN << 1], val[MAXN << 1];

int deg[MAXN << 1];

int que[MAXN << 1], *hd = que, *tl = que;

std::bitset<MAXN> bit[MAXN];

int main() {
	
	int T, id = 0;
	scanf("%d %d %d", &T, &n, &m);
	for (int i = 1; i <= n; ++i) fa[i] = i;
	for (int i = 1; i <= m; ++i) {
		int x;
		scanf("%d", &x), vec[i].resize(x);
		for (int j = 0; j < x; ++j) 
			id ++, scanf("%d", &vec[i][j]), mp[ vec[i][j] ] = id, val[id] = vec[i][j];
	}
	id = 0, deg[ mp[n] ] = 1;
	for (int i = 1; i <= m; ++i) {
		if (!vec[i].empty()) id ++;
		for (int j = 1; j < vec[i].size(); ++j) {
			id ++;
			if (vec[i][j] == vec[i][j - 1] - 1) fa[id] = fa[id - 1];
			else G[id].push_back(fa[id - 1]), nxt[ fa[id - 1] ] = id, deg[ fa[id - 1] ] ++;
		}
	}
	id = 0;
	for (int i = 1; i <= m; ++i) {
		for (int j = 0; j < vec[i].size(); ++j) {
			id ++;
			if ((!j || vec[i][j] != vec[i][j - 1] - 1) && nxt[ fa[ mp[ vec[i][j] + 1 ] ] ]) 
				G[ nxt[ fa[ mp[ vec[i][j] + 1 ] ] ] ].push_back(id), deg[id] ++;
		}
	}
	int tot = 0;
	for (int i = 1; i <= n; ++i) 
		if (fa[i] == i) ++tot, bit[i].set(i);
		
	for (int i = 1; i <= n; ++i)
		if (fa[i] == i && deg[i] == 0) *tl ++ = i;
	
	while (hd != tl) {
		int u = *hd ++;
		for (int k : G[u]) {
			deg[k] --, bit[k] |= bit[u];
			if (deg[k] == 0) *tl ++ = k;
		}
	}
	bool flg = true;
	for (int i = 1; i <= n; ++i)
		if (val[i] != n && fa[i] == i && deg[i]) flg = false;
	
	puts(flg ? "YES" : "NO");
	if (flg) printf("%d\n", tot - 1);
	for (int i = 1; i <= n; ++i) 
		printf("%d\n", deg[ fa[ mp[i] ] ] ? -1 : bit[ fa[ mp[i] ] ].count());
	
	return 0;
}
```
