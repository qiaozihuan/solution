# Description
给定长为 $n$ 的字符串 $s$，$q$ 次查询 $(l,r,k)$，求在 $s[l,r]$ 中选若干段 **互不重叠** 的回文子串，要求每段的长度 $\ge k$，最多能选几段。

# Solution
$1\le n,q\le 2\times 10^5$

$1\le l\le r\le n,1\le k\le n$

$1.5\text{s},512\text{MB}$

# Solution
视 $n,q$ 同阶。考虑贪心，显然每次只会取长度 $k$ 或 $k+1$ 的子串。我们从 $l$ 出发，每次向右找第一个满足条件的子串，然后跳到它右边，跳出 $r+1$ 为止，则跳的次数就是答案。

若 $k$ 相同，我们跑一遍 manacher 求出每个 $i$ 的回文半径，然后预处理每个 $i$ 的后继，倍增跳可以做到 $O(n\log n)$。若 $k$ 不同，显然最多跳 $\frac{n}{k}$ 步，考虑根号分治。

若 $k>\sqrt n$，则只会跳 $O(\sqrt n)$ 步，可以暴力跳。我们把询问挂 $k$ 上扫描线，则需要支持 ban 掉 $i$ 和查询 $i$ 的后继，并查集维护即可，由于最多 ban $n$ 次，带来的势能只有 $O(n\alpha(n))$，复杂度为 $O(n\sqrt n)$。

若 $k\le \sqrt n$，沿用上面的倍增做法，对每种 $k$ 都做一遍，但是这样会带上 $\log$。考虑弹飞绵羊的分块做法，对每个 $k$，预处理每个 $i$ 跳出所在块外后的第一个位置和步数，则每次询问跳 $O(\sqrt n)$ 步，复杂度 $O(n\sqrt n)$。

然而对每个 $k$ 都存一个 DS 空间是根号的，由于已经离线，直接在扫描线时顺带做掉即可。

时间复杂度 $O(n\sqrt n)$，空间复杂度 $O(n)$。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using ui64 = unsigned long long;
using i128 = __int128;
using ui128 = unsigned __int128;
using f4 = float;
using f8 = double;
using f16 = long double;

template<class T>
bool chmax(T &a, const T &b){
	if(a < b){ a = b; return true; }
	return false;
}

template<class T>
bool chmin(T &a, const T &b){
	if(a > b){ a = b; return true; }
	return false;
}

struct dsu {
	vector<int> f;
	dsu() {}
	dsu(int n) : f(n) {
		for (int i = 0; i < n; i++) f[i] = i;
	}
	
	int find(int x) {
		while (x != f[x]) x = f[x] = f[f[x]];
		return x;
	}
	
	void unite(int x, int y) {
		x = find(x), y = find(y);
		if (x != y) f[x] = y;
	}
};

constexpr int B = 350;
struct Query {
	int l, r, id;
	Query() {}
	Query(int l, int r, int id) : l(l), r(r), id(id) {}
};

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, q; string S;
	cin >> n >> q >> S;
	
	vector<vector<Query>> qry(n + 1);
	for (int i = 0, l, r, k; i < q; i++) {
		cin >> l >> r >> k;
		l--, r--;
		qry[k].emplace_back(l, r, i);
	}
	
	vector<int> odd(n), even(n);
	auto manacher = [&]() {
		string T;
		for (int i = 0; i < n; i++) T += '.', T += S[i];
		T += '.';
		
		vector<int> dp(2 * n + 1);
		for (int i = 0, L = 0, R = -1; i < 2 * n + 1; i++) {
			if (L <= i && i <= R) dp[i] = min(R - i + 1, dp[L + R - i]);
			while (0 <= i - dp[i] && i + dp[i] < 2 * n + 1 
			       && T[i - dp[i]] == T[i + dp[i]]) ++dp[i];
			
			if (i + dp[i] - 1 > R) L = i - dp[i] + 1, R = i + dp[i] - 1;
		}
		
		for (int i = 0; i < 2 * n + 1; i++) dp[i] = dp[i] * 2 - 1;
		for (int i = 0; i < n; i++) odd[i] = dp[i * 2 + 1] / 2;
		for (int i = 0; i < n - 1; i++) even[i] = dp[i * 2 + 2] / 2;
	};
	manacher();
	
	// Small
	vector<int> nxt(n + 1, -1), bnxt(n + 1, -1), step(n + 1);
	int l_odd, l_even;
	auto init = [&](int d) {
		l_odd = d, l_even = d;
		if (d % 2 == 1) l_even++; else l_odd++;
		if (d == 0 || d > B) return;
		
		for (int i = n - 1, nx = n + 1; i >= 0; i--) {
			if (i + l_even / 2 - 1 < n && even[i + l_even / 2 - 1] >= l_even)
				chmin(nx, i + l_even);
			if (i + l_odd / 2 < n && odd[i + l_odd / 2] >= l_odd)
				chmin(nx, i + l_odd);
			
			nxt[i] = nx;
			if (nx < n && nx / B == i / B) {
				bnxt[i] = bnxt[nx];
				step[i] = step[nx] + 1;
			}
			else {
				bnxt[i] = nx;
				step[i] = 1;
			}
		}
	};
	
	auto jump_small = [&](int l, int r) {
		int p = l, cur = 0;
		while (p < n) {
			if (~bnxt[p] && bnxt[p] <= r + 1) cur += step[p], p = bnxt[p];
			else if (~nxt[p] && nxt[p] <= r + 1) cur++, p = nxt[p];
			else break;
		}
		return cur;
	};
	
	// Large
	vector<vector<int>> rec_odd(n + 1), rec_even(n + 1);
	for (int i = 0; i < n; i++) {
		rec_odd[odd[i]].push_back(i);
		rec_even[even[i]].push_back(i);
	}
	
	dsu uf_odd(n + 1), uf_even(n + 1);
	auto jump_large = [&](int l, int r) {
		int p = l, cur = 0;
		while (p < n) {
			int nxt = n + 1;
			if (p + l_odd / 2 < n) chmin(nxt, uf_odd.find(p + l_odd / 2) + l_odd / 2 + 1);
			if (p + l_even / 2 - 1 < n) chmin(nxt, uf_even.find(p + l_even / 2 - 1) + l_even / 2 + 1);
			if (nxt <= r + 1) p = nxt, cur++;
			else break;
		}
		return cur;
	};
	
	vector<int> ans(q);
	for (int k = 0; k <= n; k++) {
		init(k);
		for (auto [l, r, id] : qry[k])
			ans[id] = k <= B ? jump_small(l, r) : jump_large(l, r);
		
		for (auto x : rec_odd[k]) uf_odd.unite(x, x + 1);
		for (auto x : rec_even[k]) uf_even.unite(x, x + 1);
	}
	
	for (int i = 0; i < q; i++) cout << ans[i] << '\n';
	
	return 0;
}
```
::::
