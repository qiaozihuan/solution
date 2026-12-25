每一步要不然一步跳到终点要不然跳到能跳的最高位置。这里稍微证明一下：若可以跳到终点，则必然一步跳到，否则必然再跳大于等于两步，我们这一个位置和再跳两步准备跳到的位置中的转折位置就是就是我们这一步要跳的位置，若我们不跳到能跳的最高位置，下一步能跳到的位置集合必然是能跳的最高位置的能跳到的点集的子集，所以不如跳到能跳的最高位置这样我们再下一步有严格最多的选择。

然后我们贪心即可，考虑倍增优化贪心。这里需要先预处理出所有的点尽力往高跳位置。

我们考虑建立图的大根笛卡尔重构树（就是按照从低到高枚举点，将点在原图上的若干已经建好的邻居连通块的重构树的根的父亲设为这个节点，这样建出的重构树，因为和序列的笛卡尔树逻辑相同，我称其为笛卡尔重构树），每一个点尽力向上跳能跳到的节点必定是自己能跳到的最远的祖宗，一个点能跳到的点是这个祖宗所在子树的全部节点，我们在这个树上倍增即可，判断一个 $k$ 级跳节点是否能跳到答案使用 DFS 序判断树上节点祖孙关系，然后只需要一个倍增数组，只需要倍增一次。

关于建树，再详细写两句，我们双指针扫描按点高排序的全部点，欲知道 $l$ 号点能跳到的最高点时，建立出全部高度小于这个点高度加 $l$ 的点的笛卡尔大根笛卡尔重构森林，$l$ 所在的连通块的重构树的根就是 $l$ 号点能跳到的最高点。

代码量是中等的。

```cpp
#define MAXN 1000005
int h, w, l, Px[MAXN], Py[MAXN], fa[MAXN], dsufa[MAXN], dfn[MAXN], ed[MAXN], anc[MAXN][19];
array_fs<int, MAXN> son;
pii a[MAXN];
int getfa(int id) {
	return dsufa[id] == id ? id : (dsufa[id] = getfa(dsufa[id]));
}
vi id[MAXN];
inline void add(int x) {
	if (id[Px[x]][Py[x] - 1]) {
		if (getfa(id[Px[x]][Py[x] - 1]) != x) {
			fa[getfa(id[Px[x]][Py[x] - 1])] = x;
			dsufa[getfa(id[Px[x]][Py[x] - 1])] = x;
		}
	}
	if (id[Px[x]][Py[x] + 1]) {
		if (getfa(id[Px[x]][Py[x] + 1]) != x) {
			fa[getfa(id[Px[x]][Py[x] + 1])] = x;
			dsufa[getfa(id[Px[x]][Py[x] + 1])] = x;
		}
	}
	if (id[Px[x] - 1][Py[x]]) {
		if (getfa(id[Px[x] - 1][Py[x]]) != x) {
			fa[getfa(id[Px[x] - 1][Py[x]])] = x;
			dsufa[getfa(id[Px[x] - 1][Py[x]])] = x;
		}
	}
	if (id[Px[x] + 1][Py[x]]) {
		if (getfa(id[Px[x] + 1][Py[x]]) != x) {
			fa[getfa(id[Px[x] + 1][Py[x]])] = x;
			dsufa[getfa(id[Px[x] + 1][Py[x]])] = x;
		}
	}
}
inline bool is_sub(int x, int y) {
	return dfn[x] >= dfn[y] && dfn[x] <= ed[y];
}
void dfs(int id) {
	dfn[id] = ++dfn[0];
	for (int i : son[id]) {
		dfs(i);
	}
	ed[id] = dfn[0];
}
signed main() {
	cin >> h >> w >> l;
	for (int i = 0; i <= h + 1; i++) {
		id[i].resize(w + 5);
	}
	for (int i = 1, cnt = 0; i <= h; i++) {
		for (int j = 1; j <= w; j++) {
			cin >> a[++cnt].second;
			dsufa[a[cnt].first = cnt] = cnt;
			Px[cnt] = i;
			Py[cnt] = j;
		}
	}
	sort(a + 1, a + h * w + 1, [](pii x, pii y) {
		return x.second < y.second;
	});
	for (int l = 1, r = 0; l <= h * w; l++) {
		while (r < h * w && a[r + 1].second <= a[l].second + ::l) {
			id[Px[a[r + 1].first]][Py[a[r + 1].first]] = a[r + 1].first; 
			add(a[++r].first);
		}
		anc[a[l].first][0] = getfa(a[l].first);
	}
	int root = getfa(1);
	for (int i = 1; i <= h * w; i++) {
		son[fa[i]].push_back(i);
	}
	dfs(root);
	for (int i = 1; i <= 18; i++) {
		for (int j = 1; j <= h * w; j++) {
			anc[j][i] = anc[anc[j][i - 1]][i - 1];
		}
	}
	multiple_cases(Q) {
		int a, b, c, d;
		cin >> a >> b >> c >> d;
		a = id[a][b];
		b = id[c][d];
		if (a == b) {
			cout << "0\n";
			continue;
		}
		if (is_sub(b, a)) {
			cout << "1\n";
			continue;
		}
		int ans = 0;
		for (int k = 18; ~k; --k) {
			if (!is_sub(b, anc[a][k])) {
				a = anc[a][k];
				ans += 1 << k;
			}
		}
		if (ans > h * w) {
			cout << "-1\n"; 
		} else {
			cout << ans + 1 << '\n';
		}
	}
	return 0;
}
```
