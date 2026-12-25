易得病毒只会在一段连续的时间段内存在。所以可以想办法求出这一段区间。

若当前有一个人是传染源 $[L_i, R_i]$，则要选择一个满足 $R_j > R_i$ 的区间来延长病毒存在的时间，但我们尽量使该区间与原感染区间的交集最大，使得对于更多的 $X$ 满足要求。形式化地说，要找到 $\min\limits_{R_j > R_i} R_i - \min \{L_j, L_i\}$ 和其对应的 $j$。所以我们把 $i$ 连向 $j$，边权为 $i$ 与 $j$ 的交集，即能完成传染的最大的 $X$。这样就连成了一个森林图。对于每一次询问给定的 $X$，从原区间倍增往祖先跳，看不经过边权小于 $X$ 的边最远能跳到哪里。求出病毒的存在区间为 $[L, R]$。

接下来考虑如何计算被感染的人的数量。明显，被感染的人与 $[L, R]$ 的交集要大于等于 $X$。但直接做会分很多种情况，代码实现难度高，要考虑更巧妙的计算方法。首先发现，若一个人 $i$ 满足 $R_i > R$，则这个人一定没有被感染，不然病毒存在的时间就会延长到 $R_i$ 或者更后面。对于区间正好在 $[L, R]$ 里面和区间的左端点伸出去的情况，可以巧妙地化成二位偏序的形式。

- $R \geq R_i \geq L + X$
- $R - L \geq X$

这就转化为二位偏序的问题。注意要特判 $R - L < X$ 的情况下答案为 $1$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 7;
int n, f[N][21], g[N][21], q, bl[N], ans[N];
map<int, int> mp, mp1;
pair<int, int> dot[N];
struct BIT {
	int c[N * 3] = {0};
	void add(int x, int k) {
		for(; x; x -= x & -x) c[x] += k;
	}
	int ask(int x) {
		int sum = 0;
		for(; x < N * 3; x += x & -x) sum += c[x];
		return sum;
	}
} tr;
struct query {
	int x, y, idx, val;
} qr[N << 1];
struct node {
	int idx, l, r;
} p[N];
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i ++) {
		cin >> p[i].l >> p[i].r, p[i].idx = i;
		dot[i] = {p[i].r, p[i].r - p[i].l};
		mp[p[i].r] = 1, mp1[p[i].r - p[i].l] = 1;
	}
	sort(p + 1, p + 1 + n, [](node pa, node pb) { return pa.r < pb.r; } );
	for(int i = 1; i <= n; i ++) bl[p[i].idx] = i;
	pair<int, int> now = {1e9, 0};
	for(int i = n; i;) {
		for(int j = i; j && p[i].r == p[j].r; j --) {
			if(now.second == 0) continue;
			int pos = now.second;
			f[p[j].idx][0] = pos;
			g[p[j].idx][0] = p[j].r - max(p[bl[pos]].l, p[j].l);
			for(int k = 1; k <= 20; k ++) {
				f[p[j].idx][k] = f[f[p[j].idx][k - 1]][k - 1];
				g[p[j].idx][k] = min(g[p[j].idx][k - 1], g[f[p[j].idx][k - 1]][k - 1]);
			}
		}
		int val = p[i].r;
		for(; i && p[i].r == val; i --) now = min(now, {p[i].l, p[i].idx});
	}
	cin >> q;
	int t = 0;
	for(int i = 1; i <= q; i ++) {
		int pos, x; cin >> pos >> x;
		int u = pos;
		for(int j = 20; ~j; j --) 
			if(g[u][j] >= x) u = f[u][j];
		int l = p[bl[pos]].l, r = p[bl[u]].r;
		if(r - l < x) { ans[i] ++; continue; }
		mp[x + l] = 1, mp1[x] = 1;
		t ++;
		qr[t].idx = i, qr[t].val = 1;
		qr[t].x = x + l, qr[t].y = x;
		t ++;
		mp[r + 1] = 1;
		qr[t].idx = i, qr[t].val = -1;
		qr[t].x = r + 1, qr[t].y = x;
	}
	int cnt = 0;
	for(auto &tmp : mp) tmp.second = ++ cnt;
	cnt = 0;
	for(auto &tmp : mp1) tmp.second = ++ cnt;
	for(int i = 1; i <= n; i ++) 
		dot[i].first = mp[dot[i].first], dot[i].second = mp1[dot[i].second];
	for(int i = 1; i <= t; i ++)
		qr[i].x = mp[qr[i].x], qr[i].y = mp1[qr[i].y];
	sort(dot + 1, dot + 1 + n);
	sort(qr + 1, qr + 1 + t, [](query q1, query q2) { return q1.x > q2.x; });
	int tt = n;
	for(int i = 1; i <= t; i ++) {
		while(tt && dot[tt].first >= qr[i].x) tr.add(dot[tt --].second, 1);
		ans[qr[i].idx] += tr.ask(qr[i].y) * qr[i].val;
	}
	for(int i = 1; i <= q; i ++) cout << ans[i] << '\n';
	return 0;
}
```
:::
