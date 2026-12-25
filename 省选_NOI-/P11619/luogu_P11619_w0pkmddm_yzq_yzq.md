题意很简单，每次加入线段或者删除一条已有线段。

假如只有加入是好做的，我们每次加入 $[l,r]$ ，要判断是否有 $[L,R]$ 满足 $L < l \leq R < r$ 或者 $l < L \leq r < R$ ，对 $R$ 为下标维护区间 $L$ 的最小值，对 $L$ 为下标维护区间 $R$ 最大值，两颗线段树即可。

有删除加上线段树分治即可，复杂度是 $q\log q\log n$ 的。

至于回撤操作，用栈序撤销的线段树即可，写 zkw 的话常数极小，不怕被卡常。代码也很简单。

代码：

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; ++i)
#define drep(i, x, y) for (int i = x; i >= y; --i)
#define ll long long
#define pb push_back
#define IOS ios::sync_with_stdio(false), cin.tie(0), cout.tie(0)
using namespace std;
const int N = 200020;
int n, q, lst[N], l[N], r[N], op[N], stk[N], tp; vector<int> T[N << 2];
struct zkw {
	int t[N << 2], m, tp; pair<int, int> stk[N << 3]; // Min SegTree
	inline void build() { m = 1, memset(t, 0x3f, sizeof t); while(m <= n) m <<= 1; }
	inline void pushup(int p) { t[p] = min(t[p << 1], t[p << 1 | 1]); }
	inline void up(int p) { while(p >>= 1) pushup(p); }
	inline void upd(int x, int y) { x += m, stk[++tp] = {x, t[x]}, t[x] = min(t[x], y), up(x); }
	inline void undo(int lst) { while(tp > lst) t[stk[tp].first] = stk[tp].second, up(stk[tp].first), --tp; }
	inline int qry(int l, int r) { int res = 1e9; if(l > r) return res;
		for(l += m - 1, r += m + 1; l ^ r ^ 1; l >>= 1, r >>= 1) {
			if(~l & 1) res = min(res, t[l ^ 1]); if(r & 1) res = min(res, t[r ^ 1]);
		} return res;
	}
} t1, t2;
inline void insert(int ql, int qr, int x, int p = 1, int l = 1, int r = q) {
	if(qr < l || r < ql) return; if(ql <= l && r <= qr) return void(T[p].pb(x));
	int mid = (l + r) >> 1; insert(ql, qr, x, p << 1, l, mid);
	insert(ql, qr, x, p << 1 | 1, mid + 1, r); }
inline void Ins(int l, int r) {
	++tp, stk[tp] = stk[tp - 1];
	if(t1.qry(l, r - 1) < l) stk[tp] = 1;
	if(-t2.qry(l + 1, r) > r) stk[tp] = 1;
	t1.upd(r, l), t2.upd(l, -r);
}
inline void solve(int p = 1, int l = 1, int r = q) {
	int lst = tp; for(int x : T[p]) Ins(::l[x], ::r[x]);
	if(l == r) cout << (stk[tp] ? "No\n" : "Yes\n");
	else { int mid = (l + r) >> 1;
		solve(p << 1, l, mid), solve(p << 1 | 1, mid + 1, r);
	} t1.undo(lst), t2.undo(lst), tp = lst;
}
int main() {
	IOS; cin >> n >> q, t1.build(), t2.build();
	rep(i, 1, q) {
		cin >> op[i];
		if(op[i] == 1) cin >> l[i] >> r[i];
		else cin >> l[i], lst[l[i]] = i; 
	}
	rep(i, 1, q) if(op[i] == 1) insert(i, (!lst[i] ? q : lst[i] - 1), i);
	solve(); return 0;
}
```
