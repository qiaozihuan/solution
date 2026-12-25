### 思路：

考虑动态规划算法，定义 $dp_u$ 表示目前选的餐厅的覆盖范围都在 $u$ 子树内的最优权值。

如果 $u$ 没被覆盖：

$$dp_u \gets \sum_{v \in son(u)} dp_v$$

否则 $u$ 恰好被覆盖（不能覆盖出子树），且覆盖它的餐厅 $p_i$ 在它子树内深度差 $d_i$ 的位置，即 $u$ 是 $p_i$ 是 $d_i$ 层祖先；于是先把每个餐厅挂到其 $d_i$ 倍祖先上处理。

然后考虑选了 $p_i$ 后，把 $u$ 子树断开成若干联通块，这些联通快的根 $x$ 显然都是满足 $\operatorname{dis}(p_i, x) = d_i + 1$ 的那些点，使用这些点的 $dp$ 来更新，于是得到：

$$dp_u \gets w_i + \sum_{x \in sub(u), \operatorname{dis}(p_i, x) = d_i + 1} dp_x$$

涉及到树上的距离问题，考虑点分树优化 dp，挂到点分树上的父亲上处理即可，需要维护 $f_{u, i}, g_{u, i}$ 表示点分树 $u$ 子树内到 $u$ 原树距离为 $i$ 的点的 $dp$ 值，$g$ 是到 $u$ 点分树父亲的。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
using namespace __gnu_pbds;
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
const int N = 1e5 + 10, M = 18;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-')
			f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
		write(x / 10);
	putchar(x % 10 + '0');
}
ll ans;
int n, m, x, d, w;
int Fa[M][N];
ll dp[N];
vector<int> E[N];
vector<pair<int, pair<int, int>>> V[N];
inline void add(int u, int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
inline void dfs(int u, int fa){
	for(int i = 1; i < M; ++i){
		Fa[i][u] = Fa[i - 1][Fa[i - 1][u]];
		if(!Fa[i][u])
		  break;
	}
	for(auto v : E[u]){
		if(v == fa)
		  continue;
		Fa[0][v] = u;
		dfs(v, u);
	}
}
inline int getfa(int u, int k){
	for(int i = M - 1; i >= 0; --i){
		if((k >> i) & 1){
			u = Fa[i][u];
			if(!u)
			  return 1;
		}
	}
	return u;
}
namespace LCA{
	int fa[N], son[N], siz[N], dep[N], top[N];
	inline void dfs1(int u, int f){
		siz[u] = 1;
		for(auto v : E[u]){
			if(v == f)
			  continue;
			fa[v] = u;
			dep[v] = dep[u] + 1;
			dfs1(v, u);
			siz[u] += siz[v];
			if(siz[v] > siz[son[u]])
			  son[u] = v;
		}
	}
	inline void dfs2(int u, int k){
//		cerr << u << '\n'; 
		top[u] = k;
		if(!son[u])
		  return ;
		dfs2(son[u], k);
		for(auto v : E[u]){
			if(v == fa[u] || v == son[u])
			  continue;
			dfs2(v, v);
		}
	}
	inline int LCA(int u, int v){
		while(top[u] != top[v]){
			if(dep[top[u]] < dep[top[v]])
			  swap(u, v);
			u = fa[top[u]];
		}
		return dep[u] < dep[v] ? u : v;
	}
	inline int getdis(int u, int v){
		return dep[u] + dep[v] - 2 * dep[LCA(u, v)];
	}
	inline void init(){
//		cerr << "Yes\n";
		dfs1(1, 1);
//		cerr << "Yes\n";
		dfs2(1, 1);
//		cerr << "Yes\n";
	}
};
namespace Tree{
	int rt, sum, Max;
	int fa[N], siz[N], dep[N];
	int dis[M][N];
	bool del[N];
	inline void getroot(int u, int fa){
		int s = 0;
		siz[u] = 1;
		for(auto v : E[u]){
			if(v == fa || del[v])
				continue;
			getroot(v, u);
			siz[u] += siz[v];
			s = max(s, siz[v]);
		}
		s = max(s, sum - siz[u]);
		if(s < Max){
			Max = s;
			rt = u;
		}
	}
	inline void Get(int u, int p){
		rt = 0;
		sum = Max = p;
		getroot(u, 0);
		getroot(rt, 0);
	}
	inline void solve(int u){
		del[u] = 1;
		for(auto v : E[u]){
			if(del[v])
				continue;
			Get(v, siz[v]);
			fa[rt] = u;
			dep[rt] = dep[u] + 1;
			solve(rt);
		}
	}
	inline void init(){
//		cerr << "Yes\n";
		LCA::init();
//		cerr << "Yes\n";
		Get(1, n);
		solve(rt);
//		cerr << "Yes\n";
		for(int i = 1; i <= n; ++i)
		  for(int j = i; j; j = fa[j])
			dis[dep[i] - dep[j]][i] = LCA::getdis(i, j);
//		cerr << "Yes\n";
	}
	cc_hash_table<int, ll> f[N], g[N];
	inline void ins(int u, ll w){
		for(int v = u; v; v = fa[v]){
			f[v][dis[dep[u] - dep[v]][u]] += w;
			g[v][dis[dep[u] - dep[v] + 1][u]] += w;
		}
	}
	inline ll ask(int u, int d){
		ll sum = 0;
		for(int v = u; v; v = fa[v]){
			if(dis[dep[u] - dep[v] + 1][u] <= d)
			  sum -= g[v][d - dis[dep[u] - dep[v] + 1][u]];
			if(dis[dep[u] - dep[v]][u] <= d)
			  sum += f[v][d - dis[dep[u] - dep[v]][u]];
		}
		return sum;
	}
}
inline void DP(int u){
	for(auto v : E[u]){
		if(v == Fa[0][u])
		  continue;
		DP(v);
		dp[u] += dp[v];
	}
	for(auto t : V[u]){
		x = t.fi, d = t.se.fi, w = t.se.se;
//		cerr << "ask1\n";
		dp[u] = max(dp[u], Tree::ask(x, d + 1) + w);
//		cerr << "ask2\n";
	}
	Tree::ins(u, dp[u]);
	ans = max(ans, dp[u]);
//	if(dp[u] == 454439798100ll)
//	  cerr << dp[u] << '\n';
}
bool End;
int main(){
//	open("P12730_29.in", "P12730_29.ans");
	n = read(), m = read();
	for(int u, v, i = 1; i < n; ++i){
		u = read(), v = read();
		add(u, v);
	}
	dfs(1, 1);
	while(m--){
		x = read(), d = read(), w = read();
		V[getfa(x, d)].push_back({x, {d, w}});
	}
//	write(sum);
//	putchar('\n');
	Tree::init();
//	cerr << "Yes\n";
	DP(1);
	write(ans);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
