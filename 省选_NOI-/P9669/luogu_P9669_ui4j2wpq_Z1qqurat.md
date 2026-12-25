声明：本文并不是标算的 $O\left(n^3\right)$ 做法题解，而是 $O\left(n^2\sqrt n\right)$ 的 Bonus 的题解。请确保你已经会了标算的三方做法再来看这篇题解，三方做法的细节将不予描述，可以参考代码 https://www.luogu.com.cn/paste/fjk0rzr5

不妨先分析复杂度瓶颈。

* $g$：转移时只涉及到儿子，而我们知道 $u=fa(v)$ 的 $(u,v)$ 对只有 $n-1$ 个，所以是 $O\left(n\right)$ 的。
* $f'$：我们发现链长为 $1$ 的菊花图就是复杂度上界，无论怎么卡转移的状态的上下界，复杂度都是 $O\left(n^3\right)$ 的。
* $f$：分析同 $f'$，也是 $O\left(n^3\right)$。
* $h$：这个也是 $O\left(n^3\right)$ 的，因为复杂度大致就是一个 $\sum siz_u(n-siz_u)$。

我们发现一个性质，在对于节点 $u$，用它的状态求 $v\in son(u)$ 的状态时，如果两个儿子 $v_1,v_2$ 满足 $siz_{v_1}=siz_{v_2}$，那么它们对应的 $f,h$ 都应该是相同的。所以我们考虑将子树 $siz$ 相同的儿子放在一起处理，可以直接看作同一个，然后由于 $\sum siz_v\le n$，实际上不同的 $siz_v$ 只有至多 $\sqrt n$ 种。这时候我们就变成了一个只有 $\sqrt n$ 种物品的多重背包，如果能在 $O\left(n^2\sqrt n\right)$ 内求得 $f'$，那么 $g,h$ 都是好求的了，因为只要考虑 $\sqrt n$ 个儿子。

$f'$ 实际上是一个需要记录物品数量的背包，我们考虑对 $f'$ 也是用类似于退背包的技巧，直接同时求 $f'$ 和 $f$，那么当我们选物品 $j$ 时，从 $f_{j}$ 来转移，就能保证不会选超过 $cnt_j$ 个 $j$ 物品。这样的话 $f',f,h$ 的复杂度就都变为了 $O\left(n^2\sqrt n\right)$。

CF 上的标程。

```cpp
#include<bits/stdc++.h>
#define L(i, j, k) for(int i = (j); i <= (k); ++i) 
#define R(i, j, k) for(int i = (j); i >= (k); --i) 
#define ll long long 
#define vi vector < int > 
#define sz(a) ((int) (a).size()) 
#define me(a, x) memset(a, x, sizeof(a)) 
using namespace std;
const int N = 507, FF = sqrt(N * 2) + 5, mod = 998244353; 
int qpow(int x, int y = mod - 2) {
	int res = 1;
	for(; y; x = (ll) x * x % mod, y >>= 1) if(y & 1) res = (ll) res * x % mod;
	return res;
}
int n, fa[N], fac[N], ifac[N], inv[N];
void inif(int n) {
	fac[0] = ifac[0] = inv[1] = 1;
	L(i, 2, n) inv[i] = (ll) inv[mod % i] * (mod - mod / i) % mod;
	L(i, 1, n) fac[i] = (ll) fac[i - 1] * i % mod, ifac[i] = (ll) ifac[i - 1] * inv[i] % mod;
}

vi e[N];
int siz[N], prd[N], ivprd[N]; 
void init(int x) {
	siz[x] = 1;
	int deg = 0;
	prd[x] = 1, ivprd[x] = 1;
	for(const int &v : e[x]) if(v != fa[x]) 
		fa[v] = x, init(v), siz[x] += siz[v], prd[x] = (ll) prd[x] * prd[v] % mod, ++deg, 
		ivprd[x] = (ll) ivprd[x] * ivprd[v] % mod;
	prd[x] = (ll) prd[x] * fac[deg] % mod;
	ivprd[x] = (ll) ivprd[x] * ifac[deg] % mod;
}

int dp[N][N], ns[N][N], kk[N];
int pm[N][N], rH[N];

int F[N]; 
int G[FF][N], H[FF][N];
int v[N], arc[N], tot;

void dfs(int x, int all) {
	vi _G;
	for(const int &v : e[x]) if(v != fa[x]) _G.emplace_back(v);
	
	int cnt = sz(_G);
	
	for(auto u : _G) 
		all = (ll) all * prd[u] % mod;
	L(i, 1, n) 
		ns[x][i] = (ll) dp[x][i] * all % mod * fac[sz(_G)] % mod;
	
	map < int, vi > mp;
	L(p, 0, cnt - 1) 
		mp[siz[_G[p]]].emplace_back(_G[p]);
	
	L(i, 0, cnt - 1) kk[i] = (ll) fac[i] * fac[cnt - i - 1] % mod;
	kk[cnt] = kk[cnt + 1] = 0;
	
	tot = 0;
	int sums = 0;
	for(auto U : mp) 
		sums += U.first * sz(U.second), ++tot, v[tot] = U.first, arc[tot] = sz(U.second);
	
	me(F, 0);
	L(p, 1, tot) me(H[p], 0), me(G[p], 0);
	F[0] = 1;
	L(i, 1, tot) G[i][0] = 1, (H[i][0] += kk[0]) %= mod; 
	
	L(i, 1, cnt) {
		R(j, sums, 0) {
			F[j] = 0; 
			L(p, 1, tot) 
				if(j >= v[p] && G[p][j - v[p]]) 
					(F[j] += (ll) arc[p] * G[p][j - v[p]] % mod) %= mod;
			F[j] = (ll) F[j] * inv[i] % mod;
			L(p, 1, tot) {
				G[p][j] = F[j];
				if(j >= v[p] && G[p][j - v[p]]) 
					(G[p][j] += mod - G[p][j - v[p]]) %= mod;
				(H[p][j] += (ll) G[p][j] * kk[i] % mod) %= mod;
			}
		}
	}
	
	L(p, 1, tot) {
		vi vc = mp[v[p]];
		
		me(rH, 0);
		L(i, 0, sums) if(H[p][i]) {
			L(k, 0, n) if(dp[x][k]) {
				(rH[k + i + 1] += (ll) dp[x][k] * H[p][i] % mod) %= mod;
			}
		}
		
		for(auto u : vc) 
			L(i, 0, n) 
				dp[u][i] = rH[i];
	}
	
	for(const int &v : _G) 
		dfs(v, (ll) all * ivprd[v] % mod);
}

mt19937_64 orz;
int main() {
	ios :: sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin >> n;
//	n = 500;
	inif(n + 1);
	L(i, 1, n - 1) {
		int u = i, v = i + 1;
		cin >> u >> v;
		e[u].emplace_back(v);
		e[v].emplace_back(u);
	}
	
	init(1);
	dp[1][1] = 1, dfs(1, 1);
	
	L(i, 1, n) {
		L(j, 1, n) 
			cout << ns[i][j] << ' ';
		cout << '\n';
	}
	return 0;
}
```
