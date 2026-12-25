# [P5558 心上秋](https://www.luogu.com.cn/problem/P5558)
## 题意
给定一颗 $n$ 个点的有编号带边权树，$m$ 次询问，每次给出 $u,v$，求出从 $u$ 到 $v$ 的路径上边权序列的最长不下降子序列长度。
##### 数据范围：$1 \le n \le 30000,1 \le m \le 300000,1 \le w \le 5$。  
其中 $w$ 为边权。
## 解法
先不考虑树上路径的限制，先处理序列上的问题。  
询问就是区间最长不下降子序列长度（需要注意方向）。  

直接做 DP 求解的话显然不太可做，但是注意到值域很小，只有 $[1,5]$，所以考虑从值域角度设计 DP。  

令 $f_{i,v}$ 为前 $i$ 个数的子序列上选择的子序列，最后一个位置的值为 $v$ 时的最长不下降子序列长度。  

在考虑转移，有加入边 $(i-1,i)$ 和不加入的情况。  
如果不加入，那么答案不变，有 $f_{i,v}=f_{i-1,v}$。  
如果加入，那么需要从 $f_{i-1,x}$ 转移，其中 $x \in [1,v]$。有 $f_{i,v}=\max f_{i-1,x}+1$。  

发现转移相当于一次 max-plus 的矩阵乘法。  

接下来求出每一个 $v$ 对应的转移矩阵 $F_v$。

$\begin{aligned}
F_1=\begin{bmatrix}1&-\infty&-\infty&-\infty&-\infty\\-\infty&0&-\infty&-\infty&-\infty\\-\infty&-\infty&0&-\infty&-\infty\\-\infty&-\infty&-\infty&0&-\infty\\-\infty&-\infty&-\infty&-\infty&0\end{bmatrix}\\
F_2=\begin{bmatrix}0&1&-\infty&-\infty&-\infty\\-\infty&1&-\infty&-\infty&-\infty\\-\infty&-\infty&0&-\infty&-\infty\\
-\infty&-\infty&-\infty&0&-\infty\\
-\infty&-\infty&-\infty&-\infty&0\end{bmatrix}\\
F_3=\begin{bmatrix}0&-\infty&1&-\infty&-\infty\\-\infty&0&1&-\infty&-\infty\\-\infty&-\infty&1&-\infty&-\infty\\
-\infty&-\infty&-\infty&0&-\infty\\
-\infty&-\infty&-\infty&-\infty&0\end{bmatrix}\\
F_4=\begin{bmatrix}0&-\infty&-\infty&1&-\infty\\-\infty&0&-\infty&1&-\infty\\-\infty&-\infty&0&1&-\infty\\-\infty&-\infty&-\infty&1&-\infty\\-\infty&-\infty&-\infty&-\infty&0\end{bmatrix}\\
F_5=\begin{bmatrix}0&-\infty&-\infty&-\infty&1\\-\infty&0&-\infty&-\infty&1\\-\infty&-\infty&0&-\infty&1\\-\infty&-\infty&-\infty&0&1\\-\infty&-\infty&-\infty&-\infty&1\end{bmatrix}\\
\end{aligned}$

初始状态为 $M=\begin{bmatrix}0&-\infty&-\infty&-\infty&-\infty\end{bmatrix}$。  

对于每一次询问，直接让 $M$ 从 $u$ 到 $v$ 依次与转移矩阵相乘即可，最后取 $M$ 中元素的最大值作为答案。  

显然可以使用 DS 完成区间顺序积与逆序积的维护。  

至此，已经完成了序列上的问题。

把树上的问题转成序列上的问题，常用方法有两种。  

第一种是树剖，用一个小常数 $O(\log n)$ 系数转到序列上。  
加上一个 DS 维护区间积，例如线段树，一次询问就是 $O(a^3\log^2n)$ 的。  
好处是可以带修，但是这题用不到。

由于不带修，考虑第二种方法：倍增。  
使用边转点把边权转到深度大的点上，然后就变成了点权积。

只需要将总转移矩阵分为 $[u,\operatorname{lca}(u,v))$ 和 $(\operatorname{lca}(u,v),v]$ 两段的点权积即可。

和倍增求 LCA 的方法很像，维护点 $p$ 到其 $2^k$ 级祖先路径上的矩阵顺序积 $mul_{p,k,0}$ 和逆序积 $mul_{p,k,1}$ 即可（这里的顺序指的是从 $p$ 走到祖先经过的边的顺序，逆序则相反。并且路径上的矩阵不包含 $2^k$ 级祖先的转移矩阵）。  
查询的时候一边跳一边乘上 $mul_{p,k,x}$ 即可。

需要注意顺序，$u$ 往上跳时需要乘 $mul_{p,k,0}$，$v$ 向上跳时需要乘 $mul_{p,k,1}$。  
最后将 $M$ 和两个矩阵依次相乘，取所得矩阵中元素最大值即为答案。

单次询问的复杂度为 $O(a^3\log n)$。

代码中 `mul1[p][k]` 是从 $2^k$ 级祖先到 $p$ 路径上的矩阵依次相乘的积，`mul2[p][k]` 是 $p$ 到 $2^k$ 级祖先路径上的矩阵依次相乘的积。

