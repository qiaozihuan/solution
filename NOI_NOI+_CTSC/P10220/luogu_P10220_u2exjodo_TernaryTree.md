爆想三小时 $\Theta(n^2)$ 通过大样例认为有 $75$ 分，出考场听说 D2T1 会的并不多觉得自己赢了，听同学说状态数 $\Theta(n\log n)$ 感觉自己输了。民间一测挂到 $55$ 觉得输麻了，官方数据直接死到 $40$ 分暴力不如。

不过这个题确实使人对贪心有更好的理解。题目质量挺高的。

---

字典序最小，那就一位一位考虑。$Q$ 的第一位会选到什么是好做的：令 $f_{u,i}$ 表示考虑 $u$ 子树，当前在 $u$，Alice 通过唤醒一些点，使得 Bob 最优策略下第一个能够走到权值 $\ge i$ 的最小唤醒代价。转移如下：

$$f_{u,i}=f_{ls,i}+\min(w_u,f_{rs,i})$$

我们注意到，$Q_1$ 即为最大的 $i$ 满足 $f_{1,i}\le K$。那么在确定了 $Q_1$ 之后，我们要继续确定 $Q_{2\cdots 2^n}$。

一个很自然的想法是，模拟 Bob 的探险过程进行 dfs。假设我们当前到达一个结点 $u$，如何判断下一步往左子树去，还是往右子树去？显然，我们要考虑当前还剩多少能用的代价 $K'$，并找到最大的 $i$ 满足 $f_{u,i}\le K'$，根据 $i$ 所在的位置判断方向。此时的 dfs 函数已经有了一个雏形：

- 参数 $u$：当前所在结点。
- 参数 $k$：当前结点所被分配到的最大代价。
- 返回值：返回在 $k$ 中，实际被使用的代价大小。

递归下一步 $u$ 的传参是容易的，$i$ 在左边就跑左边，否则跑右边。但是 $k$ 并不太好处理，分类讨论一下：

#### $i$ 在 $u$ 左子树内：

首先我们需要将右子树需要的代价扣掉，先跑左子树，此时传参为 $(ls,k-\min(w_u,f_{rs,i}))$。然而我们并不能果断地认为 $w_u\lt f_{rs,i}$ 时就一定选 $w_u$，这是因为如果选或者不选，都能让左子树跑出选了的结果，此时就没必要选 $w_u$；换句话说，若不选一定让左边不优，就必须选，否则可以不选。

这意味着，令左子树 dfs 的返回值为 $s$，若 $s\le k-f_{rs,i}$，则不选 $w_u$，否则选 $w_u$。第二次 dfs 的 $k$ 就可以方便地算出。

#### $i$ 在 $u$ 右子树内：

注意到我们完全不需要选 $w_u$，所以直接 dfs 右子树，再 dfs 左子树即可。同样地，前者的 $k$ 需要将左子树需要的代价扣掉。

#### 实现

实际上因为所有点子树中叶子个数之和是 $\Theta(n\log n)$ 的，所以 $f_{u,i}$ 是分段的，用 map 维护即可。并且可以证明 $f_{u,i}$ 关于 $i$ 单调不降，所以直接在上面二分即可。时间复杂度 $\Theta(n^22^n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define fs first
#define sc second
#define ls (u << 1)
#define rs (u << 1 | 1)

using namespace std;
using pii = pair<int, int>;
using umap = map<int, int>;

const int maxn = 1e6 + 10;
const int inf = 1e18;
const bool multidata = 1;

int n, k;
int w[maxn];
int a[maxn]; 
int p[maxn], m;
int pos[maxn];
int l[maxn], r[maxn];
umap f[maxn], g[maxn];

int read() {
	int x = 0, f = 1;
	char c = getchar();
	while (c < '0' || c > '9') {
		if (c == '-') f = -f;
		c = getchar();
	}
	while (c >= '0' && c <= '9') {
		x = x * 10 + c - '0';
		c = getchar();
	}
	return x * f;
}

void write(int x) {
	if (x < 0) putchar('-'), x = -x;
	if (x < 10) return void (putchar(x + '0'));
	write(x / 10), putchar(x % 10 + '0');
}

void dfs1(int u) {
	if (u >= (1 << n)) {
		l[u] = r[u] = u;
		if (a[u] != (1 << n)) f[u][a[u] + 1] = inf;
		f[u][1] = 0;
		return;
	}
	dfs1(ls), dfs1(rs);
	l[u] = l[ls], r[u] = r[rs];
	umap::iterator nxt;
	for (pii kv : f[ls]) f[u][kv.fs] = kv.sc + min(w[u], ((nxt = --f[rs].upper_bound(kv.fs)) != f[rs].end() ? nxt->sc : inf));
	for (pii kv : f[rs]) f[u][kv.fs] = ((nxt = --f[ls].upper_bound(kv.fs)) != f[ls].end() ? nxt->sc : inf) + min(w[u], kv.sc);
}

int dfs2(int u, int k) {
	//cerr << u << " " << k << endl;
	if (u >= (1 << n)) {
		p[++m] = a[u];
		return 0;
	}
	umap::iterator now = g[u].upper_bound(k);
	int i = (now == g[u].end() ? (1 << n) : now->sc - 1);
	umap::iterator it; int use = 0;
	//cerr << i << endl;
	if (pos[i] >= l[rs]) {
		it = --f[ls].upper_bound(i);
		use = dfs2(rs, k - it->sc); 
		k -= use;
		use += dfs2(ls, k);
		return use;
	}
	it = --f[rs].upper_bound(i);
	use = dfs2(ls, k - min(w[u], it->sc));
	if (k - it->sc < use) use += w[u];
	k -= use;
	use += dfs2(rs, k);
	return use;
}

void fake_main() {
	n = read(), k = read(), m = 0;
	for (int i = 1; i < (1 << n); i++) w[i] = read();
	for (int i = (1 << n); i < (1 << n + 1); i++) a[i] = read(), pos[a[i]] = i;
	dfs1(1);
	for (int u = 1; u < (1 << n + 1); u++) for (pii kv : f[u]) if (!g[u].count(kv.sc)) g[u][kv.sc] = kv.fs;
	//for (int u = 1; u < (1 << n + 1); u++) for (pii kv : f[u]) cerr << u << " " << kv.fs << " " << kv.sc << endl;
	//for (int u = 1; u < (1 << n + 1); u++) for (pii kv : g[u]) cerr << u << " " << kv.fs << " " << kv.sc << endl;
	dfs2(1, k); 
	for (int i = 1; i <= (1 << n); i++) write(p[i]), putchar(' ');
	putchar('\n');
	for (int u = 1; u < (1 << n + 1); u++) f[u].clear(), g[u].clear(); 
}

signed main() {
	int T;
	if (multidata) T = read();
	else T = 1;
	while (T--) fake_main();
	return 0;
}

```
