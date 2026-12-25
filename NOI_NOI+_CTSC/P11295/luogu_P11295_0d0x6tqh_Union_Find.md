这道题比较难刻画的一个点就是如何表示种类数。常见的方法是用这种颜色最前的一个点来表示，但是在这题里就不太合适。因为一个点会消失，所以我们尝试刻画的时间轴。

我们定义 $t_i$ 表示 $i$ 这个点在第 $t_i$ 次询问的时候变成 $0$，如果不会变成 $0$，$t_i = d + 1$。如果一开始就是 $0$，$t_i = 0$。如果在一个时间点，一个点的祖先里所有和它颜色相同的点都变成了 $0$，那么一直到它消失，它的子树内就有了 $1$ 的贡献。所以我们可以用 $L$ 表示这个点祖先全部消失的时间点，$R$ 表示自己消失的时间点，用 $dfn$ 刻画子树，我们就会发现这其实就是一个矩阵加，然后单点查询。可以转化成单点加，矩阵查。

二维树状数组开不下，我们要用离线二维数点。这一部分比较简单，就是板子，不会的具体看代码。

剩下的就是求 $t_i$ 了。树链剖分似乎可以，但是我们不喜欢大的数据结构，所以考虑二分。对于一个点，如果二分到 $mid$，就判断当前的子树内有多少个询问的点，和 $b_i$ 比较。但是这样子 check 就炸了。考虑可以整体二分。

我们整体二分，然后对于 $[l,mid]$ 的点加进树状数组里，时间复杂度就是 $O(d\log d\log n)$ 的，虽然 $d \le 2 \times 10^6$，但是整体二分和树状数组常熟很小，时限也很大，可以通过。

最后时间复杂度就是整体二分和离线二维数点，$O(d\log d\log n + d\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define N 200005
#define M 2000005
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
int n, m, a[N], c[N], h[M], u, v, q[N], q1[N], q2[N], tim[N];
int dfn[N], sz[N], ex, t[N];
int tr[N];
vector <int> e[N];
struct PT{
	int y, val;
};
vector <PT> dot[M];
il void add(int x, int k){for (int i = x; i <= n; i += (i & (-i))) tr[i] += k;}
il int ask(int x){int ans = 0;for (int i = x; i >= 1; i -= (i & (-i))) ans += tr[i];return ans;}

void dfs_init(int u, int fa){
	dfn[u] = ++ex, sz[u] = 1;
	for (int v : e[u]) if (v != fa) dfs_init(v, u), sz[u] += sz[v];
}
void solve(int l, int r, int ql, int qr){
	if (ql > qr) return ;
	if (l == r){
		for (int i = ql; i <= qr; i++) t[q[i]] = l;
		return ;
	}int mid = (l + r) >> 1, c1 = 0, c2 = 0, cnt = ql - 1, qmid;
	for (int i = l; i <= mid; i++) add(dfn[h[i]], 1);
	for (int i = ql; i <= qr; i++){
		int u = q[i], tmp = ask(dfn[u] + sz[u] - 1) - ask(dfn[u] - 1);
		if (tmp >= a[u]) q1[++c1] = q[i];
		else a[u] -= tmp, q2[++c2] = q[i];
	}for (int i = max(l, 1); i <= mid; i++) add(dfn[h[i]], -1);
	for (int i = 1; i <= c1; i++) q[++cnt] = q1[i];
	qmid = cnt;
	for (int i = 1; i <= c2; i++) q[++cnt] = q2[i];
	solve(l, mid, ql, qmid), solve(mid + 1, r, qmid + 1, qr);
}
void insert(int ax, int bx, int ay, int by){
	dot[ax].push_back(PT{ay, 1}), dot[ax].push_back(PT{by + 1, -1}), 
	dot[bx + 1].push_back(PT{ay, -1}), dot[bx + 1].push_back(PT{by + 1, 1});
}
void dfs_insert(int u, int fa){
	int lst = tim[c[u]];
	if (lst < t[u]) insert(lst + 1, t[u], dfn[u], dfn[u] + sz[u] - 1), tim[c[u]] = t[u];
	for (int v : e[u]) if (v != fa) dfs_insert(v, u);
	tim[c[u]] = lst;
}
int main(){
	n = rd(), m = rd();
	for (int i = 1; i <= n; i++) a[i] = rd();
	for (int i = 1; i <= n; i++) c[i] = rd();
	for (int i = 1; i <= m; i++) h[i] = rd();
	for (int i = 1; i < n; i++) u = rd(), v = rd(), e[u].push_back(v), e[v].push_back(u);
	for (int i = 1; i <= n; i++) q[i] = i;
	dfn[0] = 1e9;
	dfs_init(1, 0);
	solve(0, m + 1, 1, n);
	dfs_insert(1, 0);
	for (int i = 1; i <= m; i++){
		for (auto p : dot[i]) add(p.y, p.val);
		printf ("%d ", ask(dfn[h[i]]));
	} 
	return 0;
}

```