### 复杂度分析
时间：倍增预处理 $O(a^3n\log n)$，查询单次 $O(a^3\log n)$，总复杂度 $O(a^3(n+m)\log n)$。

空间：需要存储倍增的祖先和矩阵积，复杂度为 $O(a^2n\log n+m)$。

其中 $a$ 为矩阵边长，值为 $5$。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 30005, INF = 0x3f3f3f3f;
int n, m;
int head[N], nxt[N << 1], to[N << 1], wt[N << 1], cnte;
inline void addedge(int u, int v, int w){
	nxt[++cnte] = head[u];
	head[u] = cnte;
	to[cnte] = v;
	wt[cnte] = w;
}
struct mat {
	int a[5][5];
};
const mat I = {{{0,-INF,-INF,-INF,-INF}, {-INF, 0,-INF,-INF,-INF}, {-INF,-INF, 0,-INF,-INF}, {-INF,-INF,-INF, 0,-INF}, {-INF,-INF,-INF,-INF, 0}}},
E = {{{-INF,-INF,-INF,-INF,-INF}, {-INF,-INF,-INF,-INF,-INF}, {-INF,-INF,-INF,-INF,-INF}, {-INF,-INF,-INF,-INF,-INF}, {-INF,-INF,-INF,-INF,-INF}}};
mat operator * (const mat & x, const mat & y){
	mat res = E;
	rep(i, 0, 4) rep(k, 0, 4){
		int v = x.a[i][k];
		if (v !=-INF) rep(j, 0, 4) res.a[i][j] = max(res.a[i][j], x.a[i][k] + y.a[k][j]);
	}
	return res;
}
const mat F[6] = {
	E, {
		{{1,-INF,-INF,-INF,-INF},
			{-INF, 0,-INF,-INF,-INF},
			{-INF,-INF, 0,-INF,-INF},
			{-INF,-INF,-INF, 0,-INF},
			{-INF,-INF,-INF,-INF, 0}
		}
	}
	, {
		{{0, 1,-INF,-INF,-INF},
			{-INF, 1,-INF,-INF,-INF},
			{-INF,-INF, 0,-INF,-INF},
			{-INF,-INF,-INF, 0,-INF},
			{-INF,-INF,-INF,-INF, 0}
		}
	}
	, {
		{{0,-INF, 1,-INF,-INF},
			{-INF, 0, 1,-INF,-INF},
			{-INF,-INF, 1,-INF,-INF},
			{-INF,-INF,-INF, 0,-INF},
			{-INF,-INF,-INF,-INF, 0}
		}
	}
	, {
		{{0,-INF,-INF, 1,-INF},
			{-INF, 0,-INF, 1,-INF},
			{-INF,-INF, 0, 1,-INF},
			{-INF,-INF,-INF, 1,-INF},
			{-INF,-INF,-INF,-INF, 0}
		}
	}
	, {
		{{0,-INF,-INF,-INF, 1},
			{-INF, 0,-INF,-INF, 1},
			{-INF,-INF, 0,-INF, 1},
			{-INF,-INF,-INF, 0, 1},
			{-INF,-INF,-INF,-INF, 1}
		}
	}
};
int fa[N][16], dep[N];
mat ma[N];
mat mul1[N][16], mul2[N][16];
void dfs(int u, int pr){
	fa[u][0] = pr;
	dep[u] = dep[pr] + 1;
	if (u != 1){
		mul1[u][0] = mul2[u][0] = ma[u];
		rep(i, 1, 15){
			fa[u][i] = fa[fa[u][i - 1]][i - 1];
			mul1[u][i] = mul1[fa[u][i - 1]][i - 1] * mul1[u][i - 1];
			mul2[u][i] = mul2[u][i - 1] * mul2[fa[u][i - 1]][i - 1];
		}
	}
	for (int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if (v == pr) continue;
		ma[v] = F[wt[i]];
		dfs(v, u);
	}
}
int query(int u, int v){
	mat ures = I, vres = I;
	mat s = E;
	rep(i, 0, 4) s.a[0][i] = 0;
	if (dep[u] > dep[v]) per(i, 15, 0) if (dep[fa[u][i]] >= dep[v]) ures = ures * mul2[u][i], u = fa[u][i];
	if (dep[v] > dep[u]) per(i, 15, 0) if (dep[fa[v][i]] >= dep[u]) vres = mul1[v][i] * vres, v = fa[v][i];
	per(i, 15, 0) if (fa[u][i] != fa[v][i]) ures = ures * mul2[u][i], u = fa[u][i], vres = mul1[v][i] * vres, v = fa[v][i];
	if (u != v) ures = ures * mul2[u][0], vres = mul1[v][0] * vres;
	mat res = s * ures * vres;
	int ans =-INF;
	rep(i, 0, 4) ans = max(ans, res.a[0][i]);
	return ans;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n;
	rep(i, 2, n){
		int u, v, w;
		cin >> u >> v >> w;
		addedge(u, v, w);
		addedge(v, u, w);
	}
	dfs(1, 0);
	cin >> m;
	while (m--){
		int u, v;
		cin >> u >> v;
		cout << query(u, v) <<  '\n';
	}
	return 0;
}
```
