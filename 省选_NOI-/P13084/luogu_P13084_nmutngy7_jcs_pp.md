不会带修莫队，所以提供一种无脑做法。

我们先考虑暴力怎么写：直接暴搜，走可以打过的格子，记录宝可梦种类数。相当于找到可以打过的格子组成的连通块中的宝可梦种类数。

看到没有，修改，移动带限制，这天然适合用 Kruskal 重构树解决。要知道，Kruskal 重构树是一个解决**无向图瓶颈路问题**的强有力工具。

然后我们发现，要查询的连通块的格子就变成了一堆 dfs 序紧挨着的树上节点。问题就转化成了一个区间求颜色数问题。至于怎么维护，有许多种方法，以下列出几种。

1. 带修莫队模板。
2. 一个时间复杂度更优的算法。对于一个叶子节点，将它到根的路径的权值加一，代表其子树内多了一种颜色。对于与其颜色相同的元素，将其最近公共祖先的权值减一，去重，若有多个元素相同，在更新一元素时，将其与其他所有的元素的最近公共祖先权值减一即可。用树上差分实现，树状数组维护即可。
3. 另一种做法：设置一个 $pre_i$ 为第 $i$ 个元素往前找第一个与其颜色相同的位置，所求的就是此区间 $[l, r]$ 内满足 $pre_i < l (l ≤ i ≤ r)$ 的 $i$ 的个数。用什么维护都可以。看题解中没有用分块维护的，这里给出一种用分块维护的无脑做法。设 $N = RC$，时间复杂度 $O(n \sqrt{N} \log{\sqrt{N}})$。

