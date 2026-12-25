[P11799 【MX-X9-T3】『GROI-R3』Powerless](https://www.luogu.com.cn/problem/P11799)

#### 题意：

给你一个长度为 $n$ 的整数序列 $a_1,\ldots, a_n$ 和一个整数 $m$，请你求出以下式子的值：

$$
\sum_{i=1}^n \sum_{j=1}^n \sum_{k=0}^m \min(a_i \oplus k, a_j \oplus k)
$$

由于答案可能很大，所以你仅需要输出答案对 $998244353$ 取模后的值。

对于 $100\%$ 的数据，保证 $1 \leq n \leq 2\times 10^5$，$0 \leq m \leq 10^9$，$0 \leq a_i \leq 10^9$。

#### Solution：

考虑 $a_i$ 在多少个 $j$ 下会变成最小值。

先假设枚举了 $k$。

假设 $a_i$ 和 $a_j$ 恰好前 $d$ 位相同，第 $d$ 位不同，则如果 $a_i$ 的第 $d$ 位和 $k$ 的第 $d$ 位相等则 $a_i$ 更小，否则是 $a_j$。

我们考虑统计有多少个不同的 $j$，设这个数量为 $W_i$，然后乘上 $a_i\oplus k$ 即可。

考虑先把所有数放到 Trie 上以便统计。在放入 $a_i$ 时，我们考虑到第 $d$ 层，若 $a_i\oplus k$ 的第 $d$ 位为 $v_d$，那么只有在 $c_d=0$ 时才会有另一个子树的贡献。于是在当前层的贡献就是：$2S_{i,d}\times (1-v_d)$。那么 $W_i$ 的关系式就是：

$$
W_i=C_i+\sum_d 2S_{i,d} \times (1-v_d)
$$

其中 $C_i$ 是和 $a_i$ 相同的数的个数（完全相同的情况），$S_{i,d}$ 是在第 $d$ 层的和 $a_i$ 不同位的子树大小。

那么总贡献就是：

$$
(a_i\oplus k)\times W_i = (\sum_p v_p2^p)\times(C_i+\sum_d 2S_{i,d} \times (1-v_d))
$$

考虑拆开：

$$
\sum_p(Base\times2^p)v_p + \sum_p\sum_d(2^{p+1}S_{i,d})v_pv_d
$$

设 $Base = C_i+\sum_d S_{i,d}$ 是常数。

然后考虑怎样考虑合法的 $k$ 的个数。由于把位都拆出来了，就对每一个位找有多少个 $k$ 满足，也就是需要：$v_p=1$ 即 $k_d=1-a_{i,d}$ 时有贡献，后面的同理。

设 $cnt_{p,c_p,q,c_q}$ 表示使得第 $p$ 位时 $c_p$，第 $q$ 位是 $c_q$ 的 $k$ 的个数。

那么就直接将 $v_p$ 和 $v_pv_d$ 换成合法的 $cnt$ 即可。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 2e5 + 10;
const ll mod = 998244353;
int n, m, a[N];
int cnt[30][2][30][2];
int dp[30][30][2][30][2];
int DP(int pos, int p, int c_p, int q, int c_q, bool lim) {
	if(pos < 0) return 1; 
	if(!lim && ~dp[pos][p][c_p][q][c_q]) return dp[pos][p][c_p][q][c_q];
	int g = 0;
	int up = lim ? (m >> pos & 1) : 1;
	for(int i = 0; i <= up; i++) {
		if(pos == p && i != c_p) continue;
		if(pos == q && i != c_q) continue;
		g += DP(pos - 1, p, c_p, q, c_q, lim && i == up);
	}
	if(!lim) dp[pos][p][c_p][q][c_q] = g;
	return g;
}
unordered_map<int, int> mp;
struct Trie {
	int ch[N * 30][2], sz[N * 30], tot;
	Trie() {memset(ch, 0, sizeof ch); memset(sz, 0, sizeof sz);}
	inline void insert(int x) {
		int u = 0;
		for(int i = 29; ~i; i--) {
			int c = x >> i & 1;
			if(!ch[u][c]) ch[u][c] = ++tot;
			u = ch[u][c]; sz[u]++;
		}
	}
	inline ll query(int x) {
		ll Base = mp[x], res = 0;
		int S[30] = {}, u = 0;
		for(int i = 29; ~i; i--) {
			int c = (x >> i & 1);
			if(ch[u][c ^ 1]) S[i] = sz[ch[u][c ^ 1]];
			Base = (Base + 2 * S[i]) % mod;
			u = ch[u][c];
		}
		for(int p = 0; p < 30; p++) {
			int c_p = (x >> p & 1 ^ 1);
			res = (res + Base * (1ll << p) % mod * cnt[p][c_p][p][c_p]) % mod;
			for(int d = 0; d < 30; d++) {
				int c_d = (x >> d & 1 ^ 1);
				res = (res - (1ll << p + 1) * S[d] % mod * cnt[p][c_p][d][c_d] % mod + mod) % mod;
			}
		}
		return res;
	}
}t;
int main() {
	memset(dp, -1, sizeof dp);
	scanf("%d%d", &n, &m);
	for(int i = 1; i <= n; i++) scanf("%d", &a[i]), mp[a[i]]++;
	for(int p = 0; p < 30; p++)
		for(int c_p = 0; c_p < 2; c_p++)
			for(int q = 0; q < 30; q++)
				for(int c_q = 0; c_q < 2; c_q++) 
					cnt[p][c_p][q][c_q] = DP(29, p, c_p, q, c_q, 1);
	for(int i = 1; i <= n; i++) t.insert(a[i]);
	ll ans = 0;
	for(int i = 1; i <= n; i++) ans = (ans + t.query(a[i])) % mod;
	printf("%lld\n", ans);
	return 0;
}
/*
Tag：数位 dp，拆式子，Trie
Time： 10.26
*/
```
