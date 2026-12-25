考虑 SG 定理。

我们意图去处理每个节点对应子树的 SG 值。

我们这样看：就是对于每个节点而言如果去掉的是根，我们会发现：此时剩余局面的 SG 值就是他儿子子树的 SG 值的异或和。

这个时候我们去考虑子树内去掉一个结点的时候对应的 SG 值应当是什么。

这样看：![](https://cdn.luogu.com.cn/upload/image_hosting/ia7opjmm.png)

橙色部分子树 SG 异或和即为所求。

所以我们需要对子树内所有这样的异或和进行处理。

发现我们要维护一个数据结构使得能够处理：全局 XOR 修改，全局 MEX，数据结构间合并。

发现 Trie 可以做到这个。

具体地，我们先得到儿子子树 SG 异或和 $S$，然后对于每个儿子 $v$ 对应的 Trie 树，全局异或上 $S\oplus SG_v$，合并所有儿子，最后加入 $S$ 进入子树。

这个得到的 Trie 树上的 MEX 即为所求 SG 值。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct node {
	int vis[2];
	int siz, nd, tag;
};

void solve() {
	int n, m; cin >> n >> m;
	vector<vector<int> > G(n + 1);
	for(int i = 1; i <= m; i++) {
		int u, v; cin >> u >> v;
		G[u].push_back(v), G[v].push_back(u);
	} vector<int> vis(n + 1), sg(n + 1);
	vector<node> trie(n * 32); int num = 0;
	vector<int> rt(n + 1);
	auto pushdown = [&](int x, int dep) -> void {
		if(trie[x].tag) {
			if(trie[x].vis[0]) trie[trie[x].vis[0]].tag ^= trie[x].tag;
			if(trie[x].vis[1]) trie[trie[x].vis[1]].tag ^= trie[x].tag;
			if(trie[x].tag & (1 << dep)) swap(trie[x].vis[0], trie[x].vis[1]);
			trie[x].tag = 0;
		}
	};
	auto pushup = [&](int x) -> void { trie[x].siz = trie[trie[x].vis[0]].siz + trie[trie[x].vis[1]].siz; };
	auto ins = [&](auto &&self, int &x, int v, int dep) -> void {
		if(!x) x = ++num; if(dep == -1) { trie[x].siz = 1; return; }
		pushdown(x, dep);
		if(v & (1 << dep)) self(self, trie[x].vis[1], v, dep - 1);
		else self(self, trie[x].vis[0], v, dep - 1);
		pushup(x);
	};
	auto merge = [&](auto &&self, int x, int y, int dep) -> int {
		if(!x || !y) return x | y;
		pushdown(x, dep), pushdown(y, dep);
		trie[x].vis[0] = self(self, trie[x].vis[0], trie[y].vis[0], dep - 1);
		trie[x].vis[1] = self(self, trie[x].vis[1], trie[y].vis[1], dep - 1);
		if(dep != -1) pushup(x); return x;
	};
	auto query = [&](auto &&self, int x, int dep) -> int {
		if(!x) return 0; pushdown(x, dep);
		if(trie[trie[x].vis[0]].siz < (1 << dep)) return self(self, trie[x].vis[0], dep - 1);
		else return self(self, trie[x].vis[1], dep - 1) | (1 << dep);
	};
	auto dfs = [&](auto &&self, int u, int fa) -> void {
		int S = 0; vis[u] = 1;
		for(auto v : G[u]) {
			if(v == fa) continue;
			self(self, v, u); S ^= sg[v];
		}
		for(auto v : G[u]) {
			if(v == fa) continue;
			trie[rt[v]].tag ^= (S ^ sg[v]);
			rt[u] = merge(merge, rt[u], rt[v], 20);
		} ins(ins, rt[u], S, 20);
		sg[u] = query(query, rt[u], 20);
	};
	int ans = 0;
	for(int i = 1; i <= n; i++)
		if(!vis[i]) dfs(dfs, i, 0), ans ^= sg[i];
	if(ans) cout << "Alice\n";
	else cout << "Bob\n";
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
