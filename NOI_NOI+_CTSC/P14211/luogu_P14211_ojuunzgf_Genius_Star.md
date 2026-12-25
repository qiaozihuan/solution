模拟赛题，场切了。

### 思路：

你发现直接枚举两个路径算交的话需要分讨一堆贡献，完全不太好做也不太好优化。

所以考虑枚举它们的**路径交**，分情况考虑：

#### Case 1：

交是一个祖先后代链。

枚举这个链的底端 $u$，考虑一个路径，$a_i$ 直接往上走直到 $t_i = \operatorname{lca}(a_i, b_i)$ 开始拐弯走 $b_i$；于是相当于选两个从 $u$ 子树出发的路径 $i, j$，它们的公共路径会一直走到 $\max(dep_{t_i}, dep_{t_j})$ 的位置，贡献是 $dep_u - \max(dep_{t_i}, dep_{t_j})$。

于是要 $\max(dep_{t_i}, dep_{t_j})$ 尽可能小，相当于找 $u$ 子树内 $dep_{t_i}$ 前两小的，可以直接 dfs 一遍更新一下就做了。

时间复杂度为 $O(n)$。

#### Case 2：

交是一个拐弯的链 $u \to x \to v$。

分析一下性质，你发现此时两个路径的交拐弯的地方一样，说明它们路径的 $\operatorname{lca}$ 一样，即 $t_i = t_j$。

于是同样枚举这个链的底端 $u$，问题可以转化为选择两个 $u$ 子树内出发的路径 $i, j$，满足 $t_i = t_j$，然后显然那边公共路径的终点是在 $\operatorname{lca}(b_i, b_j)$ 处，此时的贡献是：

$$dep_u + dep_{\operatorname{lca}(b_i, b_j)} - 2dep_{t_i}$$

那如果定了 $t_i$，那么只要求 $\max dep_{\operatorname{lca}(b_i, b_j)}$，即一堆点，求两两 $\operatorname{lca}$ 的深度最大值；这是经典结论，把所有点按 dfn 排序后取相邻两点计算即可覆盖所有最优情况（证明考虑虚树）。

然后考虑 $\operatorname{lca}(a_i, a_j) = u$ 这个条件，即 $a_i$ 和 $a_j$ 是 $u$ 中两个不同儿子子树内的点；于是想到，每次新加一个儿子子树的点，考虑它和前面所有点的最优贡献，造成的贡献是和前面 dfn 序前驱后继。

于是对于每个点 $u$，考虑维护 $S_{u, h}$ 表示 $u$ 子树内 $t_i = h$ 且出去的路径 $i$ 的 $b_i$ 集合（按照 dfn 排序），那么每次就是合并子树所有 $S_{son, h} \to S_{u, h}$，然后算贡献的时候拿 $v \in S_{son, h}$ 去 $S_{u, h}$ 找 dfn 的前驱后继算贡献即可。

