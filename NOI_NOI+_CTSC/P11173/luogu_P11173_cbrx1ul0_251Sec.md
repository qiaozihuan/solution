瞪眼之后发现所求就是所有 $n$ 个点 DAG 的最长路，乘上 $(a-1)$ 的边数次方，求和。

把 DAG 的点按照以它结尾的最长路长度分层，那么对于第 $i$ 层的点一定有至少一个第 $(i-1)$ 层的点向它连边，且有任意多个 $<i-1$ 层的点向它连边。

直接对着这个东西 DP，$f(i,j,k)$ 代表 $i$ 层，$j$ 个点，最后一层有 $k$ 个点的方案数。这是 $O(n^4)$ 的。

层数在 DP 过程中没有什么用，只有在最后统计答案的时候需要乘上层数的贡献，考虑这个贡献的组合意义，实际上相当于在这个 DAG 中选出一层，于是设 $f(i,j,0/1)$ 代表 $i$ 个点，最后一层有 $j$ 个点，是否选出了一层的方案数。这样就是 $O(n^3)$ 的。

官方题解中对 $f(i,j,0/1)$ 除掉了 $i!$，所以需要求阶乘逆元，不过我们其实可以不除，在转移的时候乘组合数即可。所以这题其实可以做任意模数。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int P = 202407031;
int n;
unsigned long long a;
ll pw[100005];
ll QPow(ll a, ll b) {
	ll res = 1;
	for (; b; b >>= 1, a = a * a % P) if (b & 1) res = res * a % P;
	return res;
}
ll f[605][605][2], c[605][605];
int main() {
	scanf("%d%llu", &n, &a), a %= P;
	for (int i = 0; i <= n; i++) {
		for (int j = 1; j <= i; j++) c[i][j] = (c[i - 1][j - 1] + c[i - 1][j]) % P;
		c[i][0] = 1;
	}
	pw[0] = 1;
	for (int i = 1; i <= 100000; i++) pw[i] = pw[i - 1] * a % P;
	for (int i = 1; i <= n; i++) f[i][i][0] = f[i][i][1] = 1;
	for (int i = 0; i <= n; i++) {
		for (int j = 0; j <= i; j++) {
			ll s = (pw[j] + P - 1) % P, t = 1;
			for (int x = 1; i + x <= n; x++) {
				t = t * s % P;
				for (int k = 0; k < 2; k++) {
					for (int y = k; y < 2; y++) {
						(f[i + x][x][y] += f[i][j][k] * c[i + x][x] % P * pw[x * (i - j)] % P * t % P) %= P;
					}
				}
			}
		}
	}
	ll ans = 0;
	for (int j = 1; j <= n; j++) ans += f[n][j][1];
	printf("%lld\n", ans % P);
	return 0;
}
```
