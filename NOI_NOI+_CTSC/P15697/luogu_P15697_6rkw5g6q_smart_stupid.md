前置知识：斜率优化 DP，线段树，李超线段树。

----

先考虑暴力：让 $f_i$ 代表在第 $i$ 天去市场买菜，然后做饭，再买菜……一直到第 $N$ 天可以获得的风味值最大值。很明显有一个转移式：$f_i = \max\limits_{j = i}^n f_{j + 1} + C_j(F_i - (j - i))[F_i - (j - i) \ge L_j]$。如果忽略转移的条件，就可以将转移式分离，用斜率优化 DP 求解。

我们把转移式及条件写的好看一点：

$f_i = \max\limits_{j = i}^n (f_{j + 1} -jC_j) +  C_j(F_i + i)[F_i + i \ge L_j + j]$

发现，转移的条件是一个前缀 $\max$ 的形式，可以使用线段树求解。而前面的转移可以使用李超线段树处理。我们把它们两个拼一起，就是在线段树的每一个树节点都存一棵动态开点李超树，每一次在线段树的 $L_j + j$ 处插入线段，然后在线段树的 $[1, F_i + i]$ 中查询点 $F_i + i$ 的最大值。

然后写写写，就能过了。

时间复杂度：$O(N \log^2N)$，每一次线段树查询，要访问 $O(\log N)$ 个点，每一个点要 $O(\log N)$ 的时间查询或修改李超树。空间复杂度 $O(N\log N)$，为每一条线段插入 $O(\log N)$ 棵李超树中的代价。

```
#include <bits/stdc++.h>
typedef long long ll;
typedef double lf;
typedef long double ld;
using namespace std;
const int N = 300100;

int n;
ll f[N], c[N], l[N];
ll dp[N];
struct seg{
	ll k, b; // kx + b
	seg(ll _k = 0, ll _b = 0) {
		k = _k, b = _b;
	}
};
ll F(seg a, ll x) {
	if (a.k <= -1e6 && a.b <= -1e6) return -1e18;
	return a.k * x + a.b;
}
struct lcnode{
	int l, r, ls, rs;
	seg val;
} lct[N * 25];
int cntlc;
ll lcgetmax(ll i, int p) {
	ll res = F(lct[p].val, i);
	if (lct[p].ls && lct[lct[p].ls].r >= i)
		res = max(res, lcgetmax(i, lct[p].ls));
	if (lct[p].rs && lct[lct[p].rs].l <= i)
		res = max(res, lcgetmax(i, lct[p].rs));
	return res;
}
void lcins(seg s, int p) {
	int mid = (lct[p].l + lct[p].r) / 2;
	if (F(s, mid) > F(lct[p].val, mid)) swap(s, lct[p].val);
	if (F(s, lct[p].l) > F(lct[p].val, lct[p].l)) {
		if (!lct[p].ls) lct[p].ls = ++cntlc, lct[cntlc].l = lct[p].l, lct[cntlc].r = mid, lct[cntlc].val = seg(-1e6, -1e6);
		lcins(s, lct[p].ls);
	}
	if (F(s, lct[p].r) > F(lct[p].val, lct[p].r)) {
		if (!lct[p].rs) lct[p].rs = ++cntlc, lct[cntlc].l = mid + 1, lct[cntlc].r = lct[p].r, lct[cntlc].val = seg(-1e6, -1e6);
		lcins(s, lct[p].rs);
	}
}
struct segnode{
	int l, r, rt;
} segt[N * 4];
void maketree(int l, int r, int p) {
	segt[p].l = l, segt[p].r = r, segt[p].rt = ++cntlc;
	lct[cntlc].l = 0, lct[cntlc].r = 1e6;
	lct[cntlc].val.b = lct[cntlc].val.k = -1e9;
	if (l < r) {
		int mid = (l + r) / 2;
		maketree(l, mid, p * 2);
		maketree(mid + 1, r, p * 2 + 1);
	}
}
ll segmaxx(int l, int r, ll x, int p) {
	if (l <= segt[p].l && segt[p].r <= r) return lcgetmax(x, segt[p].rt);
	if (l > segt[p].r || r < segt[p].l) return -1e18;
	return max(segmaxx(l, r, x, p * 2), segmaxx(l, r, x, p * 2 + 1));
}
void segins(int i, seg s, int p) {
	if (segt[p].l <= i && i <= segt[p].r) {
		lcins(s, segt[p].rt);
	}
	else return;
	if (segt[p].l == segt[p].r) return;
	segins(i, s, p * 2); segins(i, s, p * 2 + 1);
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n;
	ll maxx = 0;
	for (int i = 1; i <= n; i++) {
		cin >> f[i];
		maxx = max(maxx, f[i]);
	}
	for (int i = 1; i <= n; i++) cin >> c[i];
	for (int i = 1; i <= n; i++) {
		cin >> l[i];
		maxx = max(maxx, l[i]);
	}
	maketree(1, n + maxx + 2, 1);
	for (int i = n; i >= 1; i--) {
		segins(i + l[i], seg(c[i], dp[i + 1] - c[i] * i), 1);
		dp[i] = segmaxx(1, i + f[i], f[i] + i, 1);
	}
	if (dp[1] < 0) {
		cout << "Impossible\n";
		return 0;
	}
	cout << dp[1] << '\n';
	return 0;
}

/*
dp[i] = dp[j + 1] + c[j] * (f[i] - (j - i))
      = dp[j + 1] - c[j] * j + c[j] * (f[i] + i)
i + f[i] >= j + l[j]
*/
```
