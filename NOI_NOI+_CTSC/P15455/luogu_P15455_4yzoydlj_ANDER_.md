**考察：Kruskal 重构树。**

首先找出 MST，化为树上问题。

接着需要把问题放到 Kruskal 的过程中，枚举边，拆贡献，注意到这一步比较困难。

考虑由 $(u,v)$ 合并的联通块分别为 $S,T$，则对于任意的 $v' \isin T$，我们发现边 $(u,v)$ 给 $v'$ 的贡献均为 $|S| \times t$，其中 $t$ 是在原 MST 上删除边 $(u,v)$ 后，对应的 $u$ 所在的连通块的大小。

考虑为什么是这个数。我们现在想要的是对于 $\displaystyle\sum_{i = 1}^ND(i,v')$ 中，边 $(u,v)$ 造成的联通块 $S$ 的贡献。

首先，对于连通块 $S$ 中的点，在拓展出 $S$ 前，一定走完了 $S$ 中的所有点。这是因为 $S$ 中的边权总小于 $(u,v)$ 的边权。

对于 MST 子联通块中的其他点，拓展到 $(u,v)$ 之前必然拓展到了 $u$，也必然拓展了 $S$ 中的所有节点。其余走过的点的贡献，合并 $S,T$ 之后会计算。

对于 MST 另一个子联通块中的点，走不到 $(u,v)$。

所以为 $|S|\times t$。

时间复杂度 $O(M\log M)$。

::::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
// #define MSOD

using namespace std;
using ll = long long;

const int N = 3e5 + 5, M = 6e5 + 5;

int n, m, q;
int fa[N + M], fa1[N], cnt[N + M], siz[N];
ll ans[N + M];
vector<int> MST[N], kru[N + M];
struct E {
	int u, v, w;
	friend bool operator < (E x, E y) {
		return x.w < y.w;
	}
} e[M];
int fnd(int x) {
	return (x == fa[x] ? x : fa[x] = fnd(fa[x]));
}
void init(int u, int d) {
	siz[u] = 1, fa1[u] = d;
	for(auto v : MST[u]) {
		if(v != d) init(v, u), siz[u] += siz[v];
	}
	return;
}
void calc(int u, int d) {
	for(auto v : kru[u]) {
		if(v != d) {
			ans[v] += ans[u];
			calc(v, u);
		}
	}
	return;
}
void TEST() {
	cin>>n>>m>>q;
	for(int i = 1 ; i <= m ; i ++) cin>>e[i].u>>e[i].v>>e[i].w;
	sort(e + 1, e + m + 1);
	iota(fa + 1, fa + n + 1, 1);
	for(int i = 1 ; i <= m ; i ++) {
		int fu = fnd(e[i].u), fv = fnd(e[i].v);
		if(fu != fv) {
			fa[fu] = fv;
			MST[e[i].u].push_back(e[i].v);
			MST[e[i].v].push_back(e[i].u);
		}
	}
	init(1, 0);
	iota(fa + 1, fa + n + 1, 1);
	fill(cnt + 1, cnt + n + 1, 1);
	int tot = n;
	for(int i = 1 ; i <= m ; i ++) {
		int fu = fnd(e[i].u), fv = fnd(e[i].v);
		if(fu != fv) {
			tot ++;
			cnt[tot] = cnt[fu] + cnt[fv];
			fa[tot] = fa[fu] = fa[fv] = tot;
			kru[tot].push_back(fu), kru[tot].push_back(fv);
			int szu = (fa1[e[i].u] == e[i].v ? siz[e[i].u] : n - siz[e[i].v]);
			int szv = (fa1[e[i].u] == e[i].v ? n - siz[e[i].u] : siz[e[i].v]);
			ans[fv] += (ll)szu * cnt[fu];
			ans[fu] += (ll)szv * cnt[fv];
		}
	}
	calc(tot, 0);
	while(q --) {
		int u;
		cin>>u;
		cout<<ans[u]<<endl;
	}
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::
