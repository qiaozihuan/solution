唐题，场切了。

### 思路：

显然比较的是两个序列是否相等，即：

$$[cnt_1, \cdots, cnt_k] = [cnt'_1, \cdots, cnt'_k]$$

于是显然考虑哈希，这里直接和哈希就是对的，即对于每个颜色随机赋一个权值，然后比较时考虑比较 $1 \sim k$ 的这些颜色的权值之和，相同的话那么序列就相同。

注意到一个路径 $u \to v$ 的颜色计划和 可以表示为 $S_u + S_v - S_{\operatorname{lca}(u, v)} - S_{fa_{\operatorname{lca}}}$，其中 $S_i$ 表示 $1 \to i$ 的颜色集合。

于是考虑用主席树维护 $S_i$，每次从父亲继承即可；然后对于询问 $u_1, v_1, u_2, v_2$，把它们 $\operatorname{lca}$ 以及父亲拉出来，在主席树上对这八个点一起二分即可。

时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first

#define se second

using namespace std;
typedef long long ll;
const int N = 2e5 + 10, mod = 1e9 + 7;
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
int f[N];
mt19937 R(time(0));
inline void init(){
	for(int i = 0; i < N; ++i)
	  f[i] = R() % mod;
}
int n, q, cnt;
int fa[N], dep[N], top[N], siz[N], son[N];
vector<int> E[N];
inline void add(int u, int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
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
int idx;
int col[N], rt[N];
struct Node{
	int lson, rson;
	ll sum;
}X[N << 5];
inline void update(int &k, int l, int r, int i, int v){
	X[++idx] = X[k];
	k = idx;
	X[k].sum += v;
	if(l == i && i == r)
	  return ;
	int mid = (l + r) >> 1;
	if(i <= mid)
	  update(X[k].lson, l, mid, i, v);
	else
	  update(X[k].rson, mid + 1, r, i, v);
}
inline void dfs3(int u){
	rt[u] = rt[fa[u]];
	update(rt[u], 1, n,	col[u], f[col[u]]);
	for(auto v : E[u]){
		if(v == fa[u])
		  continue;
		dfs3(v);
	}
}
struct node{
	int k1, k2, k3, k4;
	inline ll get(){
		return X[k1].sum + X[k2].sum - X[k3].sum - X[k4].sum;
	}
	inline node goleft(){
		return {X[k1].lson, X[k2].lson, X[k3].lson, X[k4].lson};
	}
	inline node goright(){
		return {X[k1].rson, X[k2].rson, X[k3].rson, X[k4].rson};
	}
};
inline int ask(node A, node B, int l, int r){
//	cerr << A.k1 << ' ' << l << ' ' << r << '\n';
	if(l == r){
//		cerr << l << ' ' << A.k1 << ' ' << X[A.k1].sum << ' ' << X[A.k2].sum << '\n';
		if(A.get() == B.get())
		  return l;
		return l - 1;
	}
	int mid = (l + r) >> 1;
	auto LA = A.goleft(), LB = B.goleft();
	if(LA.get() == LB.get())
	  return ask(A.goright(), B.goright(), mid + 1, r);
	else
	  return ask(LA, LB, l, mid);
}
int main(){
	//freopen("path.in", "r", stdin);
	//freopen("path.out", "w", stdout);
	init();
	n = read();
	for(int u, v, i = 1; i < n; ++i){
		u = read(), v = read();
		add(u, v);
	}
	for(int i = 1; i <= n; ++i)
	  col[i] = read();
	dfs1(1, 1);
	dfs2(1, 1);
	dfs3(1);
	q = read();
	while(q--){
		int u1 = read(), v1 = read(), u2 = read(), v2 = read();
		int k1 = LCA(u1, v1), k2 = LCA(u2, v2);
//		cerr << k1 << ' ' << k2 << '\n';
		node A = {rt[u1], rt[v1], rt[k1], rt[fa[k1]]}, B = {rt[u2], rt[v2], rt[k2], rt[fa[k2]]};
		write(ask(A, B, 1, n));
		putchar('\n');
	}
	return 0;
}
```