#### Code：
```cpp
#include <bits/stdc++.h>
using namespace std;

#define rep(i, a, b) for(int i = (a); i <= (b); ++i)
#define repb(i, a, b) for(int i = (a); i >= (b); --i)

const int N = 5e4 + 5;
const int INf = 1e9 + 7;
const int SQRT = 355;
int n, m, q;
int l[N];
int p[N];

int to_int(int x, int y){
	return (x - 1) * m + y;
}

struct Edge{
	int u, v, w;
};
vector<Edge> E;

struct edge{
	int u, v, nxt;
}e[N + N];
int h[N + N], idx;
void add_edge(int u, int v){
	e[++idx] = edge{u, v, h[u]}, h[u] = idx;
}
int lim[N + N];

int f[N + N];
int find(int x){return f[x] == x ? x : f[x] = find(f[x]);}

int cnt;
void Kruskal(){
	sort(E.begin(), E.end(), [](Edge a, Edge b){
		return a.w < b.w;
	});
	rep(i, 1, n * m) f[i] = i;
	cnt = n * m; 
	for(auto i : E){
		int fu = find(i.u), fv = find(i.v);
		if(fu == fv) continue;
		cnt++;
		f[cnt] = cnt;
		lim[cnt] = i.w;
		f[fu] = cnt;
		f[fv] = cnt;
		add_edge(cnt, fu);
		add_edge(cnt, fv);
	}
}

int dfn[N + N], idn, in[N + N], End[N + N], dy[N + N], idy, to[N + N];
int fa[N + N][20];
void dfs(int u, int f){
	fa[u][0] = f;
	if(u <= n * m) dy[u] = ++idy, to[idy] = u;
	else dy[u] = INf;
	dfn[++idn] = u, in[u] = idn;
	for(int id = h[u]; id; id = e[id].nxt){
		int v = e[id].v;
		if(v == f) continue;
		dfs(v, u);
		if(u > n * m) dy[u] = min(dy[u], dy[v]);
	}
	End[u] = idn;
}

void init(){
	rep(j, 1, 18){
		rep(i, 1, cnt) fa[i][j] = fa[fa[i][j - 1]][j - 1];
	}
	lim[0] = INf;
}

int find_fa(int u, int mx){
	repb(j, 18, 0){
		if(lim[fa[u][j]] <= mx) u = fa[u][j];
	}
	return u;
}

int pre[N];
set<int> pk[N];

struct Block{
	int l[SQRT], r[SQRT];
	vector<int> ord[SQRT];
	int len, cnt;
	void build(){
		len = sqrt(n * m);
		cnt = (n * m - 1) / len + 1;
		rep(i, 1, cnt){
			l[i] = (i - 1) * len + 1;
			r[i] = min(n * m, len * i);
			rep(j, l[i], r[i]){
				ord[i].emplace_back(pre[j]);
			}
			sort(ord[i].begin(), ord[i].end());
		}
	}
	void mdf(int p){
		int pos = (p - 1) / len + 1;
		rep(j, l[pos], r[pos]){
			ord[pos][j - l[pos]] = pre[j];
		}
		sort(ord[pos].begin(), ord[pos].end());
	}
	int qry(int L, int R, int x){
		int bl = (L - 1) / len + 1;
		int br = (R - 1) / len + 1;
		int ans = 0;
		rep(i, bl, br){
			if(L <= l[i] && r[i] <= R){
				int pos = upper_bound(ord[i].begin(), ord[i].end(), x) - ord[i].begin() - 1 + 1;
				ans += pos;
			}
			else{
				int tl = max(L, l[i]);
				int tr = min(R, r[i]);
				rep(j, tl, tr){
					ans += pre[j] <= x;
				}
			}
		}
		return ans;
	}
}B;

int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	
	cin >> n >> m >> q;
	rep(i, 1, n) rep(j, 1, m) cin >> l[to_int(i, j)];
	rep(i, 1, n) rep(j, 1, m) cin >> p[to_int(i, j)];
	
	rep(i, 1, n){
		rep(j, 1, m){
			if(i < n){
				E.emplace_back(Edge{to_int(i, j), to_int(i + 1, j), max(l[to_int(i, j)], l[to_int(i + 1, j)])});
				E.emplace_back(Edge{to_int(i + 1, j), to_int(i, j), max(l[to_int(i, j)], l[to_int(i + 1, j)])});
			}
			if(j < m){
				E.emplace_back(Edge{to_int(i, j), to_int(i, j + 1), max(l[to_int(i, j)], l[to_int(i, j + 1)])});
				E.emplace_back(Edge{to_int(i, j + 1), to_int(i, j), max(l[to_int(i, j)], l[to_int(i, j + 1)])});
			}
		}
	}
	
	Kruskal();
	dfs(cnt, 0);
	init();
	rep(i, 1, n * m){
		int P = p[to[i]];
		if(!pk[P].empty()){
			auto it = pk[P].end();
			it--;
			pre[i] = *it;
		}
		else pre[i] = 0;
		pk[P].insert(i);
	}
	B.build();
	
	while(q--){
		int op, x, y, z;
		cin >> op >> y >> x >> z;
		int id = to_int(x, y);
		if(op == 1){
			auto it = pk[p[id]].find(dy[id]);
			pk[p[id]].erase(it);
			it = pk[p[id]].upper_bound(dy[id]);
			if(it != pk[p[id]].end()){
				pre[*it] = pre[dy[id]];
				B.mdf(*it);
			}
			p[id] = z;
			it = pk[z].upper_bound(dy[id]);
			if(it != pk[z].begin()){
				--it;
				pre[dy[id]] = *it;
			}
			else pre[dy[id]] = 0;
			B.mdf(dy[id]);
			it = pk[z].upper_bound(dy[id]);
			if(it != pk[z].end()){
				pre[*it] = dy[id];
				B.mdf(*it);
			}
			pk[z].insert(dy[id]);
		}
		else{
			int i = find_fa(id, z);
			if(z < l[id]) cout << 0 << '\n';
			else cout << B.qry(dy[i], dy[dfn[End[i]]], dy[dfn[in[i]]] - 1) << '\n';
		}
	}
	
	return 0;
}
```
