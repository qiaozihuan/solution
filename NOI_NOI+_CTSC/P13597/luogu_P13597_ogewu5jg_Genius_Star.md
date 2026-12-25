### 思路：

简单 ds 题。

这个期望是显然的，对于每次询问 $s, t$，若以 $s$ 为根，则每个蓝色点的贡献 $u$ 是 $\frac{p_u}{sum_u}$，这里 $sum_u$ 表示 $u$ 子树内 $p$ 的和。

直接暴力 $O(nq)$ 做可以得到 30pts。

考虑优化，钦定树以 $1$ 为根，容易发现当切换到以 $s$ 为根时，只有 $fa_{\operatorname{lca}(s, t)}$ 到根路径上的蓝色点的贡献变了。

所以考虑对于每个点，先预处理出 $\frac{p_u}{sum_u}$，交换一条边 $u, v$ 时，只会影响 $O(1)$ 个点，直接修改即可。

查询 $s, t$ 的时候，先求出全局的 $\frac{p_u}{sum_u}$ 之和，减去 $s, t$ 路径和 $fa_{\operatorname{lca}(s, t)}$ 到根路径上的贡献即可。

然后我们来考虑 $h = fa_{\operatorname{lca}(s, t)}$ 到根路径上的蓝色点的贡献，容易发现以 $s$ 为根时，其贡献是 $\frac{p_u}{all - sum_{son_u}}$，这里 $son_u$ 表示这条链上 $u$ 的儿子，$all$ 为所有 $p$ 的和。

由于 $son_u$ 是变的，不太好做，考虑重链剖分，那么 $1 \to h$ 的路径被划分成了 $\log$ 条重链，对于每个重链可以维护 $\frac{p_u}{all - sum_{son_u}}$（注意这里的 $son_u$ 表示重儿子），然后跳到下一个链的时候，$son_u$ 是当前链链顶；交换边权时，仍然只会影响 $O(1)$ 个点。

容易发现只需要维护单点加，区间查，使用树状数组来维护即可，时间复杂度为 $O(N \log^2 N)$。

