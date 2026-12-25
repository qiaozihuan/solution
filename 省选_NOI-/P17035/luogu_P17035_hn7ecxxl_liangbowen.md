人类做法。

可能和那个做法还是本质相同的？但是应该更好想。

---

相当于每个连通块分配 A/B，让最后 A 与 B 点数相同。

考虑太阳（一棵树，且至多有一个顶点的度数大于 $2$）怎么做：

以该点为根，记挂着的若干条链的长度为 $a_1,\cdots,a_k$。考虑遍历每个 $a_i$，维护变量 $S$，初始 $S=0$，若 $S\le0$ 令 $S\gets S+a_i$ 并将 $a_i$ 的点归入 A，若 $S>0$ 令 $S\gets S-a_i$ 并将 $a_i$ 的点归入 B。只要令 $a_k$ 为最大值，很难不发现最后 $|S|\le a_k=\max(a_i)$，所以总是可以利用最大那条链拉出路径调整，使得 $S=0$，结束。

考虑原题：

套路地拉 DFS 树，这样全是返祖边。发现上面做法还是能要，因为非树边不会跨到其他子树。相当于最后能 $|S|\le\max(siz_i)$，但是上面做法最长只能调整 maxdep。考虑**递归做**，继续在 $siz_i$ 最大的子树递归，那么归纳证明一直有 $|S|\le\max(siz_i)$，而迟早递归到只剩一个点，所以一定有一个时刻使得 $S=0$，那就做完了。复杂度线性。

```cpp
#include <iostream>
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <cassert>
#define mems(x, v) memset(x, v, sizeof x)
#define mcpy(x, y) memcpy(x, y, sizeof x)
using namespace std;
typedef pair <int, int> pii;
typedef long long ll;
typedef unsigned long long ull;
typedef long double wisdom;

const int N = 2e5 + 5;
struct Edge {int now, nxt;} e[N << 1]; int head[N], cur;
void add(int u, int v) {e[++cur].now = v, e[cur].nxt = head[u], head[u] = cur;}
vector <int> G[N], nd; int siz[N]; bool vis[N], gg[N], ans[N]; int n, m;
void dfs(int u) {vis[u] = true, siz[u] = 1; for (int v : G[u]) if (!vis[v]) add(u, v), add(v, u), dfs(v), siz[u] += siz[v];}
void getnd(int u, int fa) {nd.push_back(u); for (int i = head[u], v; i; i = e[i].nxt) if ((v = e[i].now) != fa) getnd(v, u);}
vector <int> A, B, h1r0;
int main() {
	scanf("%d%d", &n, &m);
	while (m--) {int u, v; scanf("%d%d", &u, &v); G[u].push_back(v), G[v].push_back(u);}
	dfs(1); int rt = 1, frt = -1, S = 0;
	while (true) {
		vector <int> Ve;
		for (int i = head[rt], x; i; i = e[i].nxt) if ((x = e[i].now) != frt) Ve.push_back(x);
		sort(Ve.begin(), Ve.end(), [&](int x, int y) {return siz[x] < siz[y];});
		for (int x : Ve) S <= 0 ? (ans[x] = 0, S += siz[x]) : (ans[x] = 1, S -= siz[x]);
		h1r0.push_back(rt);
		if (S == 0) {
			printf("%d %d\n", (int)h1r0.size(), (n - (int)h1r0.size()) >> 1);
			for (int x : h1r0) printf("%d ", x); puts("");
			for (int x : Ve) {nd.clear(), getnd(x, rt); for (int t : nd) (!ans[x] ? A : B).push_back(t);}
			for (int x : A) printf("%d ", x); puts("");
			for (int x : B) printf("%d ", x); puts("");
			return 0;
		}
		int x = Ve.back(); Ve.pop_back(); S += (ans[x] ? siz[x] : -siz[x]);
		for (int x : Ve) {nd.clear(), getnd(x, rt); for (int t : nd) (!ans[x] ? A : B).push_back(t);}
		frt = rt, rt = x;
	}
	return 0;
}
```
