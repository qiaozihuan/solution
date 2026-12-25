### Solution

一种时空复杂度为 $O(n\log V)$ 的在线做法，其中 $V$ 表示 $l_i$ 与 $r_i$ 的值域。

显然由于时间不能倒流，所以对于每一个感染者，其只能向后传染。不难发现，最终存在传染者的时间必然是一段连续的区间，不妨设其为 $[L, R]$，对于一个人的就餐时间 $[l_i, r_i]$ 与传染性 $x$，其会被感染的充要条件是 $r_i - l_i \ge x$ 且 $r_i - L \ge x$。注意这里区间的长度与常规的理解不一致，在题面中写的也不是非常清楚。发现这个东西就是一个二维数点，其他题解大多离线然后二维数点，不过这里选择用可持久化线段树来在线维护。

接下来我们只用求出 $L$ 与 $R$ 的值即可。$L$ 显然是初始感染者 $p$ 的 $l_p$，因为时光显然不能倒流。对于 $R$ 的计算其实是本题一个重要的思维要点。考虑对于一个人 $i$，其时间区间为 $[l_i, r_i]$。我们钦定满足 $r_j > r_i$ 且 $l_j$ 最小的 $j$ 为 $i$ 的后继，容易发现若从 $i$ 可以向右拓展感染区间，则 $r_j$ 一定合法，这个东西可以按照 $r_i$ 排序完后单调队列维护。这样我们就可以倍增向右跳，从而求出最大的 $R$。接着按照前述方法在线回答询问即可。

本题 $[l_i, r_i]$ 值域很大，如果不想离线离散化的话，动态开点亦可。若 $n$ 与 $q$ 同阶，值域为 $V$，则时空复杂度均为 $O(n\log V)$，似乎比离线跑两次二维数点还快一些。

### Code


```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN = 100005;
int n, q, cnt = 0, tot = 0, b[MAXN], nxt[MAXN][20], w[MAXN][20], rt[MAXN], to[MAXN];
struct node {
	int l, r, id;
	inline bool operator < (const node &b) {
		if (r != b.r) return r < b.r;
		else return l < b.l;
	}
} a[MAXN];
struct Segment_Tree {
	int ls, rs, w;
} tr[MAXN * 32];
vector<int> pos[MAXN];
stack<int> sta;
inline void change(int &rt, int x, int l, int r, int way) {
	rt = ++cnt;
	tr[rt] = tr[x], tr[rt].w++;
	if (l == r) return;
	int mid = (l + r) >> 1;
	if (way <= mid) change(tr[rt].ls, tr[x].ls, l, mid, way);
	else change(tr[rt].rs, tr[x].rs, mid + 1, r, way);
}
inline int query(int rt, int l, int r, int qx, int qy) {
	if (qx <= l && r <= qy) return tr[rt].w;
	int mid = (l + r) >> 1, res = 0;
	if (qx <= mid) res = query(tr[rt].ls, l, mid, qx, qy);
	if (qy > mid) res += query(tr[rt].rs, mid + 1, r, qx, qy);
	return res;
}
inline int read() {
	int x = 0, f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') {
		if (ch == '-')
		   f = -1;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9') x = x * 10 + ch - '0', ch = getchar();
	return x * f;
}
int main() {
	n = read();
	int maxn = 0;
	for (int i = 1; i <= n; i++) a[i].l = read(), a[i].r = read(), a[i].id = i, maxn = max(maxn, a[i].r), b[++tot] = a[i].r;
	sort(a + 1, a + n + 1);
	a[0].l = maxn + 1, a[0].r = 0;
	sort(b + 1, b + tot + 1);
	tot = unique(b + 1, b + tot + 1) - b - 1;
	deque<int> Q;
	for (int i = n; i >= 1; i--) {
		int way = lower_bound(b + 1, b + tot + 1, a[i].r) - b;
		pos[way].push_back(i), to[a[i].id] = i;
		if (!Q.empty()) nxt[i][0] = Q.front();
	    while (!Q.empty() && a[Q.back()].l >= a[i].l) Q.pop_back();
	    Q.push_back(i);
		if (a[nxt[i][0]].l < a[i].r) w[i][0] = a[i].r - a[nxt[i][0]].l;
		else nxt[i][0] = 0;
		for (int j = 1; j <= 18; j++) nxt[i][j] = nxt[nxt[i][j - 1]][j - 1], w[i][j] = min(w[i][j - 1], w[nxt[i][j - 1]][j - 1]); 
	}
	for (int i = 1; i <= tot; i++) {
		rt[i] = rt[i - 1];
		for (auto id : pos[i]) change(rt[i], rt[i], 0, maxn, a[id].r - a[id].l);
	}
	q = read();
	while (q--) {
		int P = read(), x = read();
		P = to[P];
		if (a[P].r - a[P].l < x) {
			puts("1");
			continue;
		}
		int now = P;
		for (int j = 18; j >= 0; j--) {
			if (w[now][j] >= x) now = nxt[now][j];
		}
		int way1 = lower_bound(b + 1, b + tot + 1, a[now].r) - b, way2 = lower_bound(b + 1, b + tot + 1, a[P].l + x) - b - 1;
		int ans = query(rt[way1], 0, maxn, x, maxn) - query(rt[way2], 0, maxn, x, maxn);
		printf("%d\n", ans);
	}
	return 0;
}
```
