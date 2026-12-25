这题可以莫队。

我们记第 $i$ 个节点的 dfn 序为 $D_i$，子树大小为 $sz_i$，由于一棵树的子树在 dfs 序上是一个连续段，所以 $i$ 的子树的所有节点都在 $[D_i,D_i+sz_i)$ 上。

接下来就比较简单了，莫队在 dfs 序上移动左右端点，可以考虑对于每种颜色的出现次数开个桶，然后维护每种颜色出现次数的种类数就可以了。

转移时稍微有点复杂，但是只要想明白了就能写出来。

复杂度 $O(m\sqrt n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 200010; int a[N], n, q, k;
struct Query {int id, l, r, k;} Q[N]; int in[N];
bool cmp(Query a, Query b) {return (in[a.l] != in[b.l]) ? (in[a.l] < in[b.l]) : ((in[a.l] & 1) ? a.r < b.r : a.r > b.r);}
vector<int> e[N]; int sz[N], D[N], d[N], tot;
void dfs(int u, int fa) {
//	cout << "u = " << u << ' ' << fa << ' ' << tot << '\n';
	sz[u] = 1; D[++tot] = u; d[u] = tot;
	for(int v: e[u]) {
		if(v == fa) continue;
		dfs(v, u); sz[u] += sz[v];
	}
}
int g[N], G[N], base, L[N], R[N], B, to[N], cnt[N], now;
void Add(int x) {
	if(g[x]) {
		cnt[g[x]]--;
		if(!cnt[g[x]]) now--;
	}
	g[x]++;
	if(!cnt[g[x]]) now++;
	cnt[g[x]]++;
}
void Del(int x) {
	cnt[g[x]]--;
	if(!cnt[g[x]]) now--;
	g[x]--;
	if(g[x]) {
		if(!cnt[g[x]]) now++;
		cnt[g[x]]++;
	}
}
int b[N];
int main() {
	ios::sync_with_stdio(0); cin >> n;
	for(int i = 1; i <= n; i++) {
		int f; cin >> a[i] >> f;
//		cout << i + 1 << ' ' << f << '\n';
		if(i > 1) e[f].push_back(i); e[i].push_back(f);
	}
	dfs(1, 0); base = sqrt(n); for(int i = 1; i <= n; i++) in[i] = (i + base - 1) / base; int ans = 0;
	for(int i = 1; i <= n; i++) Q[i].l = d[i], Q[i].r = d[i] + sz[i] - 1, Q[i].id = i; int l = 1, r = 0; sort(Q + 1, Q + 1 + n, cmp);
	for(int i = 1; i <= n; i++) {
		while(r < Q[i].r) Add(a[D[++r]]);
		while(l > Q[i].l) Add(a[D[--l]]);
		while(r > Q[i].r) Del(a[D[r--]]);
		while(l < Q[i].l) Del(a[D[l++]]);
		if(now == 1) ans++;
	}
	cout << ans;
	return 0;
}
```
