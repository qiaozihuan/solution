## 题意
对于 $n$ 个节点的树，令 $(p_v, v)$ 是树的一条边，给定 $n - 1$ 个约束条件 $a_{p_v} \lt a_v$ 或 $a_{p_v} \gt a_v$，其中数组 $a$ 是一个长度为 $n$ 的排列，$2 \le v \le n$，$1 \le n \le 3000$，求数组 $a$ 有多少种排列，答案对 $10^9 + 7$ 取模。

## 思路
根据约束，可以建立一张有向无环图，最后的答案是这张图的拓扑序数。

直接求很难求（可以状压 dp，但显然超时），注意到这道题所建的图是一棵树的性质，或许可以通过树型 dp 解决问题。

把不知道的变量作为状态。

设 $f_{u, j}$ 表示以 $u$ 为根的子树，已经排好拓扑序，其中 $u$ 排在第 $i$ 位的方案数。

我们需要将 $u$ 的儿子 $v$ 的状态合并到 $u$。令 $f_{v, k}$ 就表示以 $v$ 排第 $k$ 的方案数。这里需要分类讨论 $u$ 和 $v$ 的关系，这里讲 $u \lt v$ 的情况，$u \gt v$ 同理。

根据状态定义，我们知道当前 $u$ 和 $v$ 都是排好拓扑序了，现在合并来自 $v$ 的节点只影响 $u$ 前面、$u$ 之后的顺序，我们转移的时候也只用考虑这两方面。

设 $x$ 为来自 $v$ 现在要排在 $u$ 前面的节点数，由于当前情况是 $u$ 在 $v$ 前面，且题目的约束条件构成一棵树，所以 $v$ 前面的 $k - 1$ 个点和 $u$ 及以前的 $j$ 个点的“优先级”是一样的，都是在 $v$ 前面且可以互换顺序。$v$ 后面的点同理。合并后的新状态就是 $f_{u, j + x}$，考虑一下插入的顺序，$u$ 前面的 $j + x - 1$ 个点有 $x$ 个来自 $v$，方案数为 $j + x - 1 \choose x$；$u$ 之后 $sz_u + sz_v - x - j$ 个点有 $sz_v - x$ 个来自 $v$，方案数为 $sz_u + sz_v - x - j \choose sz_v - x$，其中 $sz_u$ 表示合并前 $u$ 的子树大小。

状态转移方程就出来了，在 $u \lt v$ 下：

$$f_{u, j + x} \gets \sum_{j = 1}^{sz_u} \sum _{k = 1}^{sz_v} \sum_{x = 0}^{k - 1}(f_{u, j} \times f_{v, k} \times {j + x - 1 \choose x} \times {sz_u + sz_v - x - j \choose sz_v - x})$$

$u \gt v$ 同理，只是边界不太一样：

$$f_{u, j + x} \gets \sum_{j = 1}^{sz_u} \sum _{k = 1}^{sz_v} \sum_{x = k}^{sz_v}(f_{u, j} \times f_{v, k} \times {j + x - 1 \choose x} \times {sz_u + sz_v - x - j \choose sz_v - x})$$

初始化为叶子节点 $f_{u, 1} \gets 1$；答案为 $\sum_{i = 1}^{n}f_{1, i}$，这里的 $1$ 就是根节点。

