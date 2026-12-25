## $\text{Task}$

题目链接：[[WC2021] 括号路径](https://www.luogu.com.cn/problem/P7323)

对原题意做一定转换，以便更好地发现性质：

$n$ 个点 $m$ 条边的无向图，每条边上有括号，括号有类型（共 $k$ 种）且不分左右方向（即每个括号在匹配时既能用作左括号，也可以用作右括号），求经过合法括号路径可达的**无序点对** $(x,y)$（$x\not=y$）的数量。

## $\text{Solution}$

题目所求图上的信息，显然对合法括号序列路径做**判定类问题**是不现实的，考虑转换问题。

容易发现两点性质：

1. **双向性**：若 $a\rightarrow b$ 的路径合法，则 $b\rightarrow a$ 的路径合法。
2. **传递性**：若 $a\rightarrow b$ 的路径合法且 $b\rightarrow c$ 的路径合法，则 $a\rightarrow c$ 的路径合法。

证明是显然的。根据以上性质可以想到，将两两可达的点对维护为一个集合，此时合法括号序列的判定问题可以转换为**连通性问题**用集合合并维护。

接下来的问题是两个集合在什么情况下可以合并。考虑最简单的两点合并：

- 若存在边 $(a,b,w)$ 和边 $(b,c,w)$，则点对 $(a,c)$ 可以合并到同一集合。

结合**传递性**可以扩展到集合形式：

- 若集合 $A,B$ 之间存在边权为 $w$ 的边，且集合 $B,C$ 之间亦存在边权为 $w$ 的边，则集合 $A,C$ 可以合并到同一集合。

至此问题解决。在实现中，使用并查集维护连通性信息，同时对于每个集合 $S$ 维护其边权为 $w$ 的边连接的点 $v$，若存在多个 $v$ 与 $S$ 之间有边权为 $w$ 的边，则它们可以合并。集合信息的维护，启发式合并即可。

## $\text{Code}$

```c++
#include <bits/stdc++.h>
using namespace std;

const int N = 3e5+10;
typedef long long LL;

struct Node {
	int u, v;
	Node(int u, int v): u(u), v(v) {}
};
queue<Node> q;
map<int, int> e[N];
int n, m, k, ds[N], sz[N];

int find(int x) {
	return ds[x] < 0 ? x : ds[x] = find(ds[x]);
}

void merge(int u, int v) {
	u = find(u), v = find(v);
	if (u == v) return;
	if (e[u].size() < e[v].size()) swap(u, v);
	for (auto it : e[v]) {
		if (e[u][it.first]) {
			q.push(Node(e[u][it.first], it.second));
		} else {
			e[u][it.first] = it.second;
		}
	}
	ds[v] = u;
	e[v].clear();
}

int main() {
	scanf("%d%d%d", &n, &m, &k);
	for (int i = 0; i <= n; i++) ds[i] = -1;
	for (int i = 1; i <= m; i++) {
		int u, v, w;
		scanf("%d%d%d", &u, &v, &w);
		swap(u, v);
		if (e[u][w]) q.push(Node(e[u][w], v));
		else e[u][w] = v;
	}
	while (!q.empty()) {
		Node x = q.front();
		q.pop();
		merge(x.u, x.v);
	}
	for (int i = 1; i <= n; i++) sz[find(i)]++;
	LL rst = 0;
	for (int i = 1; i <= n; i++) {
		rst += (LL)sz[i]*(sz[i]-1)/2;
	}
	printf("%lld", rst);
	
	return 0;
} 
```
