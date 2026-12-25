省流：在本题时限改成 4s 后被卡成 95pts 的大常数做法。

教练给的根号分治题单里的题，也是第一篇写了题解的 IOI 题。

**题目大意：** 给定一棵 $n$ 个结点以 $1$ 为根的树，点带权。$q$ 次询问，每次给定两数 $r_1$ 和 $r_2$。你需要计算祖先点权是 $r_1$ 且后代点权是 $r_2$ 的祖孙对数量。

------------

### Solution

记 $|c|$ 表示点权为 $c$ 的结点数，$w_i$ 为结点 $i$ 的点权。

考虑暴力要怎么做，显然我们可以对每次询问建立虚树，每个点权为 $r_1$ 的点会产生贡献，且贡献为其子树中点权为 $r_2$ 的点的数量，直接 dp 即可。

但显然我们只需要多次询问两个结点多的点权，就能把这个做法卡爆。

考虑用一个近似于 $\sqrt{n}$ 的数 $S$ 对复杂度平衡。

- $|r_1| \le S \wedge |r_2| \le S$，此时我们直接跑上面的暴力，每次询问复杂度是 $\Theta(S)$。

- $|r_1| \le S \wedge |r_2| > S$。

显然 $|c| > S$ 的颜色 $c$ 的个数不会有超过 $\frac{n}{S}$ 个。

于是对每个点 $i$ 预处理 $s_{i,u}$ 表示结点 $i$ 中有多少个颜色 $u$，其中 $u$ 满足 $|u| > S$。预处理时间复杂度为 $\Theta(\frac{n^2}{S})$。单次询问计算 $\sum_{w_i = r_1}s_{i,r_2}$，时间复杂度为 $\Theta(S)$。

- $|r_1| > S \wedge |r_2| \le S$。

与前一个做法同理，预处理 $g_{i,u}$ 表示结点 $i$ 到根结点的路径上有多少个颜色 $u$，其中 $u$ 满足 $|u| > S$。预处理可以做树上前缀和，时间复杂度为 $\Theta(\frac{n^2}{S})$。单次询问计算 $\sum_{w_i = r_2} g_{i,r_1}$，时间复杂度为 $\Theta(S)$。

- $|r_1| > S \wedge |r_2| > S$。

枚举每个 $|c| > S$ 的颜色对 $u,\,v$，直接建立虚树计算答案。

时间复杂度上，考虑对于每个颜色对 $u,\,v$，对时间复杂度的贡献为 $|u| + |v|$ 级别的，枚举 $u$，最坏情况下 $u$ 对时间复杂度的贡献是 $\frac{|u| \times n}{S}+ n$ 级别的。对所有 $u$ 求和，是 $\frac{n^2}{S}$ 级别的。

总时间复杂度为 $\Theta(nS + \frac{n^2}{S})$，根据均值不等式，在 $S$ 取 $\sqrt{n}$ 时时间复杂度最优，为 $\Theta(n \sqrt{n})$。（默认 $n,q$ 同阶）

------------

实现上，建立虚树的复杂度要求是 $\Theta(n)$ 级别的，考虑建立虚树时有什么地方导致时间复杂度乘上了一个 $\log$。

很显然是排序 dfs 序和求 LCA 的部分。排序上，可以先将每个点权包含的点按 dfs 序排序，求虚树时直接归并即可。求 LCA 可以用 ST 表直接预处理。

由于更改了时限，本题略（hen）卡常，这里放一个 95pts 的代码（在原题 8s 下可以通过）。

