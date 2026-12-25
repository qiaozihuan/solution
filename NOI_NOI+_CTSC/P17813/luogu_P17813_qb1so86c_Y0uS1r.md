一个比较慢的 Burnside 做法。

根据 Burnside 引理，我们容易得出 $ans=\frac{1}{n}\sum\limits_{i=1}^n f(i)$，其中 $f(i)$ 表示将环顺时针旋转 $i$ 次后不变的方案数。

注意到：$n$ 元环上，顺时针旋转 $k$ 次不变等价于存在 $\gcd(k,n)$ 的循环节。于是我们枚举循环节长度 $d$，那么要求 $\gcd(i,n)=d$ 这样的 $i$ 显然有 $\varphi(\frac{n}{d})$ 个。所以答案就变成了：$\frac{1}{n}\sum\limits_{d\mid n} \varphi(\frac{n}{d})f(d)$。

考虑怎么求 $f(d)$。这等价于把 $d$ 个数排成一列，并且首尾连起来后合法的方案数。直接枚举前面三个数填什么，然后暴力 dp。设 $f_{i,S}$ 表示 $i$ 个数，最后三个的状态是 $S$ 的方案数。转移直接枚举下一个填什么，判断是否合法即可。最后对所有的 $f_{d,S}$ 判断和枚举的前面三个数拼起来是否合法，然后累加即可。

我们只需要跑一次 dp，就能把所有 $f(d)$ 都求出来。时间复杂度 $\mathcal O(V^7 n),V=4$，实际上跑得挺快的。赛时加了循环展开交的，最慢的点跑了 1.8s。

:::success
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5, p = 998244353; int f[N][1<<6];
int qpow(int a, int b) { int ret = 1; for(; b; b >>= 1, a = a * 1ll * a % p) if(b&1) ret = ret * 1ll * a % p; return ret; }
bool vis[1<<8]; int phi[N], prime[N], cnt, ans[N]; bool isprime[N];
inline void init() {
	phi[1] = 1;
	for(int i = 2; i <= N - 5; i++) {
		if(!isprime[i]) prime[++cnt] = i, phi[i] = i - 1;
		for(int j = 1; j <= cnt && prime[j] * i <= N - 5; j++) {
			isprime[i*prime[j]] = 1;
			if(i % prime[j] == 0) { phi[i*prime[j]] = prime[j] * phi[i]; break; }
			phi[i*prime[j]] = phi[i] * phi[prime[j]];
		}
	}
}
inline void add(int &x, int d) { if(x + d >= p) x = x + d - p; else x += d; }
void solve(int n) {
	int sum = 0;
	for(int i = 0; i < 4; i++) {
		int s = (i << 6) ^ (i << 4) ^ (i << 2) ^ i;
		if(!vis[s]) sum++;
	}
	ans[1] = sum;
	sum = 0;
	for(int i = 0; i < 4; i++) {
		for(int j = 0; j < 4; j++) {
			int s1 = (i << 6) ^ (j << 4) ^ (i << 2) ^ j;
			int s2 = (j << 6) ^ (i << 4) ^ (j << 2) ^ i;
			if(!vis[s1] && !vis[s2]) sum++;
		}
	}
	ans[2] = sum;
	sum = 0;
	for(int i = 0; i < 4; i++) {
		for(int j = 0; j < 4; j++) {
			for(int k = 0; k < 4; k++) {
				int s1 = (i << 6) ^ (j << 4) ^ (k << 2) ^ i;
				int s2 = (j << 6) ^ (k << 4) ^ (i << 2) ^ j;
				int s3 = (k << 6) ^ (i << 4) ^ (j << 2) ^ k;
				if(!vis[s1] && !vis[s2] && !vis[s3]) sum++;
			}
		}
	}
	ans[3] = sum;
	int lim = (1<<6);
	for(int S = 0; S < lim; S++) {
		for(int i = 1; i <= n; i++) memset(f[i], 0, sizeof f[i]);
		f[3][S] = 1;
		for(int l = 4; l <= n; l++) {
			 for(int T = 0; T < lim; T++) {
			 	if(!f[l-1][T]) continue ;
			 	if(!vis[(T<<2)]) add(f[l][((T<<2))&(lim-1)], f[l-1][T]);
			 	if(!vis[(T<<2)^1]) add(f[l][((T<<2)^1)&(lim-1)], f[l-1][T]);
			 	if(!vis[(T<<2)^2]) add(f[l][((T<<2)^2)&(lim-1)], f[l-1][T]);
			 	if(!vis[(T<<2)^3]) add(f[l][((T<<2)^3)&(lim-1)], f[l-1][T]);
			}
		}
		for(int l = 4; l <= n; l++) {
			for(int T = 0; T < lim; T++) {
				int s1 = (T << 2) ^ (S >> 4);
				int s2 = (T << 4) ^ (S >> 2); s2 = s2 & ((1 << 8) - 1);
				int s3 = (T << 6) ^ S; s3 = s3 & ((1 << 8) - 1);
				if(!vis[s1] && !vis[s2] && !vis[s3]) add(ans[l], f[l][T]);
			}
		}
	}
}
int main() {
	int n, m; scanf("%d%d", &n, &m); while(m--) { int a1, a2, a3, a4; scanf("%d%d%d%d", &a1, &a2, &a3, &a4); vis[(a1<<6)^(a2<<4)^(a3<<2)^a4] = 1; }
	init(); solve(n); int sum = 0; for(int d = 1; d <= n; d++) if(n % d == 0) add(sum, phi[n/d] * 1ll * ans[d] % p);
	printf("%lld\n", sum * 1ll * qpow(n, p - 2) % p);
	return 0;
}
```
