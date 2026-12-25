似乎没有点边容斥做法？

对值建树，对于所有满足 $|u-v|=1$ 的 $(u,v)$ 连边，会连成一条链，题意等价于这个排列有多少区间满足在这条链上是一个连通块。

点边容斥一下，这等价于 $V-E=1$，于是我们从左往右扫，用线段树维护前面所有点到当前位置对应区间的 $V-E$ 的值，加入一个点即为全局 $+1$，然后设当前位置的值为 $i$，我们分别看一下 $i-1,i+1$ 是不是已经加入，如果是的话就把这条边覆盖到的区间 $-1$。

发现 $1$ 是 $V-E$ 可能的最小值，所以线段树维护区间最小值及其个数即可统计答案，时间复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define N 50010
#define int long long
using namespace std;
int n, p[N], ip[N];
struct Node {int mn, ct;} tr[N << 2];
Node operator +(const Node &x, const Node &y) {
	if(x.mn < y.mn) return x;
	else if(x.mn > y.mn) return y;
	else return {x.mn, x.ct + y.ct};
}
int lzy[N << 2];
void pushup(int u) {tr[u] = tr[u << 1] + tr[u << 1 | 1];}
void maketag(int u, int x) {lzy[u] += x; tr[u].mn += x;}
void pushdown(int u) {
	maketag(u << 1, lzy[u]); maketag(u << 1 | 1, lzy[u]);
	lzy[u] = 0;
}
bool in(int L, int R, int l, int r) {return L >= l && R <= r;}
bool out(int L, int R, int l, int r) {return L > r || R < l;}
void build(int u, int L, int R) {
	if(L == R) {tr[u] = {0, 1}; return;}
	int mid = L + R >> 1;
	build(u << 1, L, mid); build(u << 1 | 1, mid + 1, R);
	pushup(u);
}
void upd(int u, int L, int R, int l, int r, int x) {
	if(in(L, R, l, r)) {
		maketag(u, x);
	} else if(out(L, R, l, r)) {
		return;
	} else {
		int mid = L + R >> 1;
		pushdown(u);
		upd(u << 1, L, mid, l, r, x);
		upd(u << 1 | 1, mid + 1, R, l, r, x);
		pushup(u);
	}
}
Node qry(int u, int L, int R, int l, int r) {
	if(in(L, R, l, r)) {
		return tr[u];
	} else if(out(L, R, l, r)) {
		return {n + 1, 0};
	}
	int mid = L + R >> 1;
	pushdown(u);
	return qry(u << 1, L, mid, l, r) + qry(u << 1 | 1, mid + 1, R, l, r);
}
signed main() {
	cin.tie(0) -> sync_with_stdio(0);
	cin >> n;
	for(int i = 1; i <= n; i++) {
		cin >> p[i];
		ip[p[i]] = i;
	}
	build(1, 1, n);
	int ans = 0;
	ip[0] = ip[n + 1] = n + 1;
	for(int i = 1; i <= n; i++) {
		upd(1, 1, n, 1, i, 1);
		if(ip[p[i] - 1] < i) upd(1, 1, n, 1, ip[p[i] - 1], -1);
		if(ip[p[i] + 1] < i) upd(1, 1, n, 1, ip[p[i] + 1], -1);
		Node ret = qry(1, 1, n, 1, i);
		if(ret.mn == 1) ans += ret.ct;
	}
	cout << ans;
	return 0;
}
```
