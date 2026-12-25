## 题意

[link](https://www.luogu.com.cn/problem/P9731)

## 题解

首先考虑 $S=2$ 怎么做，每道题两个时刻评测数之差不超过 $1$ 让我们联想到欧拉路径入度和出度之差不超过 $1$。考虑跑欧拉路径对某两个评测进行定向，连一条 $A$ 和 $B$ 的无向边，若欧拉路径中方向为 $A \rightarrow B$，则先跑 $A$ 再跑 $B$。

所以我们给每一行开一个大点，每一种颜色（每一道题）也开一个大点，但是跑欧拉路径的前提是每个点度数为偶数，所以再开一个超级源点，和每一个奇数度数的点连边。

接下来考虑推广到 $S=2^k$，考虑分治，每一次分治确定了两个部分评测数之差不超过 $1$，然后继续分治，这样就确保了每一列都满足条件。

## Code

```cpp
// Problem: P9731
#include <bits/stdc++.h>
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
// 先 a 后 b => a -> b, 入度和出度的差不超过 1 <=> 在这两个时刻，这个题的被评测的提交的数量之差不超过 1
const int N = 5e5 + 5;
int n, s, carl;
vector<int> a[N];
struct E { int to, nxt; } e[N<<3];
int hd[N], ec = 1, id, idx[N], col[N], deg[N], pl[N], pr[N];
bool vis[N], used[N<<2];
void Ae(int u, int v) { e[++ec] = (E){v, hd[u]}, hd[u] = ec; }
void Init() {
	F(i, 1, id) deg[i] = col[i] = hd[i] = vis[i] = pl[i] = pr[i] = 0;
	memset(idx, 0, sizeof idx);
	F(i, 1, ec) used[i] = 0;
}
void Dfs(int u) { // dfs 欧拉路径并根据欧拉路径对点的先后顺序定向
	vis[u] = 1;
	for (int i = hd[u]; i; i = hd[u]) {
		int v = e[i].to;
		hd[u] = e[i].nxt;
		if (used[i ^ 1]) continue;
		used[i] = used[i ^ 1] = 1;
		Dfs(v);
		// 这里的 u, v 一定不都是每一行对应的"大点"，if 判断是否为大点，如果是 则另外一方是颜色对应点，一定被染色，再根据指向方向判断放在左还是右
		if (u <= n) a[u][pr[u]--] = col[v];
		if (v <= n) a[v][pl[v]++] = col[u];
	}
}
void Solve(int l, int r) {
	if (l >= r) return;
	int mid = (l + r) >> 1;
	id = n, ec = 1; // 每一行开一个大点，一开始有 n 个大点
	F(i, 1, n) pl[i] = l, pr[i] = r;
	F(i, 1, n) {
		F(j, l, r) {
			if (!idx[a[i][j]]) idx[a[i][j]] = ++id, col[id] = a[i][j]; // 对每个颜色开一个点
			Ae(i, idx[a[i][j]]), Ae(idx[a[i][j]], i);
			++deg[i], ++deg[idx[a[i][j]]];
		}
	}
	++id; // 再建一个大点和所有奇数度数的点连边
	F(i, n + 1, id - 1) if (deg[i] & 1) Ae(i, id), Ae(id, i);
	F(i, 1, id) if (!vis[i]) Dfs(i);
	Init();
	Solve(l, mid), Solve(mid + 1, r);
}
int main() {
	n = rd(), s = rd(), carl = rd();
	F(i, 1, n) {
		a[i].resize(s + 1);
		F(j, 1, s) a[i][j] = rd();
	}
	Solve(1, s);
	F(i, 1, n) {
		F(j, 1, s) cout << a[i][j] << ' ';
		cout << '\n';
	}
	return 0;
}
```
