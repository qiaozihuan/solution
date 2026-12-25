@[Po7ed](https://www.luogu.com.cn/user/745171) 好闪，拜谢 @[Po7ed](https://www.luogu.com.cn/user/745171)！

一个经典结论是前后缀的 $\gcd$ 种类都只有 $\log V$ 种，因为减小一次至少减少一半，于是可以把变化的地方保留下来，设其为 $b$，枚举 $x,y$ 考虑 $i\in[b_x,b_{x+1})$ 和 $j\in (b_{y-1},b_y]$，先考虑 $a$ 部分的贡献 $s$：

- $x\le y-2$：两区间不交，为 $(b_y-b_{y-1})\times \sum_{i=b_x}^{b_{x+1}-1}a_i+(b_{x+1}-b_x)\times \sum_{i=b_{y-1}+1}^{b_y} a_i$。
  
- $x=y-1$：为避免重复只计算 $j=b_y$ 的情况，就是 $\sum_{i=b_x}^{b_{x+1}-1}a_i+(b_{x+1}-b_x)a_{b_y}$。
  
- $x=y$：此时会复杂一点，但可以直接枚举 $i$，贡献就为 $(b_{x+1}-i-1)a_i+\sum_{j=i+1}^{b_{x+1}-1} a_j$。

三者都容易用前缀和 $O(1)$ 计算。

接下来考虑前面 $\gcd$ 和异或的部分。此时 $\gcd^k$ 已经固定，设其为 $g$。$g\ge 2^{30}$ 的部分不受 $x$ 影响可以直接加进去，$<2^{30}$ 的部分可以通过数位 dp $O(\log V)$ 解决。分离出 $g$ 的两部分可以用 $g^k\bmod 998244353$ 减去 $g^k\bmod 2^{30}$ 算出来。

于是总时间复杂度为 $O(n\log V+\log^3V)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair <int, int>
#define fi first
#define se second
using namespace std;
const int N = 5e5 + 5, M = 31;
const int P = 998244353;
inline int mod(int x) { return x >= P ? x - P : x; }
inline void add(int &x, int y) { x = mod(x + y); }
int a[N], pos[N], gl[N], gr[N], s[N]; 
inline int qpow(int a, int b) {
	int res = 1, bit = (1 << 30) - 1;
	while (b) {
		if (b & 1) res = res * a & bit;
		a = a * a & bit; b >>= 1;
	} return res; 
}
inline int qpow1(int a, int b) {
	int res = 1;
	while (b) {
		if (b & 1) res = res * a % P;
		a = a * a % P, b >>= 1; 
	} return res; 
}
int w[2][M], f[M][2];
bool vis[M][2]; 
inline int dfs(int k, bool fl, int x, int y) {
	if (k == -1) return 0; 
	if (vis[k][fl]) return f[k][fl]; 
	int up = fl ? (x >> k & 1) : 1, res = 0; 
	for (int i = 0; i <= up; i++) {
		bool t = fl && i == up; add(res, dfs(k - 1, t, x, y));
		if (i ^ (y >> k & 1)) 
			add(res, (1ll << k) * (!t ? (1ll << k)  : (x & ((1 << k) - 1)) + 1) % P);  
	} 
	return vis[k][fl] = true, f[k][fl] = res; 
}
int32_t calculate_sum(int32_t n, int32_t k, int32_t m, vector <int32_t> tmp) {
    int ts = 0;
    for (int i = 1; i <= n; i++) 
		a[i] = tmp[i - 1], s[i] = s[i - 1] + a[i]; 
	gl[1] = a[1], gr[n] = a[n], pos[++ts] = 1, pos[++ts] = n; 
	for (int i = 2; i <= n; i++) {
		gl[i] = __gcd(gl[i - 1], 1ll * a[i]);
		if (gl[i] ^ gl[i - 1]) pos[++ts] = i; 
	}
	for (int i = n - 1; i; i--) {
		gr[i] = __gcd(gr[i + 1], 1ll * a[i]);
		if (gr[i] ^ gr[i + 1]) pos[++ts] = i; 
	} 
	sort(pos + 1, pos + 1 + ts);
	ts = unique(pos + 1, pos + 1 + ts) - pos - 1;  
	pos[ts + 1] = n + 1; int ans = 0; 
	for (int i = 1; i <= ts; i++)
		for (int j = i + 1; j <= ts; j++) {
			memset(vis, 0, sizeof(vis)); 
			int g = __gcd(gl[pos[i]], gr[pos[j]]);
			int w = ((qpow1(g, k) - qpow(g, k) % P + P) * (m + 1) % P + dfs(M - 1, 1, m, qpow(g, k))) % P;
			int lr = pos[i + 1] - 1, ll = pos[i], lenl = lr - ll + 1;
			int rr = pos[j], rl = pos[j - 1] + 1, lenr = rr - rl + 1; 
			if (j == i + 1) rr = rl = pos[j], lenr = 1; 
			add(ans, ((s[lr] - s[ll - 1]) % P * lenr + (s[rr] - s[rl - 1]) % P * lenl) % P * w % P);
		}
	for (int i = 1; i <= ts; i++) 
		for (int j = pos[i]; j < pos[i + 1] - 1; j++) {
			int g = __gcd(gl[pos[i]], gr[pos[i + 1]]); memset(vis, 0, sizeof(vis)); 
			int w = ((qpow1(g, k) - qpow(g, k) % P + P) * (m + 1) % P + dfs(M - 1, 1, m, qpow(g, k))) % P;
			add(ans, ((pos[i + 1] - j - 1) * a[j] + s[pos[i + 1] - 1] - s[j]) % P * w % P); 
		}
    return (int32_t)ans; 
}
```
