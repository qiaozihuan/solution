**2026.2.23：liujiayi666大神指出状态转移方程有个地方写错了，已改正，辛苦管理重新审核。**

:::info[题目基本信息]
省选/NOI-

考察：组合数学，树形dp，逆元。

给你一棵以 1 为根的 $ n $ 个点的树，设 $ p $ 为树的拓扑序，其中 $ p_1=1 $，让你求出满足 $ p_i=i $ 的 $ p $ 的数量。答案对 $ 998244353 $ 取模。

数据范围：

- $ 2 \le n \le 5000 $
:::
前情提要：

- $ g_x $，以 $ x $ 为根的子树的拓扑序的数量。

- $ siz_x $，以 $ x $ 为根的子树内的节点数量。

- $ sub_x $，以 $ x $ 为根的子树内的节点集合。

- $ son_x $，$ x $ 的子节点集合。

有一个结论：$ g_u= \displaystyle \frac{siz_u!}{\prod_{v\in sub_u} siz_v} $

:::success[证明]
考虑数学归纳法。

当 $ siz_u=1 $ 时，显然 $ g_u=\frac{1!}{1}=1 $。

当 $ siz_u=2 $ 时，显然 $ g_u=\frac{2!}{1\times 2}=1 $。

推广到一般情况。

拓扑序的构造分两步：

- 首先，$ u $ 的子树 $ v $ 的合法方案为 $ g_v $。
- 然后，将这些拓扑序交错排列成一个序列，同时保持每个拓扑序的相对顺序。交错排列的方式数为 $ \displaystyle \frac{(siz_u-1)!}{\prod_{v\in son_u} siz_v} $。

于是，$ g_u=\displaystyle \frac{(siz_u - 1)!}{\prod_{v\in son_u} siz_v}\cdot\prod_{v\in son_u} g_v $。

根据归纳假设得：

$$
\begin{aligned}
\\g_u&=\displaystyle \frac{(siz_u-1)!}{\prod_{v\in son_u} siz_v}\cdot\prod_{v\in son_u} \frac{siz_v!}{\prod_{w\in sub_v} siz_w}
\\&=\displaystyle \frac{(siz_u-1)!}{\prod_{v\in son_u}\prod_{w\in sub_v} siz_w}
\\&=\displaystyle \frac{(siz_u-1)!}{\prod_{v\in \complement_{sub_u}\{u\}} siz_v}
\\&=\displaystyle \frac{siz_u!}{\prod_{v\in sub_u} siz_v}
\end{aligned}
$$

证毕。
:::
直接 dp 求答案有些麻烦，设 $ f_{u,i} $ 表示视作将 $ u $ 以下的枝叶摘掉后，结点 $ u $ 在拓扑序中为第 $ i $ 个位置的方案数。显然 $ f_{1,1}=1 $，然后在从 $ f_{u,i} $ 转移到子结点 $ f_{v,j} $ 时，$ v $ 子树在 $ u $ 子树的子树补中的 $ siz_u−siz_v−1 $ 个点能在 $ n−i−siz_u $ 个位置中任意选。这些 $ u $ 的除 $ v $ 之外的子树相互之间又相当于形成了一个新的子树，于是有上文所证的结论，综上：
$$
f_{v,j}=\displaystyle\sum_{i=1}^{j-1}f_{u,i}\cdot\binom{n-i-siz_v}{siz_u-siz_v-1}\cdot\frac{(siz_u-siz_v-1)!}{\prod_{v\in\complement_{sub_u}(sub_v\cup\{u\})}siz_v}
$$
注意到转移跟 $ j $ 没有半点关系，于是可以前缀和优化到单次转移 $ \mathcal O(1) $。

这时答案为
$$
f_{u,u}\cdot\binom{n-u}{siz_u-1}\cdot\displaystyle \frac{siz_u!}{\prod_{v\in sub_u} siz_v}
$$
。
状态 $ \mathcal O(n^2) $，转移 $ \mathcal O(1) $，总时间复杂度 $ \mathcal O(n^2) $。

注意要预处理逆元不然会退化到 $ \mathcal O(n^2\log n) $。

AC code：
```cpp
// Problem: P14016 [ICPC 2024 Nanjing R] 拓扑
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P14016
// Memory Limit: 1024 MB
// Time Limit: 2000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h> 
#define pb push_back 
using namespace std;
bool ST;

const int N = 5e3 + 5;
const int mod = 998244353;

int n,f[N][N];
int siz[N],sizinv[N];
int sub[N],subinv[N];
int fac[N],inv[N];
vector<int> t[N];

int qpow(int a,int b){
	int cur = 1;
	for (;b;b >>= 1,a = 1ll * a * a % mod) if (b & 1) cur = 1ll * cur * a % mod;
	return cur;
}

int C(int x,int y){
	if (x < y || x < 0 || y < 0) return 0;
	return 1ll * fac[x] * inv[y] % mod * inv[x - y] % mod;
}

void dfs1(int u){
	siz[u] = 1,subinv[u] = sub[u] = 1;
	for (auto v : t[u]){
		dfs1(v);
		siz[u] += siz[v];
		subinv[u] = 1ll * subinv[u] * subinv[v] % mod;
		sub[u] = 1ll * sub[u] * sub[v] % mod;
	}sizinv[u] = qpow(siz[u],mod - 2);
	sub[u] = 1ll * sub[u] * siz[u] % mod;
	subinv[u] = 1ll * subinv[u] * sizinv[u] % mod;
}

void dfs(int u){
	for (auto v : t[u]){
		for (int j = 1;j <= n;++j){
			int cur = 1ll * f[u][j - 1] * C(n - j - siz[v] + 1,siz[u] - siz[v] - 1) % mod * fac[siz[u] - siz[v] - 1] % mod;
			cur = 1ll * cur * subinv[u] % mod * sub[v] % mod * siz[u] % mod;
			f[v][j] = (f[v][j - 1] + cur) % mod;
		}dfs(v);
	}
}

bool ED;
signed main(){
	ios_base::sync_with_stdio(false); cin.tie(0);
	default_random_engine rnd(time(0));
	uniform_int_distribution<int> rndd;
    
    cin >> n;
    fac[0] = 1;
    for (int i = 2,x;i <= n;++i){cin >> x;t[x].pb(i);}
    for (int i = 1;i <= n;++i) fac[i] = 1ll * fac[i - 1] * i % mod;
    inv[n] = qpow(fac[n],mod - 2);
    for (int i = n - 1;i >= 0;--i) inv[i] = 1ll * inv[i + 1] * (i + 1) % mod;
    dfs1(1);
    f[1][1] = 1;
    dfs(1);
    for (int i = 1;i <= n;++i){
    	int cur = 1ll * f[i][i] * C(n - i,siz[i] - 1) % mod * fac[siz[i]] % mod * subinv[i] % mod;
    	cout << cur << ' ';
    }
    
    cerr << "time used: " << 1.0 * clock() / CLOCKS_PER_SEC * 1000 << "ms\n";
    cerr << "memory used: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}

```
