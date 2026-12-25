**这是本人的课堂笔记。**

**本文讲解的不是 NOIP 2025 T2 清仓甩卖。**

Update 2026.11.24：修复了代码中第一遍 DFS 未对 $x$ 进行修改的错误。

Update 2026.11.23：删除了第一个表达式中多余的阶乘符号。

题目：[P16828](https://www.luogu.com.cn/problem/P16828)、

## 思路

这题中树根不确定，比较烦人。可以先考虑固定根节点的做法。设 $1$ 号节点为根节点。对于每对节点，路径数量 $z$ 总是

$$
deg_1 \times  \prod\limits_{i=1}^n (deg_i - 1)!
$$

$\prod\limits_{i=1}^n (deg_i - 1)!$ 可以提前求出，方便后面使用，设为 $z$。

下面要计算有多少个点对满足先大后小的关系。首先考虑互相有祖先关系的节点。设 $a_i$ 代表以 $i$ 为根的子树中，节点编号小于 $i$ 的路径个数。满足先大后小的有祖先关系的节点个数 $x$ 就等于所有 $a_i$ 之和。

接下来考虑互相没有祖先关系的点对个数 $y$（这里不一定满足先大后小）。显然 $\frac{y}{2}$ 就是满足先大后小且互相不为祖先的点对个数。直接求不好求，可以采用正难则反的思想：互相不为祖先的点对个数就等于所有的点对个数减去有祖先关系的点对个数。前半部分显然等于 $\frac{n(n-1)}{2}$。对于后半部分，设 $siz_i$ 为以 $i$ 为根的子树的大小，那么后半部分的值就是 $\sum (siz_i - 1)$。

上面提到的 $a_i$ 和 $siz_i$ 都可以在一遍 DFS 中进行求解，前者需要结合树状数组。求 $a_i$ 是一个树上的顺 / 逆序对问题，可以参考 [P3605](https://www.luogu.com.cn/problem/P3605) 这道题的做法解决。这样就可以求出以 $1$ 为根时 $x$ 和 $y$ 的值。

接下来我们在第二遍 DFS 中进行换根。为方便讲解，下文中的“子树”“子节点”如无特殊说明，均默认是以 $1$ 为根时的。设 $X_i$ 和 $Y_i$ 分别代表以 $i$ 为根节点时 $x$ 和 $y$ 的值，此时第 $i$ 号节点对答案的贡献是 $z(x+\frac{y}{2})$，总的答案就是 $\sum z(X_i+\frac{Y_i}{2})$。$X_1$ 和 $Y_1$ 刚刚已经求解出来。考虑根从节点 $i$ 转移到 $i$ 的子节点 $j$ 时，$x$ 和 $y$ 的变化。

对于 $x$，其减少的量就是以 $j$ 为根的子树中节点编号小于 $i$ 的节点个数。这是一个新的量，我们记作 $b_j$，其同样可以在第一遍 DFS 中维护，维护方式与 $a_i$ 类似。其增加的量就是以 $j$ 为根的子树外节点编号小于 $j$ 的节点个数：图中总共有 $j - 1$ 个节点编号小于 $j$ 的节点，减去原本就是 $j$ 的子节点的节点个数，即 $a_j$，就是要求的增加量。所以 $x$ 的减少量是 $b_j$，增加量是 $j - 1 - a_j$，总计增加 $j - 1 - a_j - b_j$。

对于 $y$，其减少的量就是原本和 $j$ 不构成祖先关系的点的个数，也就是原本不在 $j$ 的子树中且不等于 $i$ 的点（换根前后 $i$ 与 $j$ 都有祖先关系，只是父子关系改变），为 $n - 1 - siz_j$。其增加的点对个数显然就是 $siz_j - 1$。总计增加 $2 \times siz_j - n$。

于是，我们就完成了换根过程中对 $X_i$ 和 $Y_i$ 的求解，只用了两遍 DFS。注意取模即可。

## 代码

此代码省略了部分内容（核心内容都有保留）。`add` 函数为树状数组单点修改函数（加 $1$），`sum` 函数为树状数组前缀和查询函数。

```cpp
typedef long long ll;
const int N = 5e5 + 100, mod = 1e9 + 7, inv2 = 500000004;
int n, deg[N], a[N], b[N], siz[N];
vector<int> g[N];
ll fac[N], x, y, z, ans;

void dfs1(int u, int fa) {
	a[u] = -sum(u - 1), siz[u] = 1;
	for (const int &v : g[u]) {
		if (v == fa) continue;
		b[v] = -sum(u - 1);
		dfs1(v, u);
		b[v] += sum(u - 1);
		siz[u] += siz[v];
	}
	a[u] += sum(u - 1);
  x += a[u];
	add(u);
	y -= siz[u] - 1;
}

void dfs2(int u, int fa, ll x, ll y) {
	ans = (ans + deg[u] * z % mod * (x % mod + y % mod * inv2 % mod) % mod) % mod;
	for (const int &v : g[u]) {
		if (v == fa) continue;
		ll nx = x + v - 1 - a[v] - b[v];
		ll ny = y + 2 * siz[v] - n;
		dfs2(v, u, nx, ny);
	}
}

int main() {

	cin >> n;

	for (int i=1; i<n; i++) {
		int u, v;
		cin >> u >> v;
		g[u].push_back(v);
		g[v].push_back(u);
		deg[u]++, deg[v]++;
	}

	fac[0] = 1;
	for (int i=1; i<=n; i++) fac[i] = fac[i-1] * i % mod;
	z = 1;
	for (int i=1; i<=n; i++) z = z * fac[deg[i]-1] % mod;

	y = 1ll * n * (n - 1) / 2;

	dfs1(1, 0);
	dfs2(1, 0, x, y);

	cout << ans;

	return 0;
}
```
