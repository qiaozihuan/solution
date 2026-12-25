神仙题，跪下了。

首先考虑树是菊花图怎么做。很显然先钦定一个顶点，把该顶点和离该顶点只有一条棱的点全加进去，然后去考虑把离该顶点两条棱的点作为根，不断扩展。

然后思考这个做法如何扩展到一般的树。可以注意到，如果把两个点编号的异或作为两个点之间棱的权值，那么一共有 $n$ 种不同的权值，每种权值的棱有 $2^{n-1}$ 条。

然后分析超立方体的结构，自然是每个顶点恰好连出每种权值的棱各一条。

那么，我们上面的做法可以搬过来吗？

我们可以发现，如果存在两条相邻的棱 $x \leftrightarrow y \leftrightarrow z$，因为 $x \neq z$，所以两条棱的权值不会相等。所以 $x$ 为根和 $z$ 为根时，$y$ 必不会出现在目标树上相同的位置上。那么由于 $y$ 的邻点有 $n$ 个，且这 $n$ 个邻点为根，$y$ 的位置两两不同，所以 $y$ 所在的每条棱都会被覆盖且恰被覆盖一次。

由此我们就证出来了，按照上面的方式选根可以覆盖超立方体上的每条棱，不重不漏。

所以我们只要给树上的边进行赋权，然后找根硬构造就可以了。具体地，根据 dfs 搜到的顺序给边赋权，求出每个点和根的异或，然后把根跑出来就可以了。

神题，我懂得欣赏。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, val[1 << 17], dep[1 << 17], ind;
bool vis[1 << 17];
vector<int> G[1 << 17], rt;
void dfs(int u, int fa){
	for (auto v : G[u]){
		if (v == fa)
			continue;
		val[v] = (1 << ind);
		++ind;
		dep[v] = dep[u] ^ val[v];
		dfs(v, u);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++){
		int u, v;
		cin >> u >> v;
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	dfs(0, -1);
//	for (int i = 0; i <= n; i++)
//		cout << dep[i] << " ";
//	cout << "\n";
	cout << (1 << n - 1) << "\n";
	for (int i = 0; i < (1 << n); i++){
		if (!vis[i]){
			vis[i] = 1;
			for (int j = 0; j <= n; j++){
				vis[i ^ (1 << j)] = 1;
			}
			rt.emplace_back(i);
		}
	}
	for (auto r : rt){
		for (int i = 0; i <= n; i++)
			cout << (r ^ dep[i]) << " ";
		cout << "\n";
	}
	return 0;
}
```
