简单容斥，场切了。

### 思路：

求的是 $u \to v$ 走了恰好 $d$ 条边且中间不经过 $u, v$ 的方案数。

首先考虑朴素的没有限制的设 $dp_{i, u, v}$ 表示 $u \to v$ 走了恰好 $i$ 条边的方案数，显然有：

$$dp_{i, u, v} = \sum_{k = 1}^n [(k, v) \in E] dp_{i - 1, u, k}$$

然后考虑一个一个去掉限制，设 $f_{i, u, v}$ 表示 $u \to v$ 走了恰好 $i$ 条边且**第一次**到达 $v$ 的方案数，考虑容斥减去，即枚举第一次到达 $v$ 的时间：

$$f_{i, u, v} = dp_{i, u, v} - \sum_{j = 1}^{i - 1} f_{j, u, v} dp_{i - j, v, v} $$

然后考虑怎么解决不回到起点的问题，一样的令 $g_{i, u, v}$ 表示在**扣掉**点 $v$ 的图上从 $u$ 走 $i$ 条边回到 $u$ 的方案数，容斥的话就是枚举 $u$ 第一次到 $v$ 的时间来减去：

$$g_{i, u, v} = dp_{i, u, u} - \sum_{j = 1}^{i - 1} f_{j, u, v} dp_{i - j, v, u}$$

现在来考虑计算答案，可以考虑枚举**最后一次**回到 $u$ 的时间来容斥：

$$ans_{i, u, v} = f_{i, u, v} - \sum_{j = 1}^{i - 1} g_{j, u, v} ans_{i - j, u, v}$$

时间复杂度为 $O(n^3 d + n^2 d^2 + q)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 105, K = 51;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-') f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){ putchar('-'); x = -x; }
	if(x > 9) write(x / 10);
	putchar(x % 10 + '0');
}
int n, m, mod, q;
int a[N][N];
int dp[K][N][N], f[K][N][N], g[K][N][N], ans[K][N][N];
inline int add(int a, int b){ a += b; if(a >= mod) a -= mod; return a; }
inline int dec(int a, int b){ a -= b; if(a < 0) a += mod; return a; }
bool End;
int main(){
	//open("duel.in", "duel.out");
	n = read(), m = read(), mod = read();
	for(int i = 1; i <= m; ++i){
		int u = read(), v = read();
		a[u][v] = add(a[u][v], 1);
	}
	for(int i = 1; i <= n; ++i) dp[0][i][i] = 1;
	for(int i = 1; i <= n; ++i)
		for(int j = 1; j <= n; ++j)
			dp[1][i][j] = a[i][j] % mod;
	for(int d = 2; d <= 50; ++d){
		for(int i = 1; i <= n; ++i){
			for(int k = 1; k <= n; ++k){
				if(!dp[d - 1][i][k]) continue;
				ll t = dp[d - 1][i][k];
				for(int j = 1; j <= n; ++j){
					if(!a[k][j]) continue;
					dp[d][i][j] = (dp[d][i][j] + t * a[k][j]) % mod;
				}
			}
		}
	}
	for(int d = 1; d <= 50; ++d){
		for(int u = 1; u <= n; ++u){
			for(int v = 1; v <= n; ++v){
				int x = dp[d][u][v];
				for(int t = 1; t <= d - 1; ++t){
					x = dec(x, (ll)f[t][u][v] * dp[d - t][v][v] % mod);
				}
				f[d][u][v] = x;
			}
		}
	}
	for(int u = 1; u <= n; ++u)
		for(int v = 1; v <= n; ++v)
			g[0][u][v] = 1 % mod;
	for(int s = 1; s <= 50; ++s){
		for(int u = 1; u <= n; ++u){
			for(int v = 1; v <= n; ++v){
				int x = dp[s][u][u];
				for(int t = 1; t <= s; ++t){
					x = dec(x, (ll)f[t][u][v] * dp[s - t][v][u] % mod);
				}
				g[s][u][v] = x;
			}
		}
	}
	for(int d = 1; d <= 50; ++d){
		for(int u = 1; u <= n; ++u){
			for(int v = 1; v <= n; ++v){
				if(u == v){ ans[d][u][v] = 0; continue; }
				int x = f[d][u][v];
				for(int s = 1; s <= d - 1; ++s){
					x = dec(x, (ll)g[s][u][v] * ans[d - s][u][v] % mod);
				}
				ans[d][u][v] = x;
			}
		}
	}
	q = read();
	while(q--){
		int u = read(), v = read(), d = read();
		write(ans[d][u][v]);
		putchar('\n');
	}
	return 0;
}
```
