# Description
给定 $n$ 阶 **排列** $a_{1\sim n}$，$m$ 次查询 $(p_k,x_k,q_k,y_k)$，求对于所有 $i\equiv p_k\pmod {x_k},j\equiv q_k\pmod {y_k}$，满足 $a_i<a_j$ 的 $(i,j)$ 对数。

# Limitations
$1\le n\le 5\times 10^4$

$1\le m\le 10^5$

$1\le a_i,p_k,q_k\le n$

$0\le x_k<p_k,0\le y_k<q_k$

$3\text{s},400\text{MB}$

# Solution
看到取模直接考虑根号分治，设阈值为 $B$，$S_{p,x}$ 表示所有 $i\equiv x\pmod p$ 的 $a_i$ 集合。

若 $p>B,q>B$，则 $i,j$ 只有 $O(\frac{n}{B})$ 个，把两边拉出来分别排序，然后双指针扫一遍即可。**注意要用基排**，这部分总共 $O(\frac{nm}{B})$。

否则，我们预处理出 $\textit{pre}_{p,x,i}$ 表示 $S_{p,x}$ 中 $\le i$ 的元素个数，直接对每种 $S_{p,x}$ 用前缀和算即可，复杂度 $O(nB^2)$。

继续分讨，若 $p\le B,q>B$，则 $j$ 只有 $O(\frac{n}{B})$ 个，对每个 $j$ 查 $\textit{pre}_{p,x,a_j-1}$ 即可。$p>B,q\le B$ 的情况类似，这部分总共 $O(\frac{nm}{B})$。

现在只剩下 $p\le B,q\le B$ 的情况，此时我们直接预处理答案 $\textit{dp}_{p,x,q,y}$ 然后 $O(1)$ 查询。预处理时枚举所有 $p,x,q,y$ 和 $j\in S_{q,y}$，查 $\textit{pre}_{p,x,a_j-1}$ 即可，复杂度 $O(nB^3)$。

现在总复杂度 $O(nB^3+\frac{nm}{B})$，取 $B=m^{\frac{1}{4}}$ 即为 $O(nm^{3/4})$，空间复杂度 $O(n\sqrt m)$。实现时 $B$ 取 $30$ 左右最优。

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

constexpr int B = 32, K = 8;
void radix_sort(vector<int>& seq) {
	int n = (int)seq.size();
	vector<int> tmp(n);
	
	static int cnt[1 << K];
	memset(cnt, 0, sizeof cnt);
	for (int i = 0; i < n; i++) cnt[seq[i] & ((1 << K) - 1)]++;
	partial_sum(cnt, cnt + (1 << K), cnt);
	for (int i = n - 1; i >= 0; i--) tmp[--cnt[seq[i] & ((1 << K) - 1)]] = seq[i];
	
	memset(cnt, 0, sizeof cnt);
	for (int i = 0; i < n; i++) cnt[(tmp[i] >> K) & ((1 << K) - 1)]++;
	partial_sum(cnt, cnt + (1 << K), cnt);
	for (int i = n - 1; i >= 0; i--) seq[--cnt[(tmp[i] >> K) & ((1 << K) - 1)]] = tmp[i];
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	int n, m;
	cin >> n >> m;
	
	vector<int> a(n + 1);
	for (int i = 1; i <= n; i++) cin >> a[i];

	static vector<int> group[B + 1][B + 1];
	for (int p = 1; p <= B; p++)
		for (int i = 1; i <= n; i++) group[p][i % p].push_back(a[i]);
	
	// Compute pre
	static vector<int> pre[B + 1][B + 1];
	for (int p = 1; p <= B; p++)
		for (int x = 0; x < p; x++) {
			pre[p][x].resize(n + 1);
			for (auto i : group[p][x]) pre[p][x][i]++;
			for (int i = 1; i <= n; i++) pre[p][x][i] += pre[p][x][i - 1]; 
		}
	
	// Compute dp
	static int dp[B + 1][B + 1][B + 1][B + 1];
	memset(dp, 0, sizeof dp);
	
	for (int p = 1; p <= B; p++)
		for (int x = 0; x < p; x++) {
			for (int q = 1; q <= B; q++)
				for (int y = 0; y < q; y++)
					for (auto i : group[q][y]) dp[p][x][q][y] += pre[p][x][i - 1]; 
		}
	
	vector<int> ta, tb;
	auto query = [&](int p, int x, int q, int y) {
		if (p <= B && q <= B) return dp[p][x][q][y];
		else if (p <= B && q > B) {
			int ans = 0;
			for (int i = y; i <= n; i += q) {
				if (i) ans += pre[p][x][a[i] - 1];
			}
			return ans;
		}
		else if (p > B && q <= B) {
			int ans = 0;
			for (int i = x; i <= n; i += p) {
				if (i) ans += pre[q][y][n] - pre[q][y][a[i]];
			}
			return ans; 
		}
		else {
			ta.clear(), tb.clear();
			for (int i = x; i <= n; i += p) {
				if (i) ta.push_back(a[i]);
			}
			for (int i = y; i <= n; i += q) {
				if (i) tb.push_back(a[i]);
			}
			radix_sort(ta), radix_sort(tb);
			
			int ans = 0;
			for (int i = 0, j = 0; i < (int)tb.size(); i++) {
				while (j < (int)ta.size() && ta[j] < tb[i]) j++;
				ans += j;
			}
			return ans;
		}
	};
	
	for (int i = 0, p, x, q, y; i < m; i++) {
		cin >> p >> x >> q >> y;
		cout << query(p, x, q, y) << '\n';
	}
	
	return 0;
}
```
::::