```cpp
#include <bits/stdc++.h>
#define re register
using namespace std;
typedef long long int int128;
const int maxn = 2e5 + 10;
const int N = maxn << 1;
const int S = 600;//////
inline int read() {
    int x = 0; char ch = getchar();
    while (!isdigit(ch)) ch = getchar();
    while (isdigit(ch)) x = (x << 3) + (x << 1) + ch - '0', ch = getchar();
    return x;
}
struct edge {
	int to, nxt;
}node[N]; int head[maxn], cnt = 0, n, r, q;
inline void add(int u, int v) {
	node[cnt].nxt = head[u];
	node[cnt].to = v;
	head[u] = cnt++;
}
int dep[maxn], lg[N] = { -1, 0 }, st[20][N], dfn[maxn], a[N], t = 0;
namespace LCA {
	void getdfn(int u, int f) {
		dfn[u] = ++t, a[t] = u, dep[u] = dep[f] + 1;
		for (int i = head[u]; ~i; i = node[i].nxt) {
			int v = node[i].to;
			if (v == f) continue;
			getdfn(v, u);
			a[++t] = u;
		}
	}
	void buildst() {
		for (int i = 1; i <= t; i++) st[0][i] = a[i], lg[i] = lg[i >> 1] + 1;
		for (int j = 1; j <= 19; j++) {
			for (int i = 1; i + (1 << j) <= t; i++) {
				int p1 = st[j - 1][i], p2 = st[j - 1][i + (1 << j - 1)];
				st[j][i] = dep[p1] < dep[p2] ? p1 : p2;
			}
		}
	}
	inline int lca(int u, int v) {
		u = dfn[u], v = dfn[v];
		if (u > v) swap(u, v);
		int g = lg[v - u + 1];
		int p1 = st[g][u], p2 = st[g][v - (1 << g) + 1];
		return dep[p1] < dep[p2] ? p1 : p2;
	}
}
vector<int>c[maxn]; int w[maxn], id[maxn];
using LCA::lca;
namespace vtree {
	int s[maxn], dp[maxn];
	int key[maxn], ks = 0;
	void build(int col) {
		int top = 0; s[++top] = 1;
		dp[1] = (w[1] == col);
		for (re int i = 1; i <= ks; i++) {
			int u = key[i];
			if (u == 1) continue;
			int l = lca(s[top], u);
			if (l != s[top]) {
				while (dfn[l] < dfn[s[top - 1]]) dp[s[top - 1]] += dp[s[top]], --top;
				if (dfn[l] > dfn[s[top - 1]]) dp[l] = (w[l] == col), dp[l] += dp[s[top]], s[top] = l;
				else dp[l] += dp[s[top]], --top;
			}
			dp[u] = (w[u] == col);
			s[++top] = u;
		}
		for (re int i = top - 1; i >= 1; i--) dp[s[i]] += dp[s[i + 1]];
		ks = top = 0;
	}
}
using vtree::key;
using vtree::ks;
using vtree::dp;
int s[505][maxn], g[505][maxn], bh[maxn];
void work(int u, int f, int uc, int now) {
	int bc = id[uc];
	if (w[u] == uc) s[bc][u] = 1, ++now; g[bc][u] = now;
	for (int i = head[u]; ~i; i = node[i].nxt) {
		int v = node[i].to;
		if (v == f) continue;
		work(v, u, uc, now);
		s[bc][u] += s[bc][v];
	}
}
inline int cmp(int x, int y) { return dfn[x] < dfn[y]; }
inline int cmp2(int x, int y) { return dfn[x] <= dfn[y]; }
int ANS[505][505];
inline void solve(int x, int y, int& sum) {
	int p1 = 0, p2 = 0;
	while (c[x][p1] || c[y][p2]) {
		while (cmp2(c[x][p1], c[y][p2]) && c[x][p1] != 0) key[++ks] = c[x][p1], ++p1;
		while (cmp2(c[y][p2], c[x][p1]) && c[y][p2] != 0) key[++ks] = c[y][p2], ++p2;
		if (c[x][p1] == 0) while (c[y][p2] != 0) key[++ks] = c[y][p2], ++p2;
		if (c[y][p2] == 0) while (c[x][p1] != 0) key[++ks] = c[x][p1], ++p1;
	}
	vtree::build(y);
	for (int k = 0; k < c[x].size(); k++) sum += dp[c[x][k]], dp[c[x][k]] = 0;
}
int main() {
	memset(head, -1, sizeof(head));
	n = read(), r = read(), q = read(), w[1] = read();
	c[w[1]].push_back(1);
	for (int i = 2; i <= n; i++) {
		int x;
		x = read(); w[i] = read();
		add(i, x); add(x, i);
		c[w[i]].push_back(i);
	}
	dfn[0] = 1e9; int len = 0;
	LCA::getdfn(1, 0); LCA::buildst();
	for (int i = 1; i <= r; i++) sort(c[i].begin(), c[i].end(), cmp), c[i].push_back(0);
	for (int i = 1; i <= r; i++) if (c[i].size() > S) id[i] = ++len, bh[id[i]] = i, work(1, 0, i, 0);
	for (int i = 1; i <= len; i++) {
		for (int j = 1; j <= len; j++) {
			if (i == j) continue;
			//颜色 bh[i] 的所有结点，颜色 bh[j] 的所有结点
			int p1 = 0, p2 = 0, x = bh[i], y = bh[j];
			solve(x, y, ANS[i][j]);
		}
	}
	while (q--) {
		int x, y, ans = 0;
		x = read(); y = read();
		//计算颜色为 x，颜色为 y，祖先是 x，后代是 y
		if (c[x].size() <= 30 && c[y].size() <= 30) {
		    for (int i = 0; i < c[x].size() - 1; i++) {
		        for (int j = 0; j < c[y].size() - 1; j++) {
		            if (lca(c[x][i], c[y][j]) == c[x][i]) ++ans;
		        }
		    }
		    printf("%d\n", ans);
		}
		else if (c[x].size() <= S && c[y].size() <= S) {
			solve(x, y, ans);
			printf("%d\n", ans);
		}
		else if (c[x].size() <= S) {
			int iy = id[y];
			for (re int i = 0; i < c[x].size() - 1; i++) ans += s[iy][c[x][i]];
			printf("%d\n", ans);
		}
		else if (c[y].size() <= S) {
			int ix = id[x];
			for (re int i = 0; i < c[y].size() - 1; i++) ans += g[ix][c[y][i]];
			printf("%d\n", ans);
		}
		else printf("%d\n", ANS[id[x]][id[y]]);
		fflush(stdout);
	}
	return 0;
}
```
