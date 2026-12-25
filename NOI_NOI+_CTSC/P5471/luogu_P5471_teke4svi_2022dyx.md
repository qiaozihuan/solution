树套树是可以通过的！

树套树传统做法其他题解已经写得很清楚了，点数 $O(n \log^2 n)$ 边数 $O(m \log^2 n)$ 咋看咋过不去。但是实际上我们可以对树套树进行魔改。

首先要解决的是空间的问题。这里我们发挥小巧思，加入一个点的时候只在外层树的叶子节点处插入，外层树的非叶子节点可以通过对内层树进行持久化的线段树合并来求出。这样子预处理就能做到时空 $O(n \log n)$ 了。

有点小细节：内层树只能对坐标开，但是纵坐标是可能重合的，这怎么办呢？我们考虑在每个内层树的叶子节点处维护一个 `vector` 表示其所对应的点都有哪些，合并的时候暴力合并即可。由于一个点只会被合并最多 $O(\log n)$ 次所以不会影响时空复杂度。

然后是边数，这里我们直接隐式建边，这样虽然边数 $O(m \log^2 n)$ 但是不会计入空间里，于是空间复杂度 $O(n \log n + m)$，时间复杂度 $O(n \log n + m \log^3 n)$。看着很慢但是严重跑不满所以稍微注意一点常数就可过。

代码：

```cpp
#include <bits/stdc++.h> 
#define ls(x) (tree[x].lson)
#define rs(x) (tree[x].rson)
#define mid ((l + r) >> 1)
using namespace std;
constexpr int N = 7e4 + 5;
constexpr int M = 1.5e5 + 5;
constexpr int L = 2243531;
int n, m, w, h, rt[N << 2], idx, dis[L];
bitset <L> vis;
priority_queue <pair <int, int> > qu;
struct Point { int x, y; } a[N];
struct Jump { int t, x1, x2, y1, y2; } E[M]; 
vector <int> v[N], e[N];
struct Node { int lson, rson; vector <int> son; } tree[L];
inline void check(int x, int y) {
	if (dis[x] <= y) return; 
	dis[x] = y, qu.push({-y, x});
}
void modify(int l, int r, int &x, int y, int z) {
	if (!x) x = ++idx;
	if (l == r) return (tree[x].son.push_back(z)), void();
	if (y <= mid) modify(l, mid, ls(x), y, z);
	else modify(mid + 1, r, rs(x), y, z);
}
void merge(int l, int r, int &x, int y, int z) {
	if (!y || !z) return (x = y ^ z), void();
	if (!x) x = ++idx;
	if (l == r) {
		for (int i : tree[y].son) tree[x].son.push_back(i);
		for (int i : tree[z].son) tree[x].son.push_back(i);
		return;
	}
	merge(l, mid, ls(x), ls(y), ls(z)), merge(mid + 1, r, rs(x), rs(y), rs(z)); 
}
void query(int l, int r, int x, int y, int z, int o) {
	if (!x) return;
	if (y <= l && r <= z) return check(x, o);
	if (y <= mid) query(l, mid, ls(x), y, z, o);
	if (z > mid) query(mid + 1, r, rs(x), y, z, o); 
}
void build(int l, int r, int x) {
	if (l == r) {
		for (int i : v[l]) modify(1, h, rt[x], a[i].y, i);
		return;
	}
	build(l, mid, x << 1), build(mid + 1, r, (x << 1) ^ 1);
	merge(1, h, rt[x], rt[x << 1], rt[(x << 1) ^ 1]);
}
void query(int l, int r, int x, int x1, int x2, int y1, int y2, int o) {
	if (x1 <= l && r <= x2) return query(1, h, rt[x], y1, y2, o);
	if (x1 <= mid) query(l, mid, x << 1, x1, x2, y1, y2, o);
	if (x2 > mid) query(mid + 1, r, (x << 1) ^ 1, x1, x2, y1, y2, o);
} 
int main() {
	cin.tie(0) -> sync_with_stdio(false);
	cin >> n >> m >> w >> h, idx = n;
	for (int i = 1; i <= n; ++i) cin >> a[i].x >> a[i].y, v[a[i].x].push_back(i);
	for (int i = 1, x; i <= m; ++i) cin >> x >> E[i].t >> E[i].x1 >> E[i].x2 >> E[i].y1 >> E[i].y2, e[x].push_back(i);
	build(1, w, 1), memset(dis, 0x3f, sizeof dis), dis[1] = 0, qu.push({0, 1});
	while(qu.size()) {
		int x = qu.top().second; qu.pop();
		if (vis[x]) continue;
		vis[x] = true;
		if (x <= n) for (int i : e[x]) query(1, w, 1, E[i].x1, E[i].x2, E[i].y1, E[i].y2, dis[x] + E[i].t);
		else {
			if (ls(x)) check(ls(x), dis[x]);
			if (rs(x)) check(rs(x), dis[x]);
			for (int i : tree[x].son) check(i, dis[x]);
		}
	}
	for (int i = 2; i <= n; ++i) cout << dis[i] << '\n';
}
```
