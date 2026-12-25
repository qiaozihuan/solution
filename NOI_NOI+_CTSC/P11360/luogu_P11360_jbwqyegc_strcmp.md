好题。

简单来讲就是求割边，但是空间限制极小导致你无法建图。

众所周知，求割边有一种差分的做法，这是我们解法的基石。

但是我不准备直接写树上倍增或者树剖直接做 LCA，因为这个做法过于不动脑子而且复杂度还带个 $\log$（$\Theta(n)/\Theta(1)$ LCA 也太麻烦，不过重点是没啥启发性）。

对于这个普通的树上覆盖问题，有一个很有趣的 Xor Hashing 做法。

简单来说我们每次令**非树边** $u,\,v$ 都异或上一个随机值，然后求子树的异或和，结点 $x$ 的值为 $0$ 那么 $(\text{fa}_x,\,x)$ 是割边。

原因：如果 $x,\,y \in \text{subtree}(u)$ 那么显然 $x,\,y$ 没对 $(\text{fa}_u,\,u)$ 产生贡献，都不在 $\text{subtree}(u)$ 的时候也同理。有贡献当且仅当一个在 $u$ 子树内一个在 $u$ 子树外，那么显然 $(\text{fa}_u,\,u)$ 不会是割边。否则一定是割边。

事实上将 $u$ 设置为 $w$ 且 $v$ 设置为 $-w$ 跑和哈希有同样效果。

时间复杂度 $\Theta(n \alpha(n) + m)$，瓶颈在并查集。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
#define mp make_pair
#define mid (l + r >> 1)
using namespace std;
typedef long long int ll;
using ull = unsigned long long int;
using pii = pair<int, int>;
constexpr int maxn = 1e5 + 10, mod = 998244353;
struct edge { int to, nxt; } nd[maxn << 1]; int h[maxn], cnt = 0;
inline void add(int u, int v) { nd[cnt].nxt = h[u], nd[cnt].to = v, h[u] = cnt++; }
int n, m, sz[maxn], fa[maxn]; mt19937_64 rd(114514); ull w[maxn];
int fd(int x) { return fa[x] == x ? x : fa[x] = fd(fa[fa[x]]); }
inline int read() {
	int x = 0; char c = 0;
	while (!isdigit(c)) c = getchar();
	while (isdigit(c)) x = (x << 3) + (x << 1) + (c ^ 48), c = getchar();
	return x;
}
void dfs(int u, int f) {
	for (int i = h[u]; ~i; i = nd[i].nxt) {
		int v = nd[i].to;
		if (v != f) {
			dfs(v, u), w[u] ^= w[v];
			if (!w[v]) printf("%d %d\n", u, v);
		}
	}
}
int main() {
	memset(h, -1, sizeof(h));
	n = read(), m = read();
	rep(i, 1, n) fa[i] = i, sz[i] = 1;
	for (int i = 1, u, v; i <= m; i++) { 
		int x = fd(u = read()), y = fd(v = read());
		if (x != y) {
			if (sz[x] > sz[y]) swap(x, y);
			fa[x] = y; sz[y] += sz[x]; add(u, v), add(v, u);
		}
		else {
			ull k = rd();
			w[u] ^= k, w[v] ^= k;
		}
	}
	rep(i, 1, n) if (fd(i) == i) dfs(i, 0);
	return 0;
}
```
