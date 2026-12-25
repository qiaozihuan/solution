注意到，**长度不同**的连续段如果有交，那么其是一个连续段。

然后我们注意到这样可以证明直接从左往右找第一个包住指定区间的区间是对的。

所以我们直接模拟这个过程即可，连续段可以按照套路，因为这是一个排列，所以直接使用扫描线 + 单调栈维护 $\max_{[l, r]} - \min_{[l, r]} = r - l$ 的地方。

那怎么找到呢？注意到移项后 $(\max_{[l, r]} - \min_{[l, r]}) - (r - l) \geq 0$，那么你直接维护最小值，然后直接线段树上二分即可。

时间复杂度 $O(n \log n)$。


```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; i ++)
#define per(i, r, l) for (int i = r; i >= l; i --)
#define lc x << 1
#define rc x << 1 | 1

using namespace std;

typedef long long ll;
const int _ = 1e5 + 5;
int read() {
	int x = 0, f = 1;
	char ch = getchar();
	while (ch < '0' || ch > '9') {
		if (ch == '-') f = -1;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9') {
		x = x * 10 + ch - 48;
		ch = getchar();
	}
	return x * f;
}

int n, q;
int pL[_ << 2], pR[_ << 2];
int v[_ << 2], ad[_ << 2];

void apply (int x, int k) { v[x] += k, ad[x] += k; }
void pushdown (int x) {
	if (ad[x]) 
		apply(lc, ad[x]), apply(rc, ad[x]), ad[x] = 0;
}
void modify (int x, int l, int r, int ql, int qr, int k) {
	if (ql > qr) return ;
	if (ql <= l && r <= qr) return apply(x, k);
	int mid = (l + r) >> 1; pushdown(x);
	if (ql <= mid) modify(lc, l, mid, ql, qr, k);
	if (qr > mid) modify(rc, mid + 1, r, ql, qr, k);
	return v[x] = min(v[lc], v[rc]), void();
}

vector <int> node;
void query (int x, int l, int r, int ql, int qr) {
	if (ql > qr) return ;
	if (ql <= l && r <= qr)  return pL[x] = l, pR[x] = r, node.push_back(x), void();
	int mid = (l + r) >> 1; pushdown(x);
	if (qr > mid)
		query(rc, mid + 1, r, ql, qr);
	if (ql <= mid)
		query(lc, l, mid, ql, qr);
	return ;
}
int queryM (int x, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) return v[x];
	int mid = (l + r) >> 1, ret = 0x3f3f3f3f; pushdown(x);
	if (ql <= mid) ret = min(ret, queryM(lc, l, mid, ql, qr));
	if (qr > mid) ret = min(ret, queryM(rc, mid + 1, r, ql, qr));
	return ret;
}
int find (int x, int l, int r) {
	if (l == r) return l;
	int mid = (l + r) >> 1; pushdown(x);
	if (v[rc] > 0)
		return find(lc, l, mid);
	else 
		return find(rc, mid + 1, r); 
}
int qL (int l) {
	node.clear();
	query(1, 1, n, 1, l);
	for (int x : node) {
		// cout << x << " " << pL[x] << ' ' << pR[x] << endl;
		if (v[x] == 0) return find(x, pL[x], pR[x]);
	}
	return -1;
} 

int a[_], stk1[_], stk2[_], top1, top2;

struct reQuest {
	int l, id;
	bool operator < (const reQuest & x) const {
		return l < x.l;
	}
} ;

vector <reQuest> qv[_];
pair<int, int> ans[_];
priority_queue <reQuest> Q;

int main () {
	n = read();
	rep(i, 1, n) a[i] = read();
	q = read();
	rep(i, 1, q) {
		int l = read(), r = read();
		qv[r].push_back({l, i});
	}
	rep(i, 1, n) {
		modify(1, 1, n, i, i, i);
		modify(1, 1, n, 1, n, -1);


		while (top1 && a[stk1[top1]] > a[i])
			modify(1, 1, n, stk1[top1 - 1] + 1, stk1[top1], a[stk1[top1]]),
			top1 --;
		while (top2 && a[stk2[top2]] < a[i])
			modify(1, 1, n, stk2[top2 - 1] + 1, stk2[top2], -a[stk2[top2]]),
			top2 --;

		modify(1, 1, n, stk1[top1] + 1, i, -a[i]),
		modify(1, 1, n, stk2[top2] + 1, i, a[i]);
		stk1[++ top1] = i,
		stk2[++ top2] = i;

		for (auto x : qv[i]) Q.push(x);
		while (!Q.empty()) {
			auto [l, id] = Q.top();
			l = qL(l);
			if (l == -1) { break ; }
			ans[id] = {l, i}, Q.pop();
		} 
 	}
 	rep(i, 1, q) {
 		auto [l, r]  = ans[i];
 		printf("%d %d\n", l, r);
 	}
	return 0;
}
```
