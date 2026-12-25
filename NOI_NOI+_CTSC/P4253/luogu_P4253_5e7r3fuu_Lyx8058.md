### 前言

考前复习的，OI 加油。

### 思路

我们需要手模一下点亮灯泡的顺序。

（读者可以先手模一下从一个点 $x$ 开始逐渐点亮整棵树的顺序，可以不注重于 $x$ 子树内的顺序，因为这跟 dp 相关）

之后我们可以注意到：

- 从 $x$ 出发，点亮了 $x$ 子树以后，下一个如果还有的话一定是 $x$ 的父亲。

- 如果 $x$ 有两个儿子，那么必须遍历完其中一个子树再去计算另一个。

由于计算权值贡献和相邻的点有关，我们可以记 $f_{u, x}$ 表示 $u$ 子树被处理完以后跳到 $x$ 的最小花费。但是这样显然不低于 $O(n ^ 2)$，我们的空间就可以完美爆炸。

所以思考上述两个转移，我们可以发现：对于第一个转移，我们在确定了 $u$ 以后，（$f_{u, x}$ 中的）$x$ 一定会是 $u$ 的祖先；而对于第二个转移，显然左儿子遍历后只能跳到右儿子上。因此对于所有祖先处统计这两个转移的状态数可以发现是树高 $O(H)$ 的，而我们回顾：

> 这个密室是一棵有 $n$ 个节点的**完全二叉树**

我们可以发现 $H \leq \lceil \log n \rceil$ 的，所以一个点 $u$ 状态数是 $O(\log n)$ 的。

然后直接进行复杂的转移就可以了，大致为：（下面 $dist(a, b)$ 表示树上 $a, b$ 之间的距离）

- 叶子节点：枚举所有祖先和祖先处的另一棵子树进行计算，显然叶子这个子树花费为 $0$，仅需要计算叶子 $u$ 跳到 $x$ 的贡献，转移为 $f_{u, x} \leftarrow dist(u, x) \times a_x$。

- 只有一个儿子：同样枚举最终跳点，只能通过一个子树转移，转移为：$f_{u, x} \leftarrow f_{son, x} + dist(u, son) \times a_{son}$。

- 两个儿子：需要判断转移顺序是从哪个开始到另一个，设先后为 $v, w$，转移为 $f_{u, x} \leftarrow (dist(u, v) \times a_v + f_{v, w}) + (f_{w, x})$。前面括号表示从 $u$ 到 $v$ 再到 $w$ 的转移贡献，后者和一个儿子的差不多转移。注意这里只是假设了 $v, w$，实际需要枚举一下取 min。

然后算出来以后可以直接枚举起点 $s$，每一次向上跳，如果有一个旁支的子树就把它加上。由于 $H \leq \log n + 1$，所以复杂度是 $O(n \log n)$。

### 整理

需要看到完全二叉树，然后分析完全二叉树树高 $\log n$ 级别，然后先打出暴力 dp 转移发现推导的转移状态仅为 $O(H)$ 的。

然后需要复杂转移，实现细节比较多。需要分讨子树状态。

枚举答案这一步似乎知道树高以后很好想，直接计算就可以了。但是枚举树高的时候计算还是不太好写。或者说容易打错。

