注意到题目中的一个限制条件：**不会有超过 $3$ 个点的环**。

众所周知一个图是弦图当且仅当**图中不存在点数 $\geq 4$ 的无弦环**，这条件给的就差把**图是弦图**这几个字贴脸上了。

再结合一下题意，这道题就变成了求**弦图的最大独立集板子**。

于是你只需要求出完美消除序列，再贪心的从左到右对每一个点找它的邻居有没有被选过，如果都没有选过就计数 $+1$，选到最后得到的显然就是最大独立集。

~~数据范围怎么这么小，建议加强~~
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios :: sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr)
using namespace std;;
constexpr int N = 78 * 13;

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
		int v = peo[i];
		bool A = 1;
		for (int u : graph[v]) if(vis[u]) A = 0; 
		if(A) vis[v] = 1, ++ans;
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
