## Solution

中位数具有单调性，二分中位数，看看 $\ge x$ 的减去 $<x$ 的是不是 $>0$ 即可。

如何求这个？由于必须断开偶数条边，$f[u][0/1]$ 表示以 $u$ 为根的子树中，断开偶数 / 奇数条边的最大“$\ge x$ 的减去 $<x$ 的值”。

发现不好转移，于是 $f[u][0/1]$ 必须记录连着 $u$ 块的块的大小，我们用一个二元组记录。

$f[u][0/1]=\{(a_1,b_1),(a_2,b_2),(a_3,b_3),...,(a_n,b_n)\}$ 表示以 $u$ 为根的子树中，断开偶数 / 奇数条边的：“$\ge x$ 的**值的个数**减去 $<x$ 的**值的个数**的**最大值**”$=b$，挂在 $u$ 子树上的和是 $a$ 的所有合法二元组。

太多了，考虑剪枝：

1. 对于 $b$ 相同的，$a$ 保留最大值；
2. 由于 $b$ 向上合并只能使得 $a++$，因此 $a_{\max}-a>1$ 的 $a$ 全不要。

好了你做完了，卡个常就行。

::::success[代码]
```cpp
//喵喵喵：this is Accept but I'm lazy to KaChang
//BIG FAT FISH helped me KaChang
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,x,y) for(int i=x;i<=y;i++)
const int N = 3e5+5;
const int INF = 1e18;
int C, T;
int n;
int w[N];
int head[N], to[N << 1], nxt[N << 1], ecnt;
pair<int, int> dp[N][2][5];
int len[N][2];
pair<int, int> ndp[2][256];
int ccnt[2];
void f(int pu, int cnt, int x, int u) {
	int sz = 0;
	rep(satori, 0, 1) {
		int mx = -INF;
		rep(i, 1, cnt) {
			int s = ndp[pu][i].first, v = ndp[pu][i].second;
			if ((s >= x ? 1 : 0) == satori && v > mx) mx = v;
		}
		if (mx == -INF) continue;
		int bs0 = -INF, bs1 = -INF;
		rep(i, 1, cnt) {
			int s = ndp[pu][i].first, v = ndp[pu][i].second;
			if ((s >= x ? 1 : 0) != satori) continue;
			if (v == mx) {
				if (s > bs0) bs0 = s;
			} else if (v == mx - 1) {
				if (s > bs1) bs1 = s;
			}
		}
		if (bs0 != -INF) dp[u][pu][++sz] = {bs0, mx};
		if (bs1 != -INF) dp[u][pu][++sz] = {bs1, mx - 1};
	}
	len[u][pu] = sz;
}
void dfs(int u, int fa, int x) {
	len[u][0] = 1;
	dp[u][0][1] = {w[u], 0};
	len[u][1] = 0;
	for (int i = head[u]; i; i = nxt[i]) {
		int v = to[i];
		if (v == fa) continue;
		dfs(v, u, x);
		ccnt[0] = ccnt[1] = 0;
		rep(pu, 0, 1) {
			rep(a, 1, len[u][pu]) {
				int su = dp[u][pu][a].first, vu = dp[u][pu][a].second;
				rep(pv, 0, 1) {
					rep(b, 1, len[v][pv]) {
						int sv = dp[v][pv][b].first, vv = dp[v][pv][b].second;
						int np = pu ^ pv;
						ndp[np][++ccnt[np]] = {su + sv, vu + vv};
						int np2 = pu ^ pv ^ 1;
						int nw = (sv >= x ? 1 : -1);
						ndp[np2][++ccnt[np2]] = {su, vu + vv + nw};
					}
				}
			}
		}
		rep(pu, 0, 1) {
			if (ccnt[pu] == 0) len[u][pu] = 0;
			else f(pu, ccnt[pu], x, u);
		}
	}
}
bool checkbl(int x) {
	dfs(1, 0, x);
	rep(i, 1, len[1][0]) {
		int s = dp[1][0][i].first;
		int val = dp[1][0][i].second;
		if (val + (s >= x ? 1 : -1) > 0) return true;
	}
	return false;
}
void add(int u, int v) {
	to[++ecnt] = v;
	nxt[ecnt] = head[u];
	head[u] = ecnt;
}
void subBaoLi_turns_to_Zhengjie() {
	cin >> n;
	rep(i, 1, n) cin >> w[i];
	ecnt = 0;
	rep(i, 1, n) head[i] = 0;
	rep(i, 1, n - 1) {
		int u, v;
		cin >> u >> v;
		add(u, v), add(v, u);
	}
	int l = 0, r = 0, ans = 0;
	rep(i, 1, n) {
		if (w[i] < 0) l += w[i];
		else r += w[i];
	}
	while (l <= r) {
		int mid = (l + r) >> 1;
		if (checkbl(mid)) l = mid + 1, ans = mid;
		else r = mid - 1;
	}
	cout << ans << '\n';
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin >> C >> T;
	while (T--) subBaoLi_turns_to_Zhengjie();
	return 0;
}
```
::::
