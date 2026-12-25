总之来点人话。

考虑区间 DP。先将 $(a_i,b_i)$ 关于 $a_i$ 排序，后面部分 $a_1< a_2< \cdots< a_n$。这个时候，发现选择了一个点 $k$，它会将 $[1,n]$ 的区间劈成两半，$[1,k-1],[k+1,n]$，首先 $k$ 一定能被选，然后考虑另外两个区间内的 $(a_i,b_i)$ 应当满足什么条件才能选择后能加入。

对于 $i\in[1,k-1]$，它应当满足 $a_i< a_k$，所以一定要有 $b_i < a_k$ 才行。在 $i\in[k+1,n]$ 的部分同理，只要 $_i > a_k$ 即可。

这个时候考虑一个区间 $[l,r]$ 表示在时间线中存在 $a_l,a_r$ 的情况下可以被选择的在 $(l,r)$ 内的点。那就是 $a_l < b_i < a_r$。

我们就得到区间 DP 的转移：

$$
f_{l,r} = \frac{\sum_{i=l+1}^{r-1}[a_l<b_i<a_r](f_{l,i}+f_{i,r}+1)}{\sum_{i=l+1}^{r-1}[a_l<b_i<a_r]}
$$

这是因为，不能被选择的点是无关点，只有 $b_i\in(a_l,a_r)$ 的点有用，而它们作为这个可选点集第一次出现的点的概率是 $\frac1{|S|}$。

然后就有了 $O(n^3)$ 的做法。

考虑优化，发现可以预先处理一些东西，考虑求出 $L_{l,r} = \sum_{i=l+1}^{r-1}[a_l<b_i<a_r]f_{l,i},\, R_{l,r} = \sum_{i=l+1}^{r-1}[a_l<b_i<a_r]f_{i,r}$。

我们发现 $L_{l,r}$ 求和式中固定了 $l$，我们边扫 $i$ 边求 $f_{l,i}$，发现可以直接得到 $L_l$ 的差分，容易求出，具体地，考虑第一个 $r$ 使得 $a_r > b_i$。

然后对于 $R_{l,r}$，固定了 $r$，那对于每个 $i$，求出第一个 $l$ 使得 $a_l<b_i$ 的位置，在那里直接加上贡献即可。

需要注意的是，假设上面加入贡献的位置是 $l_i,r_i$，需要满足 $l_i < i < r_i$。这个时候就做到了 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;

int fast_power(int a, int b) {
	int ans = 1;
	while(b) {
		if(b & 1) ans = ans * a % mod;
		a = a * a % mod; b >>= 1;
	}
	return ans;
}

void solve() {
	int n; cin >> n;
	vector<vector<int> > f(n + 2, vector<int>(n + 2));
	vector<int> S(n + 2), cnt(n + 2), a(n + 2);
	vector<pair<int, int> > p(n + 1);
	for(int i = 1; i <= n; i++) cin >> p[i].first >> p[i].second;
	sort(p.begin() + 1, p.end(), less<pair<int, int> >());
	for(int i = 1; i <= n; i++) a[i] = p[i].first; a[n + 1] = 1e9 + 1;
	vector<int> L(n + 1), R(n + 1);
	vector<vector<int> > st(n + 1);
	for(int i = 1; i <= n; i++)
		L[i] = min(i, (int)(lower_bound(a.begin(), a.end(), p[i].second) - a.begin())) - 1,
		R[i] = max(i + 1, (int)(upper_bound(a.begin(), a.end(), p[i].second) - a.begin())),
		st[L[i]].push_back(i);
	vector<int> inv(n + 1);
	for(int i = 1; i <= n; i++) inv[i] = fast_power(i, mod - 2);
	for(int l = n; l >= 0; l--) {
		for(auto x : st[l])
			for(int r = R[x]; r <= n + 1; r++)
				(S[r] += f[x][r]) %= mod, cnt[r]++;
		vector<int> d(n + 2);
		for(int r = l + 1; r <= n + 1; r++) {
			(d[r] += d[r - 1]) %= mod;
			if(cnt[r]) (f[l][r] += 1 + (d[r] + S[r]) * inv[cnt[r]] % mod) %= mod;
			if(r <= n && l <= L[r]) (d[R[r]] += f[l][r]) %= mod;
		}
	}
	cout << f[0][n + 1] << '\n';
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
