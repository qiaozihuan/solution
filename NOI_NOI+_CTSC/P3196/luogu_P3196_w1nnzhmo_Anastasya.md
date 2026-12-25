注意到题目中的一个限制条件：**不会有超过 $3$ 个点的环**。

众所周知一个图是弦图当且仅当**图中不存在点数 $\geq 4$ 的无弦环**，这条件给的就差把**图是弦图**这几个字贴脸上了。

再结合一下题意，这道题就变成了求 $\chi(G)$。而众所周知**弦图的色数等于最大团大小**，因此又变成了求**弦图最大团大小**。

于是你只需要求出完美消除序列，再从左到右对每一个点找它的邻居在完美消除序列中**是否在它右侧**，根据完美消除序列的性质，如果在它右侧就说明它和后面的点**构成了一个团**，那么团大小 $+1$。最后对每一个点的计数取个最大值就是答案。

复杂度就是 $O(n+m)$。
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios :: sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr)
using namespace std;;
constexpr int N = 13789;

vector<int> graph[N];

void add_edge(int u, int v){
	graph[u].push_back(v);
	graph[v].push_back(u);
}

int peo[N], pos[N], w[N];
bool in[N], vis[N];

int MCS(int n){
	int ans = 0, maxw = 0, cur = n;
	vector<vector<int>> b(n + 1);
	for (int i = 1; i <= n; i++) b[0].push_back(i);
	
	while(cur >= 1){
		while(b[maxw].empty()) --maxw;
		
		int v = b[maxw].back();
		b[maxw].pop_back();
		
		if(in[v] || w[v] != maxw) continue;
		peo[cur] = v, pos[v] = cur--;
		in[v] = 1;
		
		for (int u : graph[v]){
			if(!in[u]){
				++w[u];
				b[w[u]].push_back(u);
				maxw = max(maxw, w[u]);
			}
		}
	}
	
	for (int i = 1; i <= n; i++){
		int v = peo[i], cnt = 1;
		for (int u : graph[v]) cnt += (pos[u] > i); 
		ans = max(ans, cnt);
	}
	return ans;
}

signed main(){
	LoveCyrene;
	int n, m; cin >> n >> m;
	for (int i = 1, u, v; i <= m; i++) cin >> u >> v, add_edge(u, v);
	cout << MCS(n);
	return 0;
}
```
