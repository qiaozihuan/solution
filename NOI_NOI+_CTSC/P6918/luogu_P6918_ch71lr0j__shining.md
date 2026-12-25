# [题目传送门](https://www.luogu.com.cn/problem/P6918)

## 题意

这题就是让我们求最小的总代价。

## 思路

首先，我们可以很方便地求出总部到每个分部的最短路，再通过将边反向求出每个分部到总部的最短路。

记 $d_i$ 为分部 $i$ 到总部和总部到分部 $i$ 的两条最短路长度之和。

则接下来的任务就是将 $d_1,d_2$ ... $d_b$ 分成 $s$ 组，每组的代价为：$sum_d$  $\times$ ($s_{size}-1$)。

将 $d$ 从小到大排序，显然一定存在一个最优划分方案，其中每组的所有元素都是排完序后连续的一段（可以使用调整法证明）。

考虑动态规划做法，定义 $f_{i,j}$ 表示前 $i$ 个元素被划分成 $j$ 段的最小代价，状态转移方程为 
$$f_{i,j}=\min(f_{k,j-1}+(d_{k+1}+...+d_i)\times(i-k))$$

时间复杂度 $O(n^3)$。但是注意到，在最优解中，$d$ 从小到大依次划分所得到的段的长度一定是单调不增的，则上述 $\texttt{DP}$ 转移中 $k$ 的最优取值一定在 $[i-i/j,i)$ 之间，于是时间复杂度就是$O(n^2(1/1+1/2+1/3+...+1/n)) =O(n^2\log n)$，可以通过本题。

## 代码

```cpp
#include <iostream>
#include <algorithm>
#include <cstring>
#include <vector>
#include <cstdio>
#include <queue>
#include <cmath>
#define int long long
using namespace std;
int n, b, s, m;
const int N = 5005;
queue<int> q;
bool vis[N];
vector<pair<int, int> > g[N], h[N];
int d[N], d1[N], d2[N], sum[N], f[N][N];
void dijkstra(int x) 
{
	priority_queue<pair<int, int> > q;
	memset(f, 127, sizeof(f));
	memset(d1, 127, sizeof(d1));
	memset(d2, 127, sizeof(d2));
	memset(vis, 0, sizeof(vis));
	d1[x] = 0;
	q.push({0, x});
	while(!q.empty()){
		int u = q.top().second;
		q.pop();
		if(vis[u]) continue;
		vis[u] = 1;
		for(int i = 0; i < g[u].size(); i++){
			int v = g[u][i].first, w = g[u][i].second;
			if(d1[u] + w < d1[v]){
				d1[v] = d1[u] + w;
				q.push({-d1[v], v});
			}
		}
	}
	memset(vis, 0, sizeof(vis));
	d2[x] = 0;
	q.push({0, x});
	while(!q.empty()){
		int u = q.top().second;
		q.pop();
		if (vis[u]) continue;
		vis[u] = true;
		for(int i = 0; i < h[u].size(); i++){
			int v = h[u][i].first, w = h[u][i].second;
			if(d2[u] + w < d2[v]){
				d2[v] = d2[u] + w;
				q.push({-d2[v], v});
			}
		}
	}
	for(int i = 1; i <= b; i++) d[i] = d1[i] + d2[i];
}
signed main()
{
	cin >> n >> b >> s >> m;
	for(int i = 1; i <= m; i++){
		int u, v, l;
		cin >> u >> v >> l;
		g[u].push_back({v, l});
		h[v].push_back({u, l});
	}
	dijkstra(b + 1);
	sort(d + 1, d + b + 1);
	f[0][0] = 0;
	for(int i = 1; i <= b; i++) sum[i] = sum[i - 1] + d[i];
	for(int i = 1; i <= s; i++){
		for(int j = i; j <= b; j++){
			for(int k = j - j / i; k < j; k++) f[i][j] = min(f[i][j], f[i - 1][k] + (sum[j] - sum[k]) * (j - k - 1));
		}
	} 		
	cout << f[s][b];
	return 0;
}
```
