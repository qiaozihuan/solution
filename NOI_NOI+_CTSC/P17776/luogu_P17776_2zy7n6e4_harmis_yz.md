## 分析

给每张图跑并查集。相当于点 $1\sim n$ 在图 $G_{1\sim m}$ 中都有一个颜色 $col_{i,j}$，$A(i,x,y)=[col_{x,i}=col_{y,i}]$。

考虑暴力 dsu on tree，那么现在相当于给定集合 $A,B$，维护 $\sum\limits_{x\in A}^{}\sum\limits_{y\in B}^{}v(x,y)$。
$$
\sum\limits_{x\in A}^{}\sum\limits_{y\in B}^{}v(x,y)\\
=\sum\limits_{i=0}^{m}g(i)\sum\limits_{x\in A}^{}\sum\limits_{y\in B}^{}[f(x,y)=i]\\
=\sum\limits_{i=0}^{m}g(i)\times h(i)
$$
考虑到 $g(x)$ 是一个二次函数，不难想到把限制简化。具体的，有：
$$
F(0) = \sum\limits_{x\in A}^{}\sum\limits_{y\in B}^{}1 =\sum\limits_{i=0}^{m}\binom{i}{0}h(i)\\
F(1) = \sum\limits_{x\in A}^{}\sum\limits_{y\in B}^{}\sum\limits_{i=1}^{m}[col_{x,i}=col_{y,i}]=\sum\limits_{i=0}^{m}\binom{i}{1}h(i)\\
F(2) = \sum\limits_{x\in A}^{}\sum\limits_{y\in B}^{}\sum\limits_{i=1}^{m}\sum\limits_{j=i+1}^{m}[col_{x,i}=col_{y,i}\land col_{x,j}=col_{y,j}]=\sum\limits_{i=0}^{m}\binom{i}{2}h(i)
$$
而：
$$
g(x) \\
= Ax^2+Bx+C \\
= A(2\binom{x}{2}+\binom{x}{1})+B\binom{x}{1}+C\binom{x}{0}\\
=(2A)\binom{x}{2} + (A+B)\binom{x}{1} + (C)\binom{x}{0}
$$
所以：
$$
\sum\limits_{i=0}^{m}g(i)\times h(i)\\
=(2A)\sum\limits_{i=0}^{m}\binom{i}{2}h(i) + (A+B)\sum\limits_{i=0}^{m}\binom{i}{1}h(i) + (C)\sum\limits_{i=0}^{m}\binom{i}{0}h(i)\\
=(2A)F(2) + (A+B)F(1) + (C)F(0)
$$
问题降至二维。

对于 $F(0)$，可以 $O(1)$ 计算。

对于 $F(1)$，加入 $B$ 一个点 $x$ 时可以通过维护桶得到 $A$ 中满足 $col_{y,i}=col_{x,i}$ 的数量。

对于 $F(2)$，同样用桶维护。空间是 $O(nm^2)$ 的。

整体复杂度为 $O(nm^2\log n)$。

注意到我们还有一个暴力做法，枚举 $x,y$ 然后在 $O(m)$ 的复杂度得到 $v(x,y)$，再直接贡献给 $\text{LCA}(x,y)$。这个是 $O(n^2m)$ 的。

平衡一下复杂度大约是 $O(V^{\frac{11}{7}})$，其中 $V = 1.5\times 10^5$。即当 $m\le n^{\frac{3}{4}}$ 时用 dsu on tree，$m>n^{\frac{3}{4}}$ 时暴力。

## 代码

