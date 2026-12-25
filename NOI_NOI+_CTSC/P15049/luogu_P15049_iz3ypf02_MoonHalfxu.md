带回退操作的想到操作树，树可以用并查集维护，可以用分块维护每个节点所在联通块内所有节点的编号。

注意并查集要可撤销不能路径压缩，但可以按秩合并。

散的块直接暴力查询块内编号是否在当前连通块内就行了。

时间复杂度大概是 $O(n \sqrt{n})$ 的。

:::success[code]
```cpp
#include<bits/stdc++.h>

inline int read() {
	int sum = 0, fish = 1;
	char c = getchar();
	while ((c < '0' || c > '9') && c != '-')c = getchar();
	if (c == '-')fish = -1, c = getchar();
	while (c >= '0' && c <= '9')sum = sum * 10 + (c - '0'), c = getchar();
	return sum * fish;
}
inline void print(int x) {
	if (x < 0)putchar('-'), x = -x;
	if (x < 10)putchar(x + '0');
	else print(x / 10), putchar(x % 10 + '0');
}

using namespace std;
namespace xmx {
	const int N = 5e5+5;
	const int blo = 1200;
	int ksx;
	int n, m;
	struct node {
		int op;
		int fat, val;
	};
	node t[N];
	vector<int>v[N];
	int siz[N];
	int ans[N];
	int fa[N];
	short map[N][450];
	inline int find(const int &x) {
		if (x == fa[x])return x;
		return find(fa[x]);
	}
	inline void dfs(const int &rt) {
		bool flag = 0;
		if (t[rt].op == 1) {
			int mf = find(t[rt].fat);
			if (t[rt].val > siz[mf])ans[rt] = -1;
			else {
				for (int i = 1; i <= ksx; i++) {
					if (t[rt].val > map[mf][i])t[rt].val -= map[mf][i];
					else {
						for (int j = (i - 1) * blo + 1; j <= i * blo; j++) {
							if (find(j) == mf)t[rt].val--;
							if (t[rt].val == 0) {
								ans[rt] = j;
								break;
							}
						}
						break;
					}
				}
			}
		}
		if (t[rt].op == 2) {
			t[rt].fat = find(t[rt].fat), t[rt].val = find(t[rt].val);
			if (t[rt].fat != t[rt].val) {
				flag = 1;
				if (siz[t[rt].fat] > siz[t[rt].val])swap(t[rt].fat, t[rt].val);
				fa[t[rt].fat] = t[rt].val, siz[t[rt].val] += siz[t[rt].fat];
				for (int i = 1; i <= ksx; i++)map[t[rt].val][i] += map[t[rt].fat][i];
			}
		}
		for (auto ax : v[rt])dfs(ax);
		if (flag) {
			for (int i = 1; i <= ksx; i++)map[t[rt].val][i] -= map[t[rt].fat][i];
			fa[t[rt].fat] = t[rt].fat, siz[t[rt].val] -= siz[t[rt].fat];
		}
		return;
	}
	signed main() {
//		cin >> n >> m >> t[0].op;
		n = read(), m = read(), read();
		ksx = (n - 1) / blo + 1;
		for (int i = 1; i <= n; i++) {
			siz[i] = 1, fa[i] = i;
		}
		for (int i = 1; i <= n; i++)map[i][(i - 1) / blo + 1]++;
		for (int i = 1; i <= m; i++) {
//			cin >> t[i].op;
			t[i].op = read();
			if (t[i].op == 1) {
//				cin >> t[i].fat >> t[i].val;
				t[i].fat = read(), t[i].val = read();
				v[i - 1].push_back(i);
			}
			if (t[i].op == 2) {
///				cin >> t[i].fat >> t[i].val;
				t[i].fat = read(), t[i].val = read();
				v[i - 1].push_back(i);
			}
			if (t[i].op == 3) {
//				cin >> t[i].fat;
				v[read()].push_back(i);
			}
		}
		dfs(0);
		for (int i = 1; i <= m; i++)if (t[i].op == 1) {
				print(ans[i]), puts("");
			}
		return 0;
	}
}
signed main() {
//	freopen("D:\\26.9.20\\graph2\\large_samples\\large.02.in", "r", stdin);
//	freopen("graph2.out", "w", stdout);
//	ios::sync_with_stdio(false);
//	cin.tie(nullptr), cout.tie(nullptr);
	xmx::main();
	return 0;
}
```

:::
