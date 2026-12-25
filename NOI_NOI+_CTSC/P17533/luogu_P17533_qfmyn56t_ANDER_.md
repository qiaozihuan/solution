比较简洁的做法。

设 $Y_i = X_{i + 1} - X_i$，那区间 $[l,r]$ 对称当且仅当 $Y_l \sim Y_{r - 1}$ 回文。贡献是 $\sum Y$

直接在每对 $Y$ 中间插入 $0$，然后把 $[l,r]$ 修改，之后只需要考虑奇回文串。

用 Manacher 求出每个点的回文半径 $p_i$。然后你考虑这个回文中心 $k$ 和 $[l,r]$ 的关系：

- 若 $l \le k \le \frac{l + r}{2}$，会在左端点先被限制。
- 若 $\frac{l +r}{2} < k \le r$，会在右端点先被限制。

直接把区间拆掉。不妨先考虑左端点，枚举回文中心 $k$，对于每个限制区间包含 $k$ 的左端点 $L$：

- 若 $L \le k - p_k + 1$，贡献是整个回文区间的和。
- 若 $L > k - p_k + 1$，贡献是 $\sum_{i = L}^{2k - L}Y_i = \sum_{i = L}^{k - 1}Y_i + \sum_{i = L}^{k}Y_i - 2\sum_{i = 1}^{L - 1}Y_i$ 求出 $Y$ 的前缀和 $Z$ 后，贡献是 $Z_k + Z_{k - 1} - 2Z_{L - 1}$，那直接在线段树初始化时把 $-2Z_{l - 1}$ 加上去，转化成区间 $\max$。

当枚举的 $k$ 离开某个区间时，更新答案。

右端点类似，为了方便代码也写一下。

从右向左枚举回文中心 $k$，分讨：

- 若 $R \ge k + p_k - 1$，贡献是整个回文区间的和。
- 若 $R < k + p_k - 1$，贡献是 $\sum_{i = 2k - R}^{R}Y_i = \sum_{i = k + 1}^RY_i + \sum_{i=k}^{R}Y_i = 2Z_R - Z_{k} - Z_{k - 1}$，也是一样的。

两部分各开一棵线段树，拼起来取 $\max$ 就行了，时间复杂度线性对数。

``` cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;

const int N = 2e5 + 5;

int n, m, q;
int X[N], Y[N * 2], P[N * 2];
ll ans[N], Z[N * 2];
vector<pair<int, int>> VL[N * 2], VR[N * 2];

struct SGT {
	#define ls (p << 1)
	#define rs (p << 1 | 1)
	#define mid ((pl + pr) >> 1)
	struct info {
		ll mx, tg;
		info() {}
		info(ll mx, ll tg) : mx(mx), tg(tg) {}
		friend info operator + (info x, info y) {
			return info(max(x.mx, y.mx), -1e18);
		}
	} t[N << 3];
	void bld(int p, int pl, int pr) {
		t[p] = info(-1e18, -1e18);
		if(pl == pr) return;
		bld(ls, pl, mid), bld(rs, mid + 1, pr);
		return;
	}
	void down(int p) {
		if(t[p].tg != -1e18) {
			ll c = t[p].tg;
			t[p].tg = -1e18;
			t[ls].tg = max(t[ls].tg, c), t[rs].tg = max(t[rs].tg, c);
			t[ls].mx = max(t[ls].mx, c), t[rs].mx = max(t[rs].mx, c);
		}
		return;
	}
	void upd(int p, int pl, int pr, int l, int r, ll d) {
		if(l > r) return;
		if(l <= pl && pr <= r) return t[p].mx = max(t[p].mx, d), t[p].tg = max(t[p].tg, d), void();
		down(p);
		if(l <= mid) upd(ls, pl, mid, l, r, d);
		if(r > mid) upd(rs, mid + 1, pr, l, r, d);
		t[p] = t[ls] + t[rs];
		return;
	}
	ll qry(int p, int pl, int pr, int pos) {
		if(pl == pr) return t[p].mx;
		down(p);
		if(pos <= mid) return qry(ls, pl, mid, pos);
		else return qry(rs, mid + 1, pr, pos);
	}
	#undef ls
	#undef rs
	#undef mid
} T, T1;

void TEST() {
	cin>>n;
	for(int i = 1 ; i <= n ; i ++) cin>>X[i];
	for(int i = 1 ; i < n ; i ++) Y[++ m] = X[i + 1] - X[i], Y[++ m] = 0;
	for(int i = 1 ; i < m ; i ++) Z[i] = Z[i - 1] + Y[i];
	Y[0] = 2e9, Y[m --] = -2e9;
	for(int i = 1, r = 0, c = 0 ; i <= m ; i ++) {
		P[i] = (i <= r ? min(r - i + 1, P[2 * c - i]) : 1);
		while(Y[i - P[i]] == Y[i + P[i]]) P[i] ++;
		if(i + P[i] - 1 > r) r = i + P[i] - 1, c = i;
	}
	cin>>q;
	for(int i = 1, l, r ; i <= q ; i ++) {
		cin>>l>>r;
		r --;
		l = l * 2 - 1, r = r * 2 - 1;
		int mid = (l + r) >> 1;
		VR[mid].push_back({l, i}), VL[mid].push_back({r, i});
	}
	T.bld(1, 1, m), T1.bld(1, 1, m);
	for(int i = 1 ; i <= m ; i ++) {
		T.upd(1, 1, m, 1, i - P[i] + 1, Z[i] + Z[i - 1] - 2ll * Z[i - P[i]]);
		T1.upd(1, 1, m, i - P[i] + 2, i, Z[i] + Z[i - 1]);
		for(auto j : VR[i]) ans[j.se] = max({ans[j.se], T.qry(1, 1, m, j.fi), T1.qry(1, 1, m, j.fi) - 2ll * Z[j.fi - 1]});
	}
	T.bld(1, 1, m), T1.bld(1, 1, m);
	for(int i = m ; i ; i --) {
		T.upd(1, 1, m, i + P[i] - 1, m, Z[i] + Z[i - 1] - 2ll * Z[i - P[i]]);
		T1.upd(1, 1, m, i, i + P[i] - 2, -Z[i] - Z[i - 1]);
		for(auto j : VL[i]) ans[j.se] = max({ans[j.se], T.qry(1, 1, m, j.fi), T1.qry(1, 1, m, j.fi) + 2ll * Z[j.fi]});
	}
	for(int i = 1 ; i <= q ; i ++) cout<<ans[i]<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
