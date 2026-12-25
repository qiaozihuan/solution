奶龙题。

### 思路：

首先求出两棵树的 $dfn$ 序。

那么首先一个操作可以树剖拆成 $\log n$ 个区间。

令 $p_i = dfn2_{id_i}$，现在需要支持 $n \log n$ 次操作：

- 区间 $a_{p_i} \gets a_{p_i} + v$。

- 查询区间和。

一眼考虑对两个序列分别分块，依次考虑贡献：

- 整块 - 整块：可以预处理 $cnt_{i, j}$ 表示第 $i$ 个块给 $p$ 序列中前 $j$ 个块的贡献系数；枚举左边的整块，那么会增加 $tag_i (cnt_{i, r} - cnt_{i, l - 1})$ 的贡献。

- 散块/整块 - 散块：枚举右边的散块，因为 $p$ 是排列，所以容易通过 $tag$ 知道操作给它加的贡献。

- 散块 - 整块：枚举左边的散块，给右边的整块打 $tag$。

时间复杂度是 $O(n \log n \sqrt n)$，空间复杂度是 $O(n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define mkp(x, y) make_pair(x, y)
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
const int N = 2e5 + 10, B = sqrt(N) + 10;
inline ull read(){
	ull x = 0, f = 1;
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
inline void write(ull x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
		write(x / 10);
	putchar(x % 10 + '0');
}
int n, m, t, k, cnt;
ull a[N], s[N];
int p[N], q[N], L[B], R[B], A[N];
ull X[N], tag1[B], tag2[B];
int Cnt[B][B];
int dep[2][N], siz[2][N], son[2][N], fa[2][N], top[2][N], dfn[2][N], id[2][N];
vector<int> T[2][N];
inline void add(bool f, int u, int v){
	T[f][u].push_back(v);
	T[f][v].push_back(u);
}
inline void dfs1(bool f, int u, int faa){
	siz[f][u] = 1;
	for(auto v : T[f][u]){
		if(v == faa)
		  continue;
		fa[f][v] = u;
		dep[f][v] = dep[f][u] + 1;
		dfs1(f, v, u);
		siz[f][u] += siz[f][v];
		if(siz[f][v] > siz[f][son[f][u]])
		  son[f][u] = v;
	}
}
inline void dfs2(bool f, int u, int k){
	dfn[f][u] = ++cnt;
	id[f][cnt] = u;
	top[f][u] = k;
	if(!son[f][u])
	  return ;
	dfs2(f, son[f][u], k);
	for(auto v : T[f][u]){
		if(v == fa[f][u] || v == son[f][u])
		  continue;
		dfs2(f, v, v);
	}
}
inline vector<pair<int, int>> getpath(bool f, int u, int v){
	vector<pair<int, int>> V;
	while(top[f][u] != top[f][v]){
		if(dep[f][top[f][u]] < dep[f][top[f][v]])
		  swap(u, v);
//		cerr << dfn[f][top[f][u]] << dfn[f][u] << '\n';
		V.push_back({dfn[f][top[f][u]], dfn[f][u]});
		u = fa[f][top[f][u]];
	}
	if(dep[f][u] > dep[f][v])
	  swap(u, v);
	V.push_back({dfn[f][u], dfn[f][v]});
	return V;
}
inline void upd(int l, int r, ull v){
//	cerr << "upd: " << l << ' ' << r << ' ' << v << '\n';
	int x = A[l], y = A[r];
	if(x == y){
		for(int i = l; i <= r; ++i)
		  X[i] += v, tag2[A[p[i]]] += v;
	}
	else{
		for(int i = l; i <= R[x]; ++i)
		  X[i] += v, tag2[A[p[i]]] += v;
		for(int i = L[y]; i <= r; ++i)
		  X[i] += v, tag2[A[p[i]]] += v;
		for(int i = x + 1; i <= y - 1; ++i)
		  tag1[i] += v;
	}
}
inline ull ask(int l, int r){
//	cerr << "ask: " << l << ' ' << r << '\n';
	ull sum = 0;
	int x = A[l], y = A[r];
	if(x == y){
		for(int i = l; i <= r; ++i)
		  sum += X[q[i]] + tag1[A[q[i]]];
	}
	else{
		for(int i = l; i <= R[x]; ++i)
		  sum += X[q[i]] + tag1[A[q[i]]];
		for(int i = L[y]; i <= r; ++i)
		  sum += X[q[i]] + tag1[A[q[i]]];
		for(int i = 1; i <= k; ++i){
			if(x + 1 <= i && i <= y - 1)
			  sum += tag2[i];
			sum += tag1[i] * (Cnt[i][y - 1] - Cnt[i][x]);
		}
	}
	return sum;
}
int main(){
	n = read(), m = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	for(int u, v, i = 1; i < n; ++i){
		u = read(), v = read();
		add(0, u, v);
	}
	for(int u, v, i = 1; i < n; ++i){
		u = read(), v = read();
		add(1, u, v);
	}
	dfs1(0, 1, 1);
	dfs2(0, 1, 1);
	cnt = 0;
	dfs1(1, 1, 1);
	dfs2(1, 1, 1);
//	cerr << "P: ";
	for(int i = 1; i <= n; ++i){
		p[i] = dfn[1][id[0][i]];
		s[p[i]] = a[id[0][i]];
		q[p[i]] = i;
//		cerr << p[i] << ' ';
	}
//	cerr << '\n';
//	cerr << "S: ";
//	for(int i = 1; i <= n; ++i)
//	  cerr << s[i] << ' ';
//	cerr << '\n';
	t = sqrt(n), k = (n + t - 1) / t;
	for(int i = 1; i <= n; ++i){
		A[i] = (i - 1) / t + 1;
		s[i] += s[i - 1];
	}
	for(int i = 1; i <= k; ++i){
		L[i] = R[i - 1] + 1;
		R[i] = i * t;
	}
	R[k] = n;
	for(int i = 1; i <= k; ++i){
		for(int j = 1; j <= k; ++j){
			int num = 0;
			for(int x = L[i]; x <= R[i]; ++x)
			  num += (L[j] <= p[x] && p[x] <= R[j]);
			Cnt[i][j] = Cnt[i][j - 1] + num;
		}
	}
	while(m--){
		int u = read(), v = read();
		ull w = read();
		auto V = getpath(0, u, v);
		for(auto t : V)
		  upd(t.fi, t.se, w);
		ull ans = 0;
		V = getpath(1, u, v);
		for(auto t : V){
			ans += ask(t.fi, t.se);
			ans += s[t.se] - s[t.fi - 1];
		}
		write(ans);
		putchar('\n');
	}
	return 0;
}
```