> 哦对了，讨论区有一些完整的样例可以去用一下。[this](https://www.luogu.com.cn/discuss/1369314)

### 评价

个人评价这题还是很难的（废话），思路主要取决于一个转移状态较少的一个启发，然后代码难度也是很高的。调了 $7$ 发左右，期间一直 $0$ 分。赛时的话感觉差不多打 $40$ 分钟的时候心态就可以炸完了。

### 代码

```cpp
#include <bits/stdc++.h>

#define ll long long
using namespace std;
const int N = 2e5 + 5;
const int G = (int)log2(N) + 2;
int n;
ll a[N], b[N];
ll f[N][G][2];
ll dis[N];
int l[N], r[N];
// 0 表示祖先 1 表示另外一颗子树
int dep[N];
int Fa[N];
inline void MN(ll &x, ll y) {
	while (x > y) x = y;
	return ;
}
inline int lca(int u, int v) {
	while (u != v) {
		if (dep[u] < dep[v]) swap(u, v);
		u = Fa[u];
	}
	return u;
}
inline ll D(int u, int v) {
	if (!u || !v) return 0;
	return dis[u] + dis[v] - 2 * dis[lca(u, v)];
}
inline void dfs2(int u, int fa) {
	dep[u] = dep[fa] + 1;
	if (l[u]) {
		dis[l[u]] = dis[u] + b[l[u]];
		dfs2(l[u], u);
	}
	if (r[u]) {
		dis[r[u]] = dis[u] + b[r[u]];
		dfs2(r[u], u);
	}
	return ;
}
inline void dfs(int u, int fa) {
	if (!l[u] && !r[u]) {
		// 叶子
		int x = u;
		while (x) {
			int lst = x;
			x = Fa[x];
			f[u][dep[x]][0] = D(u, x) * a[x];
			if (!x) return ;
			if (l[x] != lst) {
				// l
				f[u][dep[l[x]]][1] = D(u, l[x]) * a[l[x]];
			}
			else if (r[x]) {
				f[u][dep[r[x]]][1] = D(u, r[x]) * a[r[x]];
			}
		}
		return ;
	}
	else if (l[u] && r[u]) {
		dfs(l[u], u);
		dfs(r[u], u);
		int x = u;
		while (x) {
			int lst = x;
			x = Fa[x];
			int d = dep[x];
			int de = dep[u] + 1;
			f[u][d][0] = min(f[l[u]][de][1] + b[l[u]] * a[l[u]] + f[r[u]][d][0], f[r[u]][de][1] + b[r[u]] * a[r[u]] + f[l[u]][d][0]);
			if (!x) break;
			if (l[x] && r[x]) {
				int d = dep[x] + 1;
				int de = dep[u] + 1;
				f[u][d][1] = min(f[l[u]][de][1] + b[l[u]] * a[l[u]] + f[r[u]][d][1], f[r[u]][de][1] + b[r[u]] * a[r[u]] + f[l[u]][d][1]);
			}
		}
	}
	else if (l[u]) {
		dfs(l[u], u);
		int x = u;
		while (x) {
			int lst = x;
			x = Fa[x];
			// solve
			f[u][dep[x]][0] = f[l[u]][dep[x]][0] + b[l[u]] * a[l[u]];
			if (!x) break;
			if (l[x] && r[x]) f[u][dep[x] + 1][1] = f[l[u]][dep[x] + 1][1] + b[l[u]] * a[l[u]];
		}
	}
	else {
		dfs(r[u], u);
		int x = u;
		while (x) {
			int lst = x;
			x = Fa[x];
			// solve
			f[u][dep[x]][0] = f[r[u]][dep[x]][0] + b[r[u]] * a[r[u]];
			if (!x) break;
			if (l[x] && r[x]) f[u][dep[x] + 1][1] = f[r[u]][dep[x] + 1][1] + b[r[u]] * a[r[u]];
		}
	}
	return ;
}
inline ll solve(int s) {
	ll ans = f[s][dep[s] - 1][0];
	while (s) {
		int lst = s;
		s = Fa[s];
		if (!s) return ans;
		if (l[s] != lst) {
			// solve
			ans += b[l[s]] * a[l[s]] + f[l[s]][dep[s] - 1][0];
		}
		else if (r[s]) {
			ans += b[r[s]] * a[r[s]] + f[r[s]][dep[s] - 1][0];
		}
		else ans += a[Fa[s]] * b[s];
	}
	return ans;
}
signed main() {
	ios :: sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
	}
	for (int i = 2; i <= n; i++) {
		cin >> b[i];
		// i / 2 to -> i
		int fa = i / 2;
		if (!l[fa]) l[fa] = i;
		else r[fa] = i;
		Fa[i] = fa;
	}
	memset(f, 0x3f, sizeof(f));
	dfs2(1, 0);
	dfs(1, 0);
	ll ans = LLONG_MAX;
	for (int s = 1; s <= n; s++) {
		MN(ans, solve(s));
	}
	cout << ans << '\n';
	return 0;
}
```
