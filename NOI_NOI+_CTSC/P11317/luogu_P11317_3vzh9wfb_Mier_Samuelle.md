手玩可知，对于一个固定的根，只需进行一次长链剖分，找出 $k$ 个边权和最大的长链，累加即为答案。

接下来考虑换根。当根节点从 $u$ 移动到儿子 $v$ 时，只有 $v$ 子树内最长的长链，和 $v$ 子树外最短的长链发生了变化。用 multiset 维护前 $k$ 大的边权和，每次换根时把这两条链的边权和拿出来修改即可。修改次数是 $O(1)$ 的，复杂度 $O(n \log n)$。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 1e5 + 10;
vector <pair<int, int>> adj[MAXN];
int f[MAXN], t[MAXN], idx[MAXN], g[MAXN], h[MAXN], ans[MAXN], n, k, sum;
multiset <int> s1, s2;
void del(int x){
	if (s1.find(x) != s1.end()){
		s1.erase(s1.find(x));
		sum -= x;
		if (s1.size() < k && !s2.empty()){
			auto it = s2.rbegin();
			s1.insert(*it);
			sum += *it;
			s2.erase(s2.find(*it));
		}
	}
	else if (s2.find(x) != s2.end()){
		s2.erase(s2.find(x));
	}
	return;
}
void add(int x){
	s1.insert(x);
	sum += x;
	if (s1.size() > k){
		auto it = s1.begin();
		s2.insert(*it);
		sum -= *it;
		s1.erase(s1.find(*it));
	}
	return;
}
void dfs1(int u, int p){
	for (auto [v, w] : adj[u]){
		if (v == p){
			continue;
		}
		dfs1(v, u);
		if (f[v] + w > f[u]){
			g[u] = f[u];
			f[u] = f[v] + w;
			idx[u] = v;
		}
		else if (f[v] + w > g[u]){
			g[u] = f[v] + w;
		}
	}
	return;
}
void init(int u, int p){
	for (auto [v, w] : adj[u]){
		if (v == p){
			continue;
		}
		if (v != idx[u]){
			add(f[v] + w);
		}
		init(v, u);
	}
	return;
}
void dfs2(int u, int p){
	for (auto [v, w] : adj[u]){
		if (v == p){
			continue;
		}
		h[v] = h[u] + w;
		if (idx[u] == v){
			h[v] = max(h[v], g[u] + w);
		}
		else{
			h[v] = max(h[v], f[u] + w);
		}
		dfs2(v, u);
	}
	return;
}
void dfs3(int u, int p){
	for (auto [v, w] : adj[u]){
		if (v == p){
			continue;
		}
		del(f[v] + w);
		del(h[v] - w);
		add(f[v]);
		add(h[v]);
		ans[v] = sum;
		dfs3(v, u);
		add(f[v] + w);
		add(h[v] - w);
		del(f[v]);
		del(h[v]);
	}
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> k;
	for (int i = 1; i < n; i++){
		int u, v, w;
		cin >> u >> v >> w;
		adj[u].push_back({v, w});
		adj[v].push_back({u, w});
	}
	dfs1(1, 0);
	add(f[1]);
	init(1, 0);
	ans[1] = sum;
	dfs2(1, 0);
	dfs3(1, 0);
	for (int i = 1; i <= n; i++){
		cout << ans[i] << "\n";
	}
	return 0;
}
```

:::
