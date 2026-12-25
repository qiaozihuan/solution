先思考问题：两个 $01$ 串 $A,B$，怎么拼接能使得最终的逆序对数最小？明显地，我们直接计算 $A_0\times B_1$ 与 $A_1\times B_0$ 即可，比较可知应选择 $AB$ 还是 $BA$。

然后将这个问题上树。

考虑拓扑序上看这个问题。我们会发现根一定要比儿子早出现，所以强制将根放在第一个，然后将儿子内部顺序全部取出按照上面的方案排序即可。这个时候无法强制使得根最先出现，那我们直接考虑将根这一个块扩展到使得它按照顺序排序是最早出现的即可。我们就直接先排序儿子，然后一个一个取出合并。

具体可以看代码片段：

```cpp
auto dfs = [&](auto &&self, int u, int fa) -> void {
	node temp = {val[u] == 0, val[u] == 1}; 
	for(auto v : G[u]) {
		if(v == fa) continue;
		if(blk[u].size() < blk[v].size()) swap(blk[u], blk[v]);
		while(!blk[v].empty()) blk[u].push(blk[v].top()), blk[v].pop();
		}
		while(!blk[u].empty() && !(temp < blk[u].top())) {
			auto p = blk[u].top(); blk[u].pop();
			temp.p += p.p, temp.q += p.q;
	} blk[u].push(temp);
};
```

其中，`blk[u]` 是一个堆。我们就可以求出一个子树内的顺序了。

然后知道了上面的内容，求出逆序对个数就是容易的了。

然后考虑合并 Ryan 的树得到的顺序和朋友的树得到的顺序。我们直接预处理 Ryan 的树，然后让朋友的树得到的顺序序列与 Ryan 的做插入排序即可。

于是做到处理一棵树 $O(n\log^2 n)$，插入排序部分做到 $O(\sum m\log n)$。总复杂度 $O(n\log^2 n+\sum (m\log^2 m) + \sum m\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;

int fast_power(int a, int b) {
	int ans = 1; a %= mod;
	while(b) {
		if(b & 1) ans = ans * a % mod;
		a = a * a % mod; b >>= 1;
	}
	return ans;
}

struct node {
	int p, q;
	bool operator < (const node &b) const {
		return p * b.q > q * b.p;
	}
	bool operator > (const node &b) const {
		return p * b.q < q * b.p;
	}
};

void solve() {
	int n; cin >> n;
	vector<vector<int> > G(n + 1);
	vector<int> val(n + 1);
	for(int i = 2; i <= n; i++) {
		int p; cin >> p;
		G[p].push_back(i);
	}
	for(int i = 1; i <= n; i++) cin >> val[i];
	auto make = [&](vector<int> &val, vector<vector<int> > &G) -> pair<int, vector<node> > {
		int n = val.size(); vector<priority_queue<node, vector<node>, greater<node> > > blk(n);
		auto dfs = [&](auto &&self, int u, int fa) -> int {
			node temp = {val[u] == 0, val[u] == 1}; int sum = 0;
			for(auto v : G[u]) {
				if(v == fa) continue;
				sum += self(self, v, u);
				if(blk[u].size() < blk[v].size()) swap(blk[u], blk[v]);
				while(!blk[v].empty()) blk[u].push(blk[v].top()), blk[v].pop();
			}
			while(!blk[u].empty() && !(temp < blk[u].top())) {
				auto p = blk[u].top(); blk[u].pop();
				sum += temp.q * p.p; temp.p += p.p, temp.q += p.q;
			} blk[u].push(temp); return sum;
		}; int S = dfs(dfs, 1, 0);
		vector<node> vec;
    int s = 0;
    while(!blk[1].empty()) {
      auto p = blk[1].top(); blk[1].pop();
      S += s * p.p; s += p.q;
      vec.push_back(p);
    }
		return {S, vec};
	}; 
	auto [ans1, vec1] = make(val, G);
	auto pre = vec1;
	for(int i = 1; i < pre.size(); i++)
		pre[i].p += pre[i - 1].p, pre[i].q += pre[i - 1].q;
	int lst = 0;
	int q; cin >> q;
	while(q--) {
		int m; cin >> m;
		vector<vector<int> > g(m + 1); vector<int> vv(m + 1);
		for(int i = 2; i <= m; i++) {
			int p; cin >> p;
			g[p].push_back(i);
		}
		for(int i = 1; i <= m; i++) cin >> vv[i];
		for(int i = 1; i <= m; i++) (vv[i] += fast_power(lst, i)) %= 2;
		auto [ans2, vec2] = make(vv, g);
		int ans = ans1 + ans2;
		for(auto p : vec2) {
			int d = upper_bound(vec1.begin(), vec1.end(), p) - vec1.begin() - 1;
			if(!~d) ans += p.q * pre.back().p;
			else ans += p.p * pre[d].q + p.q * (pre.back().p - pre[d].p);
		} cout << (lst = ans) << '\n';
	}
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
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
