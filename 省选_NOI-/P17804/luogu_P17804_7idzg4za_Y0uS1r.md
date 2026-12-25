~~呃啊，居然是版本树，而不是主席树。~~

考虑离线，建出版本树。很显然只需要维护每个版本的并查集数组，我们直接在版本树上 dfs，然后离开的时候撤销修改，由于每个版本上至多有一个修改，所以给并查集加上按秩合并就是 $\mathcal O(n+m\log n)$ 的。

注意这个题的并查集有点特别，因为你需要处理**离开**和**删除**。所以我们就不能直接在原点上并查集，因为删除一个点会修改儿子的父亲。所以我们考虑把原点全都放到叶子节点上，也就是一开始建立 $n$ 个虚点，原点 $i$ 的父亲指向虚点 $i+n$，然后每次操作都保证所有原点始终处于叶子节点就行，这样子删除一个点就不会影响任何点的父亲。

:::success
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e6 + 6; int n, m, fa[N], sz[N], cnt, ans[N];
struct Op { int tp, u, v; } op[N], stk[N<<2]; vector <int> e[N];
int Find(int x) { return (!fa[x] || x == fa[x]) ? fa[x] : Find(fa[x]); }
inline void Combine(int u, int v) {
	u = Find(u), v = Find(v); if(!u || !v || u == v) return ;
	if(sz[u] > sz[v]) swap(u, v); stk[++cnt] = {0, u, u}; fa[u] = v, sz[v] += sz[u]; stk[++cnt] = {1, v, -sz[u]};
}
inline void clz(int u) { int f_u = Find(u); if(!f_u) return ; stk[++cnt] = {0, u, fa[u]}, fa[u] = 0, stk[++cnt] = {1, f_u, 1}; sz[f_u]--; }
inline void leave(int u, int v) { int f_u = Find(u); v = Find(v); if(!f_u || !v || f_u == v) return; stk[++cnt] = {1, f_u, 1}, stk[++cnt] = {1, v, -1}, stk[++cnt] = {0, u, fa[u]}; fa[u] = v, sz[f_u]--, sz[v]++; }
void dfs(int u) {
	int stamp = cnt;
	if(op[u].tp == 1) Combine(op[u].u, op[u].v);
	else if(op[u].tp == 2) clz(op[u].u);
	else if(op[u].tp == 3) leave(op[u].u, op[u].v);
	else if(op[u].tp == 4) { int f_u = Find(op[u].u), f_v = Find(op[u].v); if(f_u && f_v && f_u == f_v) ans[u] = 1; else ans[u] = 0; }
	else ans[u] = sz[Find(op[u].u)];
	for(auto v : e[u]) dfs(v);
	while(cnt > stamp) {
		auto o = stk[cnt--];
		if(!o.tp) fa[o.u] = o.v; else sz[o.u] += o.v;
	}
}
int main() {
	scanf("%d%d", &n, &m); for(int i = 1; i <= n; i++) fa[i] = i + n, fa[i+n] = i + n, sz[i+n] = 1;
	for(int i = 1; i <= m; i++) {
		int k, o; scanf("%d%d%d", &o, &k, &op[i].u); e[k].push_back(i); op[i].tp = o;
		if(o == 1 || o == 3 || o == 4) scanf("%d", &op[i].v);
	}
	dfs(0); for(int i = 1; i <= m; i++) if(op[i].tp == 4) { if(ans[i]) printf("Yes\n"); else printf("No\n"); } else if(op[i].tp == 5) printf("%d\n", ans[i]);
	return 0;
}
```