```cpp
const int N = 1e5 + 10, mod = 998244353;
int n, m, A, B, C;
vector<int> col[N];
vector<int> e[N];

il void add(int &x, int y){ x = (x + y) % mod; }
il void mul(int &x, int y){ x = x * y % mod; }
il int find(int i, int u){
	if(col[i][u] == u) return u;
	return col[i][u] = find(i, col[i][u]);
}

struct Work1{
	int ans = 1;
	int siz[N];
	int dfn[N], id[N], cnt;

	il int g(int x){ return (A * x % mod * x + B * x + C) % mod; }
	il void dfs(int u, int fa){
		siz[u] = 1;
		dfn[u] = ++cnt, id[cnt] = u;
		int sum = g(m);
		for(auto v: e[u]) if(v != fa){
			dfs(v, u);
			U(i, dfn[u], dfn[u] + siz[u] - 1)
			U(j, dfn[v], dfn[v] + siz[v] - 1){
				int x = id[i], y = id[j];
				int f = 0;
				U(c, 1, m) f += (col[c][x] == col[c][y]);
				add(sum, 2 * g(f));
			}
			siz[u] += siz[v];
		}
		mul(ans, sum);
		return ;
	}
	il void work(){
		dfs(1, 0);
		cout << ans << "\n";
		return ;
	}
} W1;

struct Work2{
	int ans = 1;
	int b[N];
	int siz[N], mson[N];
	int dfn[N], id[N], cnt;
	int Cnt0;
	vector<int> Cnt1[N];
	vector<int> Cnt2[100][100];
	vector<int> Id[100][100];

	il void dfs1(int u, int fa){
		siz[u] = 1;
		dfn[u] = ++cnt, id[cnt] = u;
		for(auto v: e[u]) if(v != fa){
			dfs1(v, u);
			siz[u] += siz[v];
			if(siz[v] > siz[mson[u]]) mson[u] = v;
		}
		return ;
	}
	il void Q(int u, int &f0, int &f1, int &f2){
		f0 += Cnt0 * 2;
		U(c, 1, m) f1 += Cnt1[c][col[c][u]] * 2;
		U(c, 1, m) U(d, c + 1, m) f2 += Cnt2[c][d][Id[c][d][u]] * 2;
		return ;		
	}
	il void M(int u, int v){
		Cnt0 += v;
		U(c, 1, m) Cnt1[c][col[c][u]] += v;
		U(c, 1, m) U(d, c + 1, m) Cnt2[c][d][Id[c][d][u]] += v;
		return ;
	}
	il void dfs2(int u, int fa, bool flg){
		for(auto v: e[u]) if(v != fa && v != mson[u]){
			dfs2(v, u, 1);
		}
		if(mson[u]) dfs2(mson[u], u, 0);
		int f0 = 1, f1 = m, f2 = m * (m - 1) / 2;
		Q(u, f0, f1, f2); 
		M(u, 1);
		for(auto v: e[u]) if(v != fa && v != mson[u]){
			U(i, dfn[v], dfn[v] + siz[v] - 1){
				Q(id[i], f0, f1, f2);
			}
			U(i, dfn[v], dfn[v] + siz[v] - 1){
				M(id[i], 1);
			}
		}
		f1 %= mod, f0 %= mod, f2 %= mod;
		int sum = (A * f2 + B * f1 + C * f0) % mod;
		mul(ans, sum);
		if(flg == 1){
			U(i, dfn[u], dfn[u] + siz[u] - 1){
				M(id[i], -1);
			}
		}
		return ;
	}
	il void work(){
		U(i, 1, m) Cnt1[i].resize(n + 5);
		U(i, 1, m) U(j, i + 1, m){
			Cnt2[i][j].resize(n + 5);
			Id[i][j].resize(n + 5);
		}
		U(i, 1, m) U(j, i + 1, m){
			int len = n;
			U(x, 1, n) b[x] = (col[i][x] * (n + 5) + col[j][x]);
			sort(b + 1, b + len + 1), len = unique(b + 1, b + len + 1) - (b + 1);
			U(x, 1, n) Id[i][j][x] = lower_bound(b + 1, b + len + 1, (col[i][x] * (n + 5) + col[j][x])) - b;
		}
		B = (A + B) % mod, A = (2 * A) % mod;
		dfs1(1, 0), dfs2(1, 0, 0);
		cout << ans << "\n";
		return ;
	}
} W2;

il void solve(){ 
	n = rd, m = rd, A = (rd % mod + mod) % mod, B = (rd % mod + mod) % mod, C = (rd % mod + mod) % mod;
	U(i, 1, m){
		col[i].resize(n + 5);
		U(x, 1, n) col[i][x] = x;
		int k = rd;
		while(k --){
			int u = rd, v = rd;
			col[i][find(i, u)] = find(i, v);
		}
		U(x, 1, n) col[i][x] = find(i, x);
	}
	UU(i, 1, n){
		int u = rd, v = rd;
		e[u].emplace_back(v),
		e[v].emplace_back(u);
	}
	int v1 = n * n * m;
	int v2 = n * m * m * (log2(n) + 0.5) * 10;
	if(v1 < v2) W1.work();
	else W2.work();
	return ;
}
```