容易优化到 $O(N \log N)$，但是现在能过，不着急。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define lowbit(x) x & (-x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 5e5 + 10, mod = 1e9 + 7;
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
inline int Add(int a, int b){
	return (a + b >= mod) ? (a + b - mod) : (a + b);
}
int n, m, op, k, s, t, ans, cnt, all;
int p[N], x[N], y[N], fa[N], sum[N], lst[N], id[N], Ans[N], dep[N], siz[N], son[N], top[N], dfn[N];
vector<int> E[N];
bool flag[N];
class Seg{
public:
	int a[N];
	inline void update(int k, int x, int v){
		for(int i = x; i <= n; i += lowbit(i))
		  a[i] = Add(a[i], v);
	}
	inline int get(int x){
		int sum = 0;
		for(int i = x; i; i -= lowbit(i))
		  sum = Add(sum, a[i]);
		return sum;
	}
	inline int ask(int k, int l, int r){
		return (get(r) - get(l - 1) + mod) % mod;
	}
}T1, T2;
inline int qpow(int a, int b){
	if(a < 0)
	  a += mod;
	int ans = 1;
	while(b){
		if(b & 1)
		  ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		b >>= 1;
	}
	return ans;
}
inline void add(int u, int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
inline void dfs1(int u, int f){
	siz[u] = 1;
	fa[u] = f;
	for(auto v : E[u]){
		if(v == f)
		  continue;
		dep[v] = dep[u] + 1;
		dfs1(v, u);
		siz[u] += siz[v];
		if(siz[v] > siz[son[u]])
		  son[u] = v;
	}
}
inline void dfs2(int u, int k){
	top[u] = k;
	dfn[u] = ++cnt;
	id[cnt] = u;
	if(!son[u])
	  return ;
	dfs2(son[u], k);
	for(auto v : E[u]){
		if(v == fa[u] || v == son[u])
		  continue;
		dfs2(v, v);
	}
}
inline void dfs3(int u){
	sum[u] = p[u];
	for(auto v : E[u]){
		if(v == fa[u])
		  continue;
		dfs3(v);
		sum[u] = Add(sum[u], sum[v]);
	}
	T1.update(1, dfn[u], Ans[u] = 1ll * p[u] * qpow(sum[u], mod - 2) % mod);
}
inline pair<int, int> query(int u, int v){
	int sum = 0;
	while(top[u] != top[v]){
		if(dep[top[u]] < dep[top[v]])
		  swap(u, v);
		sum = Add(sum, T1.ask(1, dfn[top[u]], dfn[u]));
		u = fa[top[u]];
	}
	if(dep[u] > dep[v])
	  swap(u, v);
	sum = Add(sum, T1.ask(1, dfn[u], dfn[v]));
	return {sum, u};
}
inline int lca(int u, int v){
	while(top[u] != top[v]){
		if(dep[top[u]] < dep[top[v]])
		  swap(u, v);
		u = fa[top[u]];
	}	
	return dep[u] < dep[v] ? u : v;
}
inline int ask(int u, int lst){
	int s = 0;
	while(top[u] != 1){
		s = (s - T1.ask(1, dfn[top[u]], dfn[u]) + mod) % mod;
		s = Add(s, 1ll * p[u] * qpow(all - sum[lst], mod - 2) % mod);
		s = Add(s, T2.ask(1, dfn[top[u]], dfn[u] - 1));
		lst = top[u];
		u = fa[lst];
	}
	s = (s - T1.ask(1, dfn[1], dfn[u]) + mod) % mod;
	s = Add(s, 1ll * p[u] * qpow(all - sum[lst], mod - 2) % mod);
	s = Add(s, T2.ask(1, dfn[1], dfn[u] - 1));
	return s;
}
bool End;
int main(){
	n = read(), m = read();
	for(int i = 1; i <= n; ++i){
		p[i] = read();
		all = (all + p[i]) % mod;
	}
	for(int u, v, i = 1; i < n; ++i){
		x[i] = u = read(), y[i] = v = read();
		add(u, v);
	}
	dfs1(1, 1);
	dfs2(1, 1);
	dfs3(1);
	for(int u = 1; u <= n; ++u)
	  if(son[u])
	    T2.update(1, dfn[u], lst[u] = 1ll * p[u] * qpow(all - sum[son[u]], mod - 2) % mod);
	while(m--){
		op = read();
		if(op == 1){
			k = read();
			if(dep[x[k]] > dep[y[k]])
			  swap(x[k], y[k]);
			int tmp = Ans[y[k]];
			sum[y[k]] = ((sum[y[k]] - p[y[k]] + mod) % mod + p[x[k]]) % mod;
			T1.update(1, dfn[y[k]], ((Ans[y[k]] = 1ll * p[x[k]] * qpow(sum[y[k]], mod - 2) % mod) - tmp + mod) % mod);
			tmp = Ans[x[k]];
			T1.update(1, dfn[x[k]], ((Ans[x[k]] = 1ll * p[y[k]] * qpow(sum[x[k]], mod - 2) % mod) - tmp + mod) % mod);
			if(son[x[k]] == y[k]){
				tmp = lst[x[k]];
				T2.update(1, dfn[x[k]], ((lst[x[k]] = 1ll * p[y[k]] * qpow(all - sum[y[k]], mod - 2) % mod) - tmp + mod) % mod);
			}
			else{
				tmp = lst[x[k]];
				T2.update(1, dfn[x[k]], ((lst[x[k]] = 1ll * p[y[k]] * qpow(all - sum[son[x[k]]], mod - 2) % mod) - tmp + mod) % mod);				
			}
			if(son[y[k]]){
				tmp = lst[y[k]];
				T2.update(1, dfn[y[k]], ((lst[y[k]] = 1ll * p[x[k]] * qpow(all - sum[son[y[k]]], mod - 2) % mod) - tmp + mod) % mod);
			}
			swap(p[x[k]], p[y[k]]);
		}
		else{
			s = read(), t = read();
			ans = T1.ask(1, 1, n);
			auto pa = query(s, t);
			ans = (ans - pa.fi + mod) % mod;
			int tmp = pa.se;
			if(tmp != 1)
			  ans = (ans + ask(fa[tmp], tmp)) % mod;
			write(ans);
			putchar('\n');
		}
	}
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