到这里就完成了 $\mathcal{O}(n^3)$ 的做法，实现上要注意转移时候的 $f_{u,j}$ 是更新前的 $f_{u,j}$，需要拿数组记录一下；存树的时候存双向边，但记录一下边权来表示题目中的约束即可。可以拿这道题的弱化版 [P3757 [CQOI2017] 老C的键盘](https://www.luogu.com.cn/problem/P3757) 写一下暴力，只是输入和本题略微不同。

::::info[本题 $\mathcal{O}(n^3)$ 做法代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int Mod = 1e9 + 7, N = 3e3;
inline int qpow(int x, int y){
	int Ans = 1;
	while(y > 0){
		if(y & 1){
			Ans = 1ll * Ans * x % Mod;
		}
		x = 1ll * x * x % Mod;
		y >>= 1;
	}
	return Ans;
}
struct node{
	int v, w;
	node(): v(0), w(0){}
	node(int i, int j): v(i), w(j){}
};
vector<node> e[N + 5];
int sz[N + 5], f[N + 5][N + 5], inv[N +5], fac[N + 5], g[N + 5];
/*
f[u][i]: 以 u 为根的子树，在保证拓扑序下，u在拓扑序排第 i 位的方案数 
*/
inline int C(int n, int m){
	if(m > n) return 0;
	if(m == 0 || n == m) return 1;
	return 1ll * fac[n] * inv[m] % Mod * inv[n - m] % Mod;
}
void dfs(int u, int fa){
	sz[u] = 1;
	f[u][1] = 1;
	for(node i : e[u]){
		if(i.v == fa) continue;
		dfs(i.v, u);
		int v = i.v;
		//cerr << u << ' ' << v << '\n';
		for(int i = 1; i <= sz[u]; ++i){
			g[i] = f[u][i];
			f[u][i] = 0;
		}
		if(i.w == 1){//u < v
			for(int j = 1; j <= sz[u]; ++j){
				for(int k = 1; k <= sz[v]; ++k){
					for(int x = 0; x < k; ++x){
						f[u][j + x] = (f[u][j + x] + 1ll * g[j] * f[v][k] % Mod * C(x + j - 1, x) % Mod * C(sz[u] + sz[v] - x - j, sz[v] - x) % Mod) % Mod;
						 
					}
				}
			}
		}
		else{//v < u 
			for(int j = 1; j <= sz[u]; ++j){
				for(int k = 1; k <= sz[v]; ++k){
					for(int x = k; x <= sz[v]; ++x){
						f[u][j + x] = (f[u][j + x] + 1ll * g[j] * f[v][k] % Mod * C(x + j - 1, x) % Mod * C(sz[u] + sz[v] - x - j, sz[v] - x) % Mod) % Mod;
					}
				}
			}
		}
		sz[u] += sz[v];
//		cerr << u << ' ' << v << ' '<< f[u][1] << '\n';
	}
	
}
inline void run(){
	int n, ans = 0;
	cin >> n;
	for(int i = 1; i <= n; ++i){
		vector<node>().swap(e[i]);
	}
	memset(f, 0, sizeof(f));
	memset(sz, 0, sizeof(sz));
	for(int i = 2; i <= n; ++i){
		int u, v = i;
		char rel;
		cin >> u >> rel;
		e[u].emplace_back(v, rel == '<');
		e[v].emplace_back(u, rel == '>');
	}
	
	dfs(1, 0);
	for(int i = 1; i <= sz[1]; ++i){
		ans = (ans + f[1][i]) % Mod;
	}
	cout << ans << '\n';
//	cerr << "HELLO!\n";
}
int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	fac[0] = fac[1] = inv[1] = 1;
	for(int i = 2; i <= N; ++i){
		fac[i] = 1ll * fac[i - 1] * i % Mod;
		inv[i] = qpow(fac[i], Mod - 2);
	}
	int T = 1;
	while(T--) run();
	return 0;
} 
```
::::
考虑优化。观察一下转移方程，发现变量 $k$ 只在 $f_{v, k}$ 这里出现过，我们把 $k$ 的枚举换到循环最里面看看（还是以 $u \lt v$ 为例）：
$$\sum_{j = 1}^{sz_u} \sum _{k = 1}^{sz_v} \sum_{x = 0}^{k - 1} \cdots = \sum_{j = 1}^{sz_u}\sum_{x = 0 \lt k}^{sz_v - 1} \sum _{k = 1}^{sz_v} \cdots = \sum_{j = 1}^{sz_u}\sum_{x = 0}^{k - 1} \sum _{k = x + 1}^{sz_v} $$
这样就可以通过前缀和优化，优化掉最后一层循环，从而达到 $\mathcal{O}(n^2)$ 的时间复杂度啦~

关于时间复杂度为什么是平方而不是三方（外面还有一个 dfs），可以感性理解一下，对于树上的每一对点都在它们 lca 处计算了一次，所以加起来是 $n^2$ 的。

## 代码
组合数通过 $\mathcal{O}(n^2)$ 的杨辉三角或 $\mathcal{O}(n \log n)$ 的阶乘和阶乘逆元求都可以，不知道有没有 $\mathcal{O}(n)$ 做法。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int Mod = 1e9 + 7, N = 3e3;
inline int qpow(int x, int y){
	int Ans = 1;
	while(y > 0){
		if(y & 1){
			Ans = 1ll * Ans * x % Mod;
		}
		x = 1ll * x * x % Mod;
		y >>= 1;
	}
	return Ans;
}
struct node{
	int v, w;
	node(): v(0), w(0){}
	node(int i, int j): v(i), w(j){}
};
vector<node> e[N + 5];
int n;
int sz[N + 5], f[N + 5][N + 5], inv[N +5], fac[N + 5], g[N + 5];
/*
f[u][i]: 以 u 为根的子树，在保证拓扑序下，u在拓扑序排第 i 位的方案数 
*/
inline int C(int n, int m){
	if(m > n) return 0;
	if(m == 0 || n == m) return 1;
	return 1ll * fac[n] * inv[m] % Mod * inv[n - m] % Mod;
}
void dfs(int u, int fa){
	sz[u] = 1;
	f[u][1] = 1;
	for(node i : e[u]){
		if(i.v == fa) continue;
		dfs(i.v, u);
		int v = i.v;
		//cerr << u << ' ' << v << '\n';
		for(int i = 1; i <= sz[u]; ++i){
			g[i] = f[u][i];
			f[u][i] = 0;
		}
		if(i.w == 1){//u < v
			for(int j = 1; j <= sz[u]; ++j){
				for(int x = 0; x < sz[v] && x + j <= n; ++x){
					f[u][j + x] = (f[u][j + x] + 1ll * g[j] * ((f[v][sz[v]] - f[v][x] + Mod) % Mod) % Mod * C(x + j - 1, x) % Mod * C(sz[u] + sz[v] - x - j, sz[v] - x) % Mod) % Mod;
				}
			}
		}
		else{//v < u 
			for(int j = 1; j <= sz[u]; ++j){
				for(int x = 1; x <= sz[v] && x + j <= n; ++x){
					f[u][j + x] = (f[u][j + x] + 1ll * g[j] * f[v][x] % Mod * C(x + j - 1, x) % Mod * C(sz[u] + sz[v] - x - j, sz[v] - x) % Mod) % Mod;
				}
			}
		}
		sz[u] += sz[v];
//		cerr << u << ' ' << v << ' '<< f[u][1] << '\n';
	}
	for(int i = 1; i <= sz[u]; ++i){
		f[u][i] = (f[u][i] + f[u][i - 1]) % Mod;
	}
}
inline void run(){
	cin >> n;
	for(int i = 1; i <= n; ++i){
		vector<node>().swap(e[i]);
	}
	memset(f, 0, sizeof(f));
	memset(sz, 0, sizeof(sz));
	for(int i = 2; i <= n; ++i){
		int u, v = i;
		char rel;
		cin >> u >> rel;
		e[u].emplace_back(v, rel == '<');
		e[v].emplace_back(u, rel == '>');
	}
	
	dfs(1, 0);
	cout << f[1][n] << '\n';
//	cerr << "HELLO!\n";
}
int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	fac[0] = fac[1] = inv[1] = 1;
	for(int i = 2; i <= N; ++i){
		fac[i] = 1ll * fac[i - 1] * i % Mod;
		inv[i] = qpow(fac[i], Mod - 2);
	}
	int T = 1;
	while(T--) run();
	return 0;
} 
```
## 双倍经验
[P3757 [CQOI2017] 老C的键盘](https://www.luogu.com.cn/problem/P3757)，本题暴力做法，输入略微不同。

[P4099 [HEOI2013] SAO](https://www.luogu.com.cn/problem/P4099)，有多测（记得清空数据），输入略微不同。
