把机器人与原点之间的有向距离与时间的关系可以表示为一条直线。这样就可以把题目转换成李超线段树的模板了。这里需要离线一下，将折现拆分成很多线段，再进行插入。

因为 $t$ 范围很大，所以需要动态开点。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 6e5 + 7;
int cnt, n, m, pos[N];
LL a[N];
vector<int> opt[N];

struct query {
	int k, tp;
	LL x, t;
}q[N];
struct line {
	LL k = 0, b = 0;
	LL calc(LL x) {
		return abs(k * x + b);
	}
	LL calc1(LL x) {
		return k * x + b;
	}
};
line now[N];

line s[N << 2];
int ls[N << 2] = {0}, rs[N << 2] = {0}, tot = 1;
void upd(int rt, int l, int r, line u) {
	line &v = s[rt];
	int mid = l + r >> 1;
	if(u.calc(mid) > v.calc(mid)) swap(u, v);
	if(u.calc(l) > v.calc(l)) {
		if(!ls[rt]) ls[rt] = ++ tot;
		upd(ls[rt], l, mid, u);
	}
	if(u.calc(r) > v.calc(r)) {
		if(!rs[rt]) rs[rt] = ++ tot;
		upd(rs[rt], mid + 1, r, u);
	}
}
void update(int rt, int lq, int rq, int l, int r, line u) {
	if(lq <= l && rq >= r) {
		upd(rt, l, r, u);
		return ;
	}
	int mid = l + r >> 1;
	if(lq <= mid) {
		if(!ls[rt]) ls[rt] = ++ tot;
		update(ls[rt], lq, rq, l, mid, u);
	}
	if(rq > mid) {
		if(!rs[rt]) rs[rt] = ++ tot;
		update(rs[rt], lq, rq, mid + 1, r, u);
	}
}
LL query(int rt, int l, int r, int k) {
	if(!rt) return 0;
	LL ret = s[rt].calc(k);
	if(l == r) return ret;
	int mid = l + r >> 1;
	if(k <= mid) ret = max(ret, query(ls[rt], l, mid, k));
	else ret = max(ret, query(rs[rt], mid + 1, r, k));
	return ret;
}

int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i ++) cin >> a[i];
	for(int i = 1; i <= m; i ++) {
		string op;
		cin >> q[i].t >> op;
		if(op == "command") {
			q[i].tp = 0;
			cin >> q[i].k >> q[i].x;
			opt[q[i].k].push_back(q[i].t);
		} else q[i].tp = 1;
	}
	for(int i = 1; i <= n; i ++) {
		opt[i].push_back(1e9);
		update(1, 0, opt[i][0], 0, 1e9, {0, a[i]});
		now[i] = {0, a[i]};
	}
	for(int i = 1; i <= m; i ++) {
		if(q[i].tp) {
			LL ret = query(1, 0, 1e9, q[i].t);
			cout << ret << '\n';
		} else {
			pos[q[i].k] ++;
			int r = opt[q[i].k][pos[q[i].k]];
			line tmp;
			tmp.k = q[i].x, tmp.b = now[q[i].k].calc1(q[i].t) - q[i].x * q[i].t;
			now[q[i].k] = tmp;
			update(1, q[i].t, r, 0, 1e9, now[q[i].k]);
		}
	}
	return 0;
}
```
