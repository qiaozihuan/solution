题目要求 $p_4,\cdots,p_n$ 每个点都要连 $3$ 条边，容易发现每次加点有两种情况。

1. 在某个三角形内添加一个点

![](https://cdn.luogu.com.cn/upload/image_hosting/gux16tvs.png)

可以发现，当我们画出一个三角形后，在这之后它内部的点无论按照什么顺序加入，都一定是合法的。

2. 在最大的三角形外添加一个点

![](https://cdn.luogu.com.cn/upload/image_hosting/f4wwhja2.png)

这种方案是合法的。

![](https://cdn.luogu.com.cn/upload/image_hosting/riylpr53.png)

这种方案是不合法的。

当我们向 $\triangle ABC$ 添加点 $P$ 时，可以发现合法的条件为 $AB \cap PC = \varnothing$ 或 $AC \cap PB = \varnothing$ 或 $BC \cap PA = \varnothing$，即存在三角形的一个端点与 $P$ 在另外两个端点所在直线的同一侧。

设 $g(i,j,k)$ 表示 $i,j,k$ 构成的三角形内部的点数（不包括 $i,j,k$），这个容易用 $O(n^4)$ 的复杂度预处理出来。

设 $f(i,j,k,c)$ 表示当前最大的三角形的端点为 $i,j,k$，且此时已经计算了 $c$ 个点的贡献。考虑到端点的顺序并不重要，这里令 $i<j<k$。

一开始枚举 $\{p_1,p_2,p_3\}=\{i,j,k\}$，显然此时 $\triangle ijk$ 内部的 $g(i,j,k)$ 个点任意顺序放都是对的，此时这些点的排列方案数为 $\mathrm{A}(n-3,g(i,j,k))$，其中 $\mathrm A$ 表示排列数。

又因为选取 $i,j,k$ 的顺序也不重要，则令

$$f(i,j,k,g(i,j,k)+3)= \mathrm A(3,3)\times\mathrm A(n-3,g(i,j,k))=6\times\mathrm A(n-3,g(i,j,k))$$

初始化之后，枚举 $x$ 然后枚举 $i,j,k$。因为 $i,j,k$ 内部的点我们已经提前算好贡献了，则只需要枚举 $i,j,k$ 外部的点，记为 $l$。

先判断 $l$ 在 $\triangle ijk$ 外部，且不在它的任意一条边所在的直线上，并且满足最前面所说的条件（存在一个端点与 $l$ 位于另外两个端点所在直线的同一侧）。如果不满足则添加 $l$ 是不合法的。

如果合法，记与 $l$ 同侧的端点为 $z$，另外两个端点为 $x,y$，则此时会产生两个新三角形 $\triangle xzl,\triangle yzl$。

![](https://cdn.luogu.com.cn/upload/image_hosting/36yx9y2v.png)

记 $x,y,l$ 排序之后的结果为 $u,v,w$，则有转移

$$\begin{aligned}&f(u,v,w,c+g(x,z,l)+g(y,z,l)+1) \\ \gets &f(u,v,w,c+g(x,z,l)+g(y,z,l)+1)+f(i,j,k,c)\times\mathrm A(n-c-1,g(x,z,l)+g(y,z,l))\end{aligned}$$

最后答案即为 $\sum_{i<j<k}f(i,j,k,n)$。

总共有 $n^4$ 个状态，每次还要枚举 $l$，则总时间复杂度是 $O(n^5)$ 的，吸氧可过。

```cpp
// O(n^5)
#include <bits/stdc++.h>
#define MAX_N (40 + 5)
#define ll long long
using namespace std;
const int mod = 1e9 + 7;
const double eps = 1e-8;
int n;
struct Node {
	int x, y;
} a[MAX_N];
int f[MAX_N][MAX_N][MAX_N][MAX_N];
int g[MAX_N][MAX_N][MAX_N];
int A[MAX_N][MAX_N];
bool Less(double a, double b) {
	return b - a > eps;
}
int Cross(Node a, Node b, Node c) {
	return (a.x - c.x) * (b.y - c.y) - (a.y - c.y) * (b.x - c.x);
}
bool SamePos(int i, int j, int x, int y) {
	return (ll)Cross(a[x], a[i], a[j]) * Cross(a[y], a[i], a[j]) > 0;
}
bool Inner(int i, int j, int k, int l) {
	return SamePos(i, j, k, l) && SamePos(i, k, j, l) && SamePos(j, k, i, l);
}
bool SameLine(int i, int j, int k) {
	return (a[i].y - a[j].y) * (a[j].x - a[k].x) == (a[j].y - a[k].y) * (a[i].x - a[j].x);
}
void Sort(int &u, int &v, int &w) {
	if (u > v) swap(u, v);
	if (u > w) swap(u, w);
	if (v > w) swap(v, w);	
}
void Get(int i, int j, int k, int l, int &u, int &v, int &w, int &cnt) {
	if (!SamePos(i, l, j, k)) u = j, v = k, w = i;
	else if (!SamePos(j, l, i, k)) u = i, v = k, w = j;
	else u = i, v = j, w = k;
	if (!SamePos(u, v, w, l) || SameLine(u, w, l) || SameLine(v, w, l)) {
		w = -1; 
		return;
	}
	i = u, j = w, k = l;
	Sort(i, j, k);
	cnt += g[i][j][k];
	i = v, j = w, k = l;
	Sort(i, j, k);
	cnt += g[i][j][k];
	w = l;
	Sort(u, v, w);
}
int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; ++i)
		scanf("%d%d", &a[i].x, &a[i].y);
	for (int i = 0; i <= n; ++i) {
		A[i][0] = 1;
		for (int j = 1; j <= i; ++j) 
			A[i][j] = (ll)i * A[i - 1][j - 1] % mod;
	}
	for (int i = 1; i <= n; ++i) {
		for (int j = i + 1; j <= n; ++j) {
			for (int k = j + 1; k <= n; ++k) {
				for (int l = 1; l <= n; ++l) {
					if (l == i || l == j || l == k) continue;
					if (Inner(i, j, k, l)) ++g[i][j][k];
				}
				f[i][j][k][g[i][j][k] + 3] = 6ll * A[n - 3][g[i][j][k]] % mod;
			}
		}
	}
	for (int I = 3; I < n; ++I) {
		for (int i = 1; i <= n; ++i) {
			for (int j = i + 1; j <= n; ++j) {
				for (int k = j + 1; k <= n; ++k) {
					for (int l = 1; l <= n; ++l) {
						if (l == i || l == j || l == k) continue;
						if (Inner(i, j, k, l)) continue;
						int u = 0, v = 0, w = 0, cnt = 0;
						Get(i, j, k, l, u, v, w, cnt);
						if (w == -1) continue;
						f[u][v][w][I + cnt + 1] = (f[u][v][w][I + cnt + 1] + (ll)f[i][j][k][I] * A[n - I - 1][cnt]) % mod;
					}
				}
			}
		}
	}
	int ans = 0;
	for (int i = 1; i <= n; ++i)
		for (int j = i + 1; j <= n; ++j)
			for (int k = j + 1; k <= n; ++k)
				ans = (ans + f[i][j][k][n]) % mod;
	printf("%d", ans);
	return 0;
}
```

然而我们发现，$c$ 这一位其实就相当于是 $\triangle ijk$ 所包含的点的个数（包括 $i,j,k$），即 $c=g(i,j,k)+3$。

所以我们可以直接去掉 $c$ 这一维，初始化的时候开 $n$ 个 `vector`，把三元组 $(i,j,k)$ 丢到第 $g(i,j,k)+3$ 个 `vector`。

然后 DP 的时候枚举每一个 `vector` 里面装着的状态即可。

总共有 $n^3$ 个状态，每次还要枚举 $l$，则总时间复杂度为 $O(n^4)$。

```cpp
// O(n^4)
#include <bits/stdc++.h>
#define MAX_N (40 + 5)
#define ll long long
#define pb emplace_back
using namespace std;
const int mod = 1e9 + 7;
const double eps = 1e-8;
int n;
struct Node {
	int x, y;
} a[MAX_N];
struct State {
	int i, j, k;
};
vector<State> s[MAX_N];
int f[MAX_N][MAX_N][MAX_N];
int g[MAX_N][MAX_N][MAX_N];
int A[MAX_N][MAX_N];
bool Less(double a, double b) {
	return b - a > eps;
}
int Cross(Node a, Node b, Node c) {
	return (a.x - c.x) * (b.y - c.y) - (a.y - c.y) * (b.x - c.x);
}
bool SamePos(int i, int j, int x, int y) {
	return (ll)Cross(a[x], a[i], a[j]) * Cross(a[y], a[i], a[j]) > 0;
}
bool Inner(int i, int j, int k, int l) {
	return SamePos(i, j, k, l) && SamePos(i, k, j, l) && SamePos(j, k, i, l);
}
bool SameLine(int i, int j, int k) {
	return (a[i].y - a[j].y) * (a[j].x - a[k].x) == (a[j].y - a[k].y) * (a[i].x - a[j].x);
}
void Sort(int &u, int &v, int &w) {
	if (u > v) swap(u, v);
	if (u > w) swap(u, w);
	if (v > w) swap(v, w);	
}
void Get(int i, int j, int k, int l, int &u, int &v, int &w, int &cnt) {
	if (!SamePos(i, l, j, k)) u = j, v = k, w = i;
	else if (!SamePos(j, l, i, k)) u = i, v = k, w = j;
	else u = i, v = j, w = k;
	if (!SamePos(u, v, w, l) || SameLine(u, w, l) || SameLine(v, w, l)) {
		w = -1; 
		return;
	}
	i = u, j = w, k = l;
	Sort(i, j, k);
	cnt += g[i][j][k];
	i = v, j = w, k = l;
	Sort(i, j, k);
	cnt += g[i][j][k];
	w = l;
	Sort(u, v, w);
}
int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; ++i)
		scanf("%d%d", &a[i].x, &a[i].y);
	for (int i = 0; i <= n; ++i) {
		A[i][0] = 1;
		for (int j = 1; j <= i; ++j) 
			A[i][j] = (ll)i * A[i - 1][j - 1] % mod;
	}
	for (int i = 1; i <= n; ++i) {
		for (int j = i + 1; j <= n; ++j) {
			for (int k = j + 1; k <= n; ++k) {
				for (int l = 1; l <= n; ++l) {
					if (l == i || l == j || l == k) continue;
					if (Inner(i, j, k, l)) ++g[i][j][k];
				}
				f[i][j][k] = 6ll * A[n - 3][g[i][j][k]] % mod;
				s[g[i][j][k] + 3].pb((State){i, j, k});
			}
		}
	}
	for (int I = 3; I < n; ++I) {
		for (auto S : s[I]) {
			int i = S.i, j = S.j, k = S.k;
			for (int l = 1; l <= n; ++l) {
				if (l == i || l == j || l == k) continue;
				if (Inner(i, j, k, l)) continue;
				int u = 0, v = 0, w = 0, cnt = 0;
				Get(i, j, k, l, u, v, w, cnt);
				if (w == -1) continue;
				f[u][v][w] = (f[u][v][w] + (ll)f[i][j][k] * A[n - I - 1][cnt]) % mod;
			}
		}
	}
	int ans = 0;
	for (auto S : s[n]) {
		int i = S.i, j = S.j, k = S.k;
		ans = (ans + f[i][j][k]) % mod;
	}
	printf("%d", ans);
	return 0;
}
```
