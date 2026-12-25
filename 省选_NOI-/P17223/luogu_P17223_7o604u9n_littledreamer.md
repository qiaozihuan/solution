### 题意  
在图中求一个最大点集合（不可达节点集），使得点集中的任意两个点都相互不可达。**图为 DAG**。 
### 思路  
注意到 $1\le  n\le 100$，可用 Floyd 求哪些点连通；  
将连通的点作为二分图，连边；  
用匈牙利跑最大匹配。  
据 **Dilworth 定理**，对于任意 **DAG**，其不可达节点集大小（最长反链）等于最小路径覆盖数。  
据**最小路径覆盖定理**，最小路径覆盖数 $=$ 顶点数 $−$ 最大匹配数。  
（本题最小路径覆盖即 DAG 最小可相交路径覆盖）  
那么不可达节点集大小 $=$ 顶点数 $−$ 最大匹配数。  
### Code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int T;
int n,m;
bool f[110][110];
vector<int> g[110];
int match[110];
bool vis[110];
bool dfs(int u)//匈牙利板子
{
	for (int v : g[u])
	{
		if (!vis[v])
		{
			vis[v] = 1;
			if (!match[v] or dfs(match[v]))
			{
				match[v] = u;
				return 1;
			}
		}
	}
	return 0;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> T;
	while (T--)
	{
		cin >> n >> m;
		for (int i = 1; i <= n; i ++)
			for (int j = 1; j <= n; j ++)
				f[i][j] = 0;
		for (int i = 1; i <= n; i ++)	
			g[i].clear(), f[i][i] = 1, match[i] = 0;
		for (int i = 1, u, v; i <= m;i ++)
		{
			cin >> u >> v;
			f[u][v] = 1;
		}
		for (int k = 1; k <= n; k ++)
			for (int i = 1; i <= n; i ++)
				for (int j = 1; j <= n; j ++)
						f[i][j] = f[i][j] || (f[i][k] and f[k][j]);//Floyd
		for (int i = 1; i <= n; i ++)
			for (int j = 1; j <= n; j ++)
			{
				if (f[i][j] and i != j)
					g[i].emplace_back(j);//连边
			}
		for (int i = 1; i <= n; i ++)
		{
			for (int i = 1; i <= n; i ++)
				vis[i]=0;
			dfs(i);
		}
		int ans = 0;
		for (int i = 1; i <= n; i ++)	
			if (match[i])
				ans ++;//最大匹配
		cout << n - ans << '\n';//定理求解
	}
    return 0;
}


```

~~是蓝耶~~
