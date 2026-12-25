## 思路
cdq 分治，思路类似 P4169，对于每一个点维护坐标和时间，当有一个点得坐标和时间都小于等于它时，更新答案，一共有四个方向，将坐标轴旋转 $90$ 度四次，时间复杂度 $O(n\log^2 n)$。

```cpp
#include <bits/stdc++.h>
#define re register
#define ll long long
using namespace std;

const int N = 200010, INF = 2e9;
int n, m, tot;
long long ans[N][2];
vector<int> X, Y;

int Max(int fi, int se) {
	return fi < se ? se : fi;
} int Min(int fi, int se) {
	return fi < se ? fi : se;
} 

struct IOI {
	int x, y, t, id, v, xx, yy;
} a[N], b[N], c[N];

inline int read() {
	int f = 1, w = 0;
	char ch = getchar();
	while (ch < '0' || ch > '9') {if (ch == '-') f = -1; ch = getchar();}
	while (ch >= '0' && ch <= '9') {w = (w << 3) + (w << 1) + ch - '0'; ch = getchar();}
	return f * w;
}

struct Tree__ {
	int mx[N + 10], mx2[N + 10];
	inline void clearr() {
		for (re int i = 0; i < N + 10; i ++ ) mx[i] = -INF, mx2[i] = INF;
	} inline void clear(int x) {
	    for (re int i = x; i <= N - 10; i += i & -i) mx[i] = -INF, mx2[i] = INF;
	} inline void modify(int x, int y) {
	    for (re int i = x; i <= N - 10; i += i & -i) mx[i] = Max(mx[i], y), mx2[i] = Min(mx2[i], y);
	} inline int query(int x) {
	    int res = -INF;
	    for (re int i = x; i; i -= i & -i) res = Max(res, mx[i]);
	    return res;
	} inline int query2(int x) {
	    int res = INF;
	    for (re int i = x; i; i -= i & -i) res = Min(res, mx2[i]);
	    return res;
	}
} Tr;

inline void merge(int l, int r) {
	if (l == r) return;
	int mid = l + r >> 1;
	merge(l, mid), merge(mid + 1, r);
	int i = l, j = mid + 1, k = l;
	while (i <= mid && j <= r) {
		if (a[i].x <= a[j].x) {
			if (a[i].id == 0) Tr.modify(a[i].y, a[i].v);
			b[k ++ ] = a[i ++ ];
		} else {
			if (a[j].id) {
				ans[a[j].id][0] = min(ans[a[j].id][0], (ll)a[j].v - Tr.query(a[j].y));
				ans[a[j].id][1] = max(ans[a[j].id][1], (ll)a[j].v - Tr.query2(a[j].y));
			}
			b[k ++ ] = a[j ++ ];
		}
	}
	while (i <= mid) {b[k ++ ] = a[i ++ ];}
	while (j <= r) {
		if (a[j].id) {
			ans[a[j].id][0] = min(ans[a[j].id][0], (ll)a[j].v - Tr.query(a[j].y));
			ans[a[j].id][1] = max(ans[a[j].id][1], (ll)a[j].v - Tr.query2(a[j].y));
		}
		b[k ++ ] = a[j ++ ];
	}
	for (i = l; i <= r; i ++ ) {
		Tr.clear(a[i].y);
		a[i] = b[i];
	}
}

inline void rotato() {
	for (register int i = 1; i <= tot; i ++ ) {
		int xx = a[i].x, yy = a[i].y;
		int xxx = a[i].xx, yyy = a[i].yy;
		a[i].x = yy, a[i].y = 200001 - xx;
		a[i].xx = yyy, a[i].yy = 1000000002 - xxx;
		a[i].v = a[i].xx + a[i].yy;
	}
}

int main() {
	for (re int i = 0; i < N; i ++ ) ans[i][0] = INF;
	Tr.clearr();
	n = read();
	tot = n;
	for (register int i = 1; i <= n; i ++ ) {
		a[i].x = read() + 1, a[i].y = read() + 1;
		a[i].t = 0;
		X.push_back(a[i].x);
		Y.push_back(a[i].y);
	}
	m = read();
	vector<pair<int, int> > Query;
	for (register int i = 1; i <= m; i ++ ) {
		int op = read();
		if (op == 0) {
			a[++ tot] = {read() + 1, read() + 1, i};
			X.push_back(a[tot].x);
			Y.push_back(a[tot].y);
		} else {
			a[++ tot] = {read() + 1, read() + 1, i, i};
			Query.push_back({i, op - 1});
			X.push_back(a[tot].x);
			Y.push_back(a[tot].y);
		}
	}
	sort(X.begin(), X.end());
	sort(Y.begin(), Y.end());
	int len1 = unique(X.begin(), X.end()) - X.begin();
	int len2 = unique(Y.begin(), Y.end()) - Y.begin();
	map<int, int> ma, ma2;
	for (re int i = 0; i < len1; i ++ ) ma[X[i]] = i + 1;
	for (re int i = 0; i < len2; i ++ ) ma2[Y[i]] = i + 1;
	for (re int i = 1; i <= tot; i ++ ) {
		a[i].v = a[i].x + a[i].y;
		a[i].xx = a[i].x, a[i].yy = a[i].y;
		a[i].x = ma[a[i].x];
		a[i].y = ma2[a[i].y];
	}
	for (register int i = 0; i < 4; i ++ ) {
		for (register int j = 1; j <= tot; j ++ ) c[j] = a[j];
		merge(1, tot);
		for (register int j = 1; j <= tot; j ++ ) a[j] = c[j];
		rotato();
	}
	for (register int i = 0; i < Query.size(); i ++ ) printf("%lld\n", ans[Query[i].first][Query[i].second]);
	return 0;
}
```
