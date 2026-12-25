场上剩 1h 的时候才看的题，写了结果写丑了被卡常了。

记值域 $V=32$。

（update on 2026.9.2 重构了代码，实现改为了 $O(nV^2)$）

$n^2V$ 的做法是简单的，我们区间 dp 维护 sg 函数，然后每次枚举先手所选的值为 $x$，这是个公平博弈，转移就是 $dp_{l,r}$ 等于扣去每个 $x$ 后形成的小区间 $dp_{l'_i,r'_i}$ 的异或值的 $\text{mex}$。

注意到我们对于每次查询的时候，枚举先手第一次选的数 $x$ 的值，我们记区间中 $x$ 首次出现的位置和最后一次出现的位置为 $p_1,p_2$，不难发现扣去 $x$ 过后，对于区间 $[p_1,p_2]$ 间的新区间 $[l'_i,r'_i]$ 都满足 $a_{l'_i-1} = a_{r'_i+1}$，且区间中不存在 $a_{l'_i-1}$，然而这样的区间是只有 $O(n)$ 个的，对于 $[l,p_1-1]$，满足了 $a_{p_1}$ 不在区间中出现，这样的区间也是只有 $O(nV)$ 个的，$[p_2+1,r]$ 也是同理。

于是我们考虑只求出这些区间的 $dp$ 值，然后查询时 $O(V)$ 求出答案。

一个暴力点的做法是考虑把所有区间按长度排序，转移的时候对于每种颜色 $a_{l-1}=a_{r+1}$ 的区间我们需要求它们一段区间内的异或和，用树状数组维护，复杂度 $O(nV^2\log n)$，疯狂卡常是可过的。

但实际上树状数组是不必要的，我们只需要对这 $O(n)$ 个区间按它们的右端点从小到大去转移，转移的时候被包含的区间一定已经求出了 dp 值，维护个前缀异或和即可，复杂度 $O(nV^2)$。

给一个还算简洁的实现。

```cpp
#include<bits/stdc++.h>
#define rep(i, x, y) for(int i = (x); i <= (y); ++i)
#define drep(i, x, y) for(int i = (x); i >= (y); --i)
#define pb push_back
#define pii pair<int, int>
#define fi first
#define se second
#define ALL(X) (X).begin(), (X).end()
#define fastio ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
using namespace std;
using i64 = long long; using u64 = unsigned long long;
template<typename T> inline void cmax(T &x, const T &y) { x = (x < y ? y : x); }
const int N = 1e5 + 5, M = 33;
int tsk_id, n, q, a[N], s[M][N], p[M][N], tot[M];
char v[M][N], f[M][N], g[M][N];
#define ck(l, r, x) (s[x][r] != s[x][l - 1])
inline char ask(int l, int r) {
	if(l > r) return 0;
	int t = 0;
	if(l > 1 && !ck(l, r, a[l - 1])) {
		if(~f[a[l - 1]][r]) return f[a[l - 1]][r];
		t = 1;
	} else {
		if(r < n && !ck(l, r, a[r + 1])) {
			if(~g[a[r + 1]][l]) return g[a[r + 1]][l];
			t = 2;
		}
	}
	u64 S = 0;
	rep(c, 1, 32) {
		if(!ck(l, r, c)) continue;
		int p1 = p[c][s[c][l - 1] + 1], p2 = p[c][s[c][r]];
		S |= 1ull << (ask(l, p1 - 1) ^ ask(p2 + 1, r) ^ v[c][p2] ^ v[c][p1]);
	}
	int res = __builtin_ctzll(~S);
	if(t == 1) f[a[l - 1]][r] = res;
	if(t == 2) g[a[r + 1]][l] = res;
	return res;
}
int main() {
	fastio;
	cin >> n >> q;
	rep(i, 1, n) cin >> a[i], p[a[i]][++tot[a[i]]] = i;
	rep(i, 1, 32) rep(j, 1, n) s[i][j] = s[i][j - 1] + (a[j] == i);
	rep(i, 1, 32) if(tot[i]) v[i][p[i][1]] = 0;
	memset(f, -1, sizeof f), memset(g, -1, sizeof g);
	rep(r, 1, n - 1) {
		int c = a[r + 1];
		if(s[c][r]) {
			int x = p[c][s[c][r]];
			v[c][r + 1] = v[c][x] ^ ask(x + 1, r);
		}
	}
	while(q--) {
		int l, r;
		cin >> l >> r;
		cout << (ask(l, r) ? "Toni\n" : "Jakov\n");
	}
	return 0;
}
```
