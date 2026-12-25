啥叫分治标签题解没一个是分治啊？

啥叫写分治还要被卡常啊？

### 题意

给定一堆区间，这里对区间的定义是范围内所有整数。$q$ 次询问 $L,R$ 求是否能选择一些给定区间使他们的并集为 $[L,R]$。

### 思路

考虑分治。假设当前处理到区间 $[L,R]$，考虑一个跨过 $mid$ 的询问 $ql, qr$。

考虑怎么去填满这个区间。

第一步我们要求出分别从 $ql,qr$ 出发向 $mid$ 延伸，不超过 $mid$ 能到达的最远的位置，分别记为 $lt_{ql},rt_{qr}$。

第二步，选择一个左端点在 $[ql,lt_{ql}+1]$ 范围内的、右端点 $\ge mid$ 的、右端点最小的区间，看右端点有没有超过 $qr$；

选择一个右端点在 $[rt_{qr}-1,qr]$ 范围内的，左端点 $\le mid+1$ 的、左端点最大的区间，看左端点有没有超过 $ql$。

如果以上均成立那么这个询问就有解。

第一步，如何计算 $lt,rt$？以计算 $lt_i$ 为例，我们找到所有以 $i$ 为左端点的不跨过 $mid$ 的区间中，右端点的最大值记为 $r_p$。

假设我们 $lt_{i+1\sim mid}$ 都已经算完了，那我们只需要在 $[i,r_p+1]$ 中选择一个最大的 $lt$ 值即可，即 $lt_i=\max\limits_{i\le j\le r_p+1}lt_j$。这个可以线段树。求 $rt_i$ 同理。

第二步，依旧用线段树，把区间 $r$ 值挂到 $l$ 位置上，对于一个 $ql$ 我们找区间 $[ql, lt_{ql}+1]$ 范围的最小值，看这个最小值是否 $\le qr$。另一半同理。

这整个过程主要干的事情就是线段树单点修，区间 $\max / \min$。

我们来分析一下时间复杂度：对于一次 solve 线段树 $O(len \log len)$，共 $\log n$ 层，总共 $O(n\log^2n)$；对于区间和询问每个最多被找 $\log n$ 次，所以是 $O((n+m)\log n)$。总时间复杂度 $O(n\log^2n+(n+m)\log n)$。

虽然但是下次还是要好好学习高贵的单 log 做法，要是考场上被卡常就不会很好了。

### 代码

我是高贵的 1.5s 卡过选手！

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef int ll;
const ll inf = 0x3f3f3f3f;
ll n, m, q, ans[500002], lt[500002], rt[500002], tr[2000002];
struct node { ll l, r; };
struct qu { ll l, r, id; };
bool cmpl(node x, node y) {
	return x.l > y.l;
}
bool cmpr(node x, node y) {
	return x.r < y.r;
}
inline ll read() {
	ll res = 0;
	char c = getchar();
	while (! isdigit(c)) c = getchar();
	while (isdigit(c)) res = res * 10 + c - '0', c = getchar();
	return res;
}
void build(ll x, ll l, ll r, ll op) {
	if (l == r) return tr[x] = op * inf, void(0);
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1;
	build(ls, l, mid, op);
	build(rs,mid+1,r, op);
	tr[x] = op * inf;
}
inline void update(ll x, ll l, ll r, ll p, ll v, ll op) {
	ll mid;
	while (l < r) {
		if (op) tr[x] = min(tr[x], v);
		else tr[x] = max(tr[x], v);
		mid = l + r >> 1;
		if (mid >= p) r = mid, x = x << 1;
		else l = mid + 1, x = x << 1 | 1;
	}
	if (op) tr[x] = min(tr[x], v);
	else tr[x] = max(tr[x], v);
}
ll query(ll x, ll l, ll r, ll ansl, ll ansr, ll op) {
	if (ansl > ansr) return op * inf;
	if (ansl <= l && ansr >= r) return tr[x];
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1, res = op * inf;
	if (op) {
		if (mid >= ansl) res = min(res, query(ls, l, mid, ansl, ansr, op));
		if (mid <  ansr) res = min(res, query(rs,mid+1,r, ansl, ansr, op));
	}
	else {
		if (mid >= ansl) res = max(res, query(ls, l, mid, ansl, ansr, op));
		if (mid <  ansr) res = max(res, query(rs,mid+1,r, ansl, ansr, op));
	}
	return res;
}
void solve(ll l, ll r, vector<node> p, vector<qu> q) {
	if (! q.size() || ! p.size() || l > r) return ;
	if (l == r) {
		for (qu i : q) ans[i.id] = 1;
		return ;
	}
	ll mid = l + r >> 1;
	for (register ll i = l; i <= r; i ++ ) lt[i] = rt[i] = i;
	vector<node> p1, p2, p3;
	vector<qu> q1, q2, q3;
	for (node i : p) {
		if (i.r <= mid) p1.push_back(i);
		if ((i.r >= mid && i.l <= mid) || (i.l <= mid + 1 && i.r >= mid + 1)) p2.push_back(i);
		if (i.l >= mid + 1) p3.push_back(i);
	}
	for (qu i : q) {
		if (i.r <= mid) q1.push_back(i);
		else if (i.l <= mid) q2.push_back(i);
		else q3.push_back(i);
	}
	solve(l, mid, p1, q1);
	solve(mid+1,r,p3, q3);
	sort(p1.begin(), p1.end(), cmpl);
	sort(p3.begin(), p3.end(), cmpr);
	build(1, l, mid, 0);
	for (register ll i = mid, j = 0; i >= l; i -- ) {
		lt[i] = i - 1;
		while (j < p1.size() && p1[j].l == i) lt[i] = max(lt[i], p1[j].r), j ++;
		lt[i] = max(lt[i], query(1, l, mid, i + 1, min(mid, lt[i] + 1), 0));
		update(1, l, mid, i, lt[i], 0);
	}
	build(1,mid+1,r, 1);
	for (register ll i=mid+1, j = 0; i <= r; i ++ ) {
		rt[i] = i + 1;
		while (j < p3.size() && p3[j].r == i) rt[i] = min(rt[i], p3[j].l), j ++;
		rt[i] = min(rt[i], query(1,mid+1,r, max(mid+1, rt[i]-1), i - 1, 1));
		update(1,mid+1,r, i, rt[i], 1);
	}
	build(1, l, mid, 1);
	for (node i : p2) if (i.l <= mid) update(1, l, mid, i.l, i.r, 1);
	for (qu i : q2) ans[i.id] = query(1, l, mid, i.l, min(lt[i.l] + 1, mid), 1) <= i.r;
	build(1,mid+1,r, 0);
	for (node i : p2) if (i.r >  mid) update(1,mid+1,r, i.r, i.l, 0);
	for (qu i : q2) if (ans[i.id]) ans[i.id] &= query(1,mid+1,r, max(rt[i.r]-1, mid+1), i.r, 0) >= i.l;
}
vector<node> P;
vector<qu> Q;
int main() {
	n = read(), m = read(), q = read();
	while (m -- ) P.push_back({read(), read()});
	for (register ll i = 1; i <= q; i ++ ) Q.push_back({read(), read(), i});
	solve(1, n, P, Q);
	for (register ll i = 1; i <= q; i ++ ) puts(ans[i] ? "YES" : "NO");
}
```
