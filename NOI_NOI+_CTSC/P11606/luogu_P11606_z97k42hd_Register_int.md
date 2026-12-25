先试着把根找出来。显然根要满足：

- 他没有被钦定任何一个祖先。
- 他没有被钦定不是任何一个点的祖先。

没有就直接 NIE 了。可以感性理解一下，这俩都没有就说明他放根一定是不劣的，随便挑一个就好。

接下来尝试往根上挂点。同样的，在满足 T 条件的前提下，挂的深度也是越浅越好，这样可以避开尽可能多的 N 条件。可以直接处理出来每个点最浅挂在哪个点上。考虑什么点能挂上去。用并查集维护 **如果 $u$ 被挂在 $x$ 的子树下，那么 $v$ 也必须被挂在 $x$ 的子树下** 的关系，那么只要这个点在其所在的子树内满足：

- 他没有被钦定任何一个祖先。
- 他没有被钦定不是任何一个点的祖先。

那么他就能挂，并且一定不劣。之后将和他属于同一个并查集的点全扔到到这个点下面去即可。没得挂也直接 NIE 掉。

每次一定能挂一个点，判断的复杂度是 $O(\alpha(n)(n+m))$，综复杂度 $O(n\alpha(n)(n+m))$，可以通过。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 1e4 + 10;

int n, m, k, x[MAXN], y[MAXN]; char opt[MAXN][2];

int p[MAXN], fa[MAXN], bel[MAXN]; bool ban[MAXN];

inline int find(int u) { return u == p[u] ? u : p[u] = find(p[u]); }

int main() {
	scanf("%d%d", &n, &m);
	for (int i = 1; i <= n; i++) fa[i] = -1;
	for (int i = 1; i <= m; i++) scanf("%d%d%s", &x[i], &y[i], opt[i]);
	for (int i = 1; i <= m; i++) {
		if (*opt[i] == 'T') ban[x[i]] = 1;
		else ban[y[i]] = 1;
	}
	for (int i = 1; i <= n; i++) if (!ban[i]) { k = i; break; }
	if (!k) return puts("NIE"), 0; fa[k] = 0;
	for (int i = 1; i <= n; i++) bel[i] = k;
	for (int _ = 1; _ < n; _++) {
		for (int i = 1; i <= n; i++) ban[i] = ~fa[i], p[i] = i;
		for (int i = 1; i <= m; i++) {
			if (*opt[i] == 'T' && !~fa[x[i]] && !~fa[y[i]]) p[find(x[i])] = find(y[i]);
		}
		for (int i = 1; i <= m; i++) {
			if (*opt[i] == 'T' && !~fa[y[i]]) ban[x[i]] = 1;
			if (*opt[i] == 'N' && find(x[i]) == find(y[i])) ban[y[i]] = 1;
		}
		k = 0;
		for (int i = 1; i <= n; i++) if (!ban[i]) { k = i; break; }
		if (!k) return puts("NIE"), 0; fa[k] = bel[k];
		for (int i = 1; i <= n; i++) if (find(i) == find(k)) bel[i] = k;
	}
	for (int i = 1; i <= n; i++) printf("%d\n", fa[i]);
}
```