直接暴力做是 $O(n^2 \log n)$ 的，考虑启发式合并，每次枚举小的去大的里面找贡献，这样是 $O(n \log^2 n)$ 的。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
const int N = 2e5 + 10, inf = 1e9;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '0')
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
int n, k, cnt, ans, ans1, ans2;
int fa[N], siz[N], dep[N], son[N], top[N], dfn[N], a[N], b[N], t[N];
vector<int> E[N];
inline void dfs1(int u){
	siz[u] = 1;
	for(auto v : E[u]){
		dep[v] = dep[u] + 1;
		dfs1(v);
		siz[u] += siz[v];
		if(siz[v] > siz[son[u]])
		  son[u] = v;
	}
}
inline void dfs2(int u, int k){
	top[u] = k;
	dfn[u] = ++cnt;
	if(!son[u])
	  return ;
	dfs2(son[u], k);
	for(auto v : E[u]){
		if(v == son[u])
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
vector<int> V[N];
int dp[N][2], f[N][2];
inline void ins(int u, int w, int id){
	if(w <= dp[u][0]){
		dp[u][1] = dp[u][0], f[u][1] = f[u][0];
		dp[u][0] = w, f[u][0] = id;
	}
	else if(w < dp[u][1])
	  dp[u][1] = w, f[u][1] = id;
}
inline void getdp(int u){
	dp[u][0] = dp[u][1] = inf;
	for(auto i : V[u])
	  ins(u, dep[t[i]], i);
	for(auto v : E[u]){
		getdp(v);
		ins(u, dp[v][0], f[v][0]);
		ins(u, dp[v][1], f[v][1]);
	}
	int w = dep[u] - dp[u][1];
	if(w > ans){
		ans = w;
		ans1 = f[u][0], ans2 = f[u][1];
	}
}
struct Node{
	int u, id;
	inline bool operator<(const Node&rhs)const{
		if(u ^ rhs.u)
		  return dfn[u] < dfn[rhs.u];
		return id < rhs.id;
	}
};
map<int, set<Node>> mp[N];
inline void solve(int u){
	int mx = -inf, a1 = 0, a2 = 0;
	for(auto i : V[u]){
//		cout << u << ' ' << i << ' ' << t[i] << '\n';
		if(t[i] != u)
		  mp[u][t[i]].insert({u ^ a[i] ^ b[i], i});		
	}
	for(auto t : mp[u]){
		int siz = t.se.size();
//		cout << u << ' ' << t.fi << ' ' << siz << '\n';
		if(siz <= 1)
		  continue;
		int lca = t.fi, now = 0, id1 = 0, id2 = 0;
		auto it = t.se.begin();
		auto pre = *(it++);
		for(; it != t.se.end(); ++it){
			auto i = (*it);
			int w = dep[LCA(i.u, pre.u)];
			if(w >= now){
				now = w;
				id1 = i.id, id2 = pre.id;
			}
			pre = i;
		}
		now -= 2 * dep[lca];
		if(now > mx && id1){
			mx = now;
			a1 = id1, a2 = id2;
		}
	}
	for(auto v : E[u]){
		solve(v);
		mp[v][u].clear();
		if(mp[u].size() < mp[v].size())
		  swap(mp[u], mp[v]);
		for(auto &t : mp[v]){
			int lca = t.fi, now = 0, id1 = 0, id2 = 0;
			if(mp[u][lca].size() < t.se.size())
			  swap(mp[u][lca], t.se);
			auto X = &mp[u][lca];
			for(auto i : t.se){
				auto it = X->lower_bound(i);
				if(it != X->end()){
					int x = i.u, y = (*it).u;
					int w = dep[LCA(x, y)];
					if(w >= now){
						now = w;
						id1 = i.id, id2 = (*it).id;
					}
				}
				if(it != X->begin()){
					--it;
					int x = i.u, y = (*it).u;
					int w = dep[LCA(x, y)];
					if(w >= now){
						now = w;
						id1 = i.id, id2 = (*it).id;
					}					
				}
			}
			now -= 2 * dep[lca];
			if(now > mx && id1){
				mx = now;
				a1 = id1, a2 = id2;
			}			
		}
		for(auto t : mp[v]){
			int lca = t.fi;
			for(auto i : t.se)
			  mp[u][lca].insert(i);
		}
		mp[v].clear();
	}
	if(mx + dep[u] > ans){
//		cerr << "Yes\n";
		ans = mx + dep[u];
		ans1 = a1, ans2 = a2;
	}
}
int main(){
//	freopen("tao_sample9.in", "r", stdin);
//	freopen("tao_sample12.ans", "w", stdout);
	// freopen("tao.in", "r", stdin);
	// freopen("tao.out", "w", stdout);
	n = read(), k = read();
	for(int i = 2; i <= n; ++i){
		fa[i] = read();
		E[fa[i]].push_back(i);
	}
	dfs1(1);
	dfs2(1, 1);
	for(int i = 1; i <= k; ++i){
		a[i] = read(), b[i] = read();
		if(dep[a[i]] < dep[b[i]])
		  swap(a[i], b[i]);
		t[i] = LCA(a[i], b[i]);
		if(t[i] == b[i])
		  V[a[i]].push_back(i);
		else
		  V[a[i]].push_back(i), V[b[i]].push_back(i);
	}
	ans1 = 1, ans2 = 2;
	getdp(1);
	solve(1);
	if(ans1 > ans2)
	  swap(ans1, ans2);
	write(ans);
	putchar('\n');
	write(ans1);
	putchar(' ');
	write(ans2);
	return 0;
}
// only 5, 7, 9 are Case 2
```
