# P9189 [USACO23OPEN] Custodial Cleanup Solution

## 题目描述

有 $N$ 个点和 $M$ 条边。

每一个节点有一个检查 $c_i$、节点中的钥匙 $s_i$，和最后留在此节点中的钥匙 $f_i$。

当我们拥有值为 $c_i$ 的钥匙时我们可以到达 $i$ 号点。特殊的，$1$ 号点不管有没有钥匙都能到达。

在一个点内，我们可以捡起点内的钥匙，同时，也可以将任意数量的钥匙放在这个点内。

我们要判断有没有可行方案让 $i\in[1,N]$ 号点内的钥匙为 $f_i$。

## 解题思路

我们先想怎么拿钥匙，这个问题就是一个人从 $1$ 号节点出发，走到能走的节点拿钥匙再走新的能走的节点，可以用搜索解决。

但是这里有一个问题，例如：我们在去 $2$ 号的时候发现 $2$ 号的检查我们过不去，于是去了 $3$  号，这时我们在 $3$ 号拿到了去 $2$ 号所需的钥匙，可是我们已经不会再去 $2$ 号了。

我们需要保证每个能访问的节点都能被访问到，也就是说我们要记住之前访问不到的节点，在拿到该节点对应的钥匙后去访问它。这样，拿钥匙就解决了。



我们再考虑放钥匙的问题。

在放钥匙的时候，我们每放一个钥匙就会多一种检查我们过不去，这个问题很麻烦。

我们不妨尝试逆向思考，把**正序放钥匙**变成**逆序拿钥匙**，我们可以把目标状态 $f_i$ 设为 $i$ 号点拥有的钥匙。

接下来我们就要考虑在哪一个点最后放钥匙。从题目中得知 $1$ 号点是等同于没有检查的，那么最后放 $1$ 号点的钥匙肯定是最优的。

这里还有两个细节：

1. 在真正的拿钥匙时，检查等于拥有的钥匙时是不可能走进去的，但是在放钥匙时我们是进得去的。
2. 在拿钥匙时，有些节点我们时不能到达的，但在逆序拿钥匙时有可能到达，我们不能到达这部分节点。

最后如果有放钥匙时走不到且 $s_i\not=f_i$ 的点答案就是 `NO`。

## 程序

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

const int NR = 1e5 + 5;
int n;
int c[NR], s[NR], f[NR];
vector<int> mp[NR];

int k[NR];
bool flg[NR];
bool vis[NR], ca[NR];
vector<int> p[NR];

/*
k[i]: 本次bfs要从i号房拿（往i号房放）的钥匙
flg[i]: 本次bfs手中是否有颜色 i 的钥匙
vis[i]: 本次bfs是否走到过
ca[i] (cannot arrive): 拿钥匙时无法到达
p[i][j]: 本次bfs之前遇到过需要颜色 i 钥匙但是当时没有的节点
*/

void global_reset() {
	for (int i=1; i<=n; i++)
		mp[i].clear();
}

void bfs_reset() {
	for (int i=1; i<=n; i++) {
		p[i].clear();
		flg[i] = vis[i] = 0;
	}
}

void take_key() {
	queue<int> q;
	int u;
	
	q.push(1);
	vis[1] = true;
	
	while (!q.empty()) {
		u = q.front(), q.pop();
		
		if (!flg[k[u]]) {
			flg[k[u]] = true;
			for (int v : p[k[u]]) {
				if (vis[v])
					continue;
				vis[v] = true;
				q.push(v);
			}
			p[k[u]].clear();
		}
		
		for (int v : mp[u]) {
			if (vis[v])
				continue;
			
			if (flg[c[v]]) {
				vis[v] = true;
				q.push(v);
			}
			else
				p[c[v]].emplace_back(v);
		}
	}
	
	for (int i=1; i<=n; i++)
		ca[i] = !vis[i];
}

bool put_key() {
	queue<int> q;
	int u;
	
	q.push(1);
	vis[1] = true;
	
	while (!q.empty()) {
		u = q.front(), q.pop();
		
		if (!flg[k[u]]) {
			flg[k[u]] = true;
			for (int v : p[k[u]]) {
				if (vis[v])
					continue;
				vis[v] = true;
				q.push(v);
			}
			p[k[u]].clear();
		}
		
		for (int v : mp[u]) {
			if (vis[v] || ca[v])
				continue;
			
			//由于是倒着走的，所以当检查等于目标的时候时可以走的
			if (c[v] == k[v]) {
				vis[v] = true;
				q.push(v);
			}
			else if (flg[c[v]]) {
				vis[v] = true;
				q.push(v);
			}
			else
				p[c[v]].emplace_back(v);
		}
	}
	
	for (int i=1; i<=n; i++)
		if (!vis[i] && s[i] != f[i])
			return 0;
	return 1;
}

void solve() {
	int m, u, v;
	bool ans;
	
	cin >> n >> m;
	for (int i = 1; i <= n; i++)
		cin >> c[i];
	for (int i = 1; i <= n; i++)
		cin >> s[i];
	for (int i = 1; i <= n; i++)
		cin >> f[i];
	while (m--) {
		cin >> u >> v;
		mp[u].emplace_back(v);
		mp[v].emplace_back(u);
	}
	
	for (int i=1; i<=n; i++)
		k[i] = s[i];
	bfs_reset();
	take_key();
	
	for (int i=1; i<=n; i++)
		k[i] = f[i];
	bfs_reset();
	ans = put_key();
	
	puts(ans? "YES" : "NO");
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	
	int T;
	
	cin >> T;
	while (T--) {
		solve();
		global_reset();
	}
	return 0;
}

```
