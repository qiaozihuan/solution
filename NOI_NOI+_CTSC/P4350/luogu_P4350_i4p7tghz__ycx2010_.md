先将 $t_k$ 排序，删边操作转换为加边。

观察发现 $2$ 操作中改变 $i$ 遍历的顺序，结果不变，对于 $(b)$，修改前后其他点的度数不变。

特殊情况是纯环，最后一个点会出现自环，根据题目描述无法删除，所以 $n' = n-cnt0-cnt2+纯环数量,m'=m-cnt2+纯环数量$。

于是问题变为维护动态加边的纯环数量，用并查集维护出连通块的点数和度数为 $2$ 的节点的点数即可。

时间复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 300010;
int fa[N], cnt[N], siz[N], d[N];
pair<int, int> ans[N];

struct Edge {
	int u, v, w;
} edge[N];

int find(int u) {
	return fa[u] == u ? u : fa[u] = find(fa[u]);
}

int is_hoop(int u) {
	if (find(u) == u) {
		return (cnt[u] == siz[u]);
	}
	return 0;
}

bool cmp(Edge AA, Edge BB) {
	return AA.w > BB.w;
}

int main() {
	int n, m, q;
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i ++ ) fa[i] = i, siz[i] = 1;
	for (int i = 1; i <= m; i ++ ) {
		int u, v, w;
		scanf("%d%d%d", &u, &v, &w);
		edge[i] = {u, v, w};
	}
	sort(edge + 1, edge + m + 1, cmp);
	scanf("%d", &q);
	vector<pair<int, int>> v;
	for (int i = 1; i <= q; i ++ ) {
		int x;
		scanf("%d", &x);
		v.push_back({x, i});
	}
	sort(v.begin(), v.end());
	reverse(v.begin(), v.end());
	int j = 0, cnt0 = n, cnt2 = 0, mm = 0, huan = 0;
	for (auto t : v) {
		while (j + 1 <= m && edge[j + 1].w >= t.first) {
			j ++ ;
			int u = edge[j].u, v = edge[j].v, ch = 0;
			mm ++ ;
			d[u] ++ , d[v] ++ ;
			if (d[u] == 1) {
				cnt0 -- ;
			} else if (d[u] == 2) {
				cnt2 ++ ;
				ch ++ ;
			} else if (d[u] == 3) {
				cnt2 -- ;
				ch -- ;
			}
			if (d[v] == 1) {
				cnt0 -- ;
			} else if (d[v] == 2) {
				cnt2 ++ ;
				ch ++ ;
			} else if (d[v] == 3) {
				cnt2 -- ;
				ch -- ;
			}
			int uu = find(u), vv = find(v);
			if (uu == vv) {
				huan -= is_hoop(uu);
				cnt[uu] += ch;
				huan += is_hoop(uu);
			} else {
				huan -= is_hoop(uu);
				huan -= is_hoop(vv);
				fa[vv] = uu;
				cnt[uu] += cnt[vv] + ch;
				siz[uu] += siz[vv];
				huan += is_hoop(uu);
			}
		}
		int tn = n - cnt0 - cnt2 + huan;
		int tm = mm - cnt2 + huan;
		ans[t.second] = {tn, tm};
	}
	for (int i = 1; i <= q; i ++ )
		printf("%d %d\n", ans[i].first, ans[i].second); 
	return 0;
}
```
