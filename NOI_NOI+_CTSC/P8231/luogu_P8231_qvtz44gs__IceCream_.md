注意到二维单点修改，子矩阵查询，并且对于每个询问，都是具有可二分性的，考虑整体二分加二维树状数组。

因为我们每次在分左右区间的时候，是需要第 $1$ 到 $mid$ 天的这些修改，所以我们可以先不急着清空树状数组，把分到右边的询问先整体二分一下再清空即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/h6su6q7c.png)

::::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

bool st;

const int N = 500 + 5, M = 5e4 + 5, V = 1e5 + 5;
int n, m, q, a[N][N];

struct BIT {
	long long tree[N][N];
	int lowbit (int x) { return x & (-x); }
	void modify (int x, int y, long long z) { for (int i = x; i <= n; i += lowbit (i)) for (int j = y; j <= m; j += lowbit (j)) tree[i][j] += z; }
	long long query (int x, int y) { long long ret = 0; for (int i = x; i; i -= lowbit (i)) for (int j = y; j; j -= lowbit (j)) ret += tree[i][j]; return ret; }
	long long Query (int l, int r, int L, int R) { return query (L, R) - query (L, r - 1) - query (l - 1, R) + query (l - 1, r - 1); }
} Tree;

struct Query {
	int id, x, y, X, Y; long long cnt;
} Q[M], q1[M], q2[M];

long long ans[M];
int t, tot, ll[M], p[M];
struct Modify {
	int x, y; long long z;
} T[V]; 

void solve (int l, int r, int L, int R) {
	if (l > r || L > R) return ;
	if (L == R) {
		for (int i = l; i <= r; ++i) ans[Q[i].id] = L;
		return ;
	}
	
	int mid = L + ((R - L) >> 1), cnt1 = 0, cnt2 = 0;
	for (int j = ll[L + 1]; j <= ll[mid + 1] + p[mid + 1] - 1; ++j) Tree.modify (T[j].x, T[j].y, -T[j].z);
	for (int i = l; i <= r; ++i) {
		long long tmp = Tree.Query (Q[i].x, Q[i].y, Q[i].X, Q[i].Y);
		if (tmp >= Q[i].cnt) q2[++cnt2] = Q[i];
		else q1[++cnt1] = Q[i];
	}
	for (int i = 1; i <= cnt1; ++i) Q[l + i - 1] = q1[i];
	for (int i = 1; i <= cnt2; ++i) Q[l + cnt1 + i - 1] = q2[i];
	solve (l + cnt1, r, mid + 1, R);
	for (int j = ll[L + 1]; j <= ll[mid + 1] + p[mid + 1] - 1; ++j) Tree.modify (T[j].x, T[j].y, T[j].z); // 在这里再清空 
	solve (l, l + cnt1 - 1, L, mid);
}

bool ed;

int main () {

	ios::sync_with_stdio (false);
	cin.tie (0); cout.tie (0);
	
	cerr << "[Memory] " << (&st - &ed) / 1024 / 1024 << " MB\n";
	
	cin >> n >> m;
	for (int i = 1; i <= n; ++i) for (int j = 1; j <= m; ++j) {
		cin >> a[i][j];
		Tree.modify (i, j, a[i][j]);
	}
	cin >> q;
	for (int i = 1; i <= q; ++i) {
		Q[i].id = i;
		cin >> Q[i].x >> Q[i].y >> Q[i].X >> Q[i].Y >> Q[i].cnt;
	}
	cin >> t;
	for (int i = 1; i <= t; ++i) {
		cin >> p[i]; ll[i] = tot + 1;
		for (int j = 1; j <= p[i]; ++j) {
			++tot;
			cin >> T[tot].x >> T[tot].y >> T[tot].z;
		}
	}
	solve (1, q, 0, t);
	for (int i = 1; i <= q; ++i) {
		if (ans[i] == t) cout << -1 << ' ';
		else cout << ans[i] << ' ';
	}
	
	return 0;
}
```
::::
