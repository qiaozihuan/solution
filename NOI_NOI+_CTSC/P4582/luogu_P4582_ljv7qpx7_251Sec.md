$O(n^2)$ 做法。提交的时候是你谷最优解。我猜过会就不是了。

---

如果原树有两个重心，那么从中间断开，相当于问两边的树各选相同点数的与根相连的连通块的方案数。直接对两边分别 DP $f(u,i)$ 代表 $u$ 子树选 $i$ 个点的方案数，令 $g(u,i)$ 为 $f(v \in \text{son}(u),i)$ 的 $(+,\times)$ 卷积的第 $i$ 项，转移是简单的：

$$
f(u,i) \gets g(u,i-1)
$$

$$
f(u,0) \gets 1
$$

如果原树有一个重心，把它视为根，相当于要在根节点相连的每个子树里各选一个与根相连的可空连通块，使得不存在一个连通块的大小大于等于总大小的一半。（注意等于也不行，因为会有两个重心）

先类似上一问地 DP 出 $f(u,i)$ 代表 $u$ 子树选 $i$ 个点的方案数。考虑大小不小于总大小一半的连通块至多只有一个，补集转化一下，计数存在一个大于等于总大小的一半的连通块的方案数。枚举这个连通块在根节点的哪个儿子的子树里，设这个儿子为 $v$，设 $g(v,i)$ 为根节点所有不等于 $v$ 的儿子的 $f$ 的 $(+,\times)$ 卷积的第 $i$ 项，则它的贡献是 $\sum\limits_{i} f(v,i) \times \sum\limits_{j=0}^{i-1}g(v,j)$。那么只要求出来所有 $g$ 就可以直接做个前缀和算了。

考虑怎么求 $g$，我们对根节点所有儿子维护 $f$ 的前缀积和后缀积，这个基于子树大小枚举是 $O(n^2)$ 的。但是把一个前缀和一个后缀卷起来得到 $g$ 的复杂度又炸到了 $O(n^2 \log n)$（基于 FFT）。但是没有关系，我们发现我们只关心 $g(v,*)$ 的前 $\text{siz}_v$ 项，于是暴力卷积复杂度是 $O(\sum \text{siz}_v^2) \le O(n^2)$ 的，所以就对了。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int P = 1e4 + 7;
struct Edge {
	int to, next;
} e[405];
int head[205], len;
void Insert(int u, int v) {
	e[++len] = { v, head[u] };
	head[u] = len;
}
int n, T;
int cp, cq, wp;
int siz[205];
void FindCent(int u, int fa) {
	int w = 0;
	siz[u] = 1;
	for (int i = head[u]; i; i = e[i].next) {
		int v = e[i].to;
		if (v == fa) continue;
		FindCent(v, u);
		w = max(w, siz[v]);
		siz[u] += siz[v];
	}
	w = max(w, n - siz[u]);
	if (!cp || w < wp) {
		cp = u, wp = w;
		cq = 0;
	}
	else if (w == wp) cq = u;
}
ll f[205][205], t[205];
int p[205], psz[205], cnt;
ll pf[205][205], pg[205][205], sg[205][205];
void DFS(int u, int fa) {
	int s = 0; f[u][0] = 1;
	for (int i = head[u]; i; i = e[i].next) {
		int v = e[i].to;
		if (v == fa) continue;
		DFS(v, u);
		for (int j = 0; j <= s + siz[v]; j++) t[j] = 0;
		for (int j = s; j >= 0; j--) {
			for (int k = siz[v]; k >= 0; k--) {
				(t[j + k] += f[u][j] * f[v][k]) %= P;
			}
		}
		for (int j = 0; j <= s + siz[v]; j++) f[u][j] = t[j];
		s += siz[v];
	}
	for (int i = siz[u]; i; i--) f[u][i] = f[u][i - 1];
	f[u][0] = 1;
}
int main() {
	scanf("%d", &T);
	for (int tid = 1; tid <= T; tid++) {
		scanf("%d", &n);
		for (int i = 1, u, v; i < n; i++) {
			scanf("%d%d", &u, &v);
			Insert(u, v); Insert(v, u);
		}
		FindCent(1, 0);
		if (cq) {
			DFS(cp, cq), DFS(cq, cp);
			ll ans = 0;
			for (int i = 1; i <= n; i++) (ans += f[cp][i] * f[cq][i] % P) %= P;
			printf("Case %d: %lld\n", tid, ans);
		}
		else {
			FindCent(cp, 0);
			ll ans = 1;
			for (int i = head[cp]; i; i = e[i].next) {
				int v = e[i].to;
				DFS(v, cp);
				ll s = 0;
				for (int j = 0; j <= siz[v]; j++) (s += f[v][j]) %= P;
				ans = ans * s % P;
			}
			cnt = 0;
			for (int i = head[cp]; i; i = e[i].next) {
				int v = e[i].to;
				p[++cnt] = v; psz[cnt] = siz[v];
				for (int j = 0; j <= siz[v]; j++) pf[cnt][j] = f[v][j];
			}
			pg[0][0] = 1, sg[cnt + 1][0] = 1;
			for (int i = 1, s = 0; i <= cnt; i++) {
				for (int j = 0; j <= s; j++) {
					for (int k = 0; k <= psz[i]; k++) {
						(pg[i][j + k] += pg[i - 1][j] * pf[i][k] % P) %= P;
					}
				}
				s += psz[i];
			}
			for (int i = cnt, s = 0; i >= 1; i--) {
				for (int j = 0; j <= s; j++) {
					for (int k = 0; k <= psz[i]; k++) {
						(sg[i][j + k] += sg[i + 1][j] * pf[i][k] % P) %= P;
					}
				}
				s += psz[i];
			}
			for (int i = 1; i <= cnt; i++) {
				memset(t, 0, sizeof(t));
				for (int j = 0; j <= psz[i]; j++) {
					for (int k = 0; k <= j; k++) {
						t[j] += pg[i - 1][k] * sg[i + 1][j - k] % P;
					}
					t[j] %= P;
				}
				for (int j = 1; j <= psz[i]; j++) t[j] = (t[j] + t[j - 1]) % P;
				for (int j = 1; j <= psz[i]; j++) ans = (ans - pf[i][j] * t[j - 1] % P + P) % P;
			}
			printf("Case %d: %lld\n", tid, ans);
			memset(pg, 0, sizeof(pg)); memset(sg, 0, sizeof(sg));
			memset(pf, 0, sizeof(pf)); memset(psz, 0, sizeof(psz)); memset(p, 0, sizeof(p));
		}
		cp = cq = wp = 0;
		memset(head, 0, sizeof(head)), len = 0;
		memset(f, 0, sizeof(f));
	}
	return 0;
}
```
