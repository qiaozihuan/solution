考虑暴力 $n^2$ 次预处理，简单转移累加，无需容斥。

$f_{i,j,k,l}$ 代表以 $i$ 为起点，$j$ 为终点，当前走到 $k$ 点，花费 $l$ 步的方案数。转移极其简单，
$$
f_{i,j,k,l+1} = \sum_{k' \in S_k}  f_{i,j,k',l}
$$ 
$S_k$ 为 $k$ 点有边连向的点。

注意起点终点不能重复通过：对于转移到起点，直接跳过；转移到终点统计答案到 $fe$ 数组并跳过。

$fe_{i,j,k}$ 代表以 $i$ 为起点，$j$ 为终点，花费 $k$ 步的方案数，边转移边统计 $fe$ 即可。

分析时间复杂度为 $O(n^4d)$，最大跑到 $5\times10^9$，注意取模常数。在 $10$ 秒时限下，$2016$ 年大概跑不过，但现在可以极限通过。

```cpp
#include <bits/stdc++.h>
using namespace std;
int f[105][105][105][55], fe[105][105][55], m, n, z, Q, u, v, d = 50;
#define int long long
vector<int> g[105];
void work(int u)
{
	f[u][v][u][0] = 1;
	for(int t = 0; t < d; t++)
		for(int p = 1; p <= n; p++)
			for(auto i:g[p])
			{
                if(i == u) continue; 
                if(i == v)
                {
                    fe[u][i][t+1] += f[u][v][p][t];
    				if(fe[u][i][t+1] >= z) fe[u][i][t+1] -= z;
                    continue;
                }
				f[u][v][i][t+1] += f[u][v][p][t];
				if(f[u][v][i][t+1] >= z) f[u][v][i][t+1] -= z;
			}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0); 
	cin >> n >> m >> z;
	for(int i = 1; i <= m; i++)
	{
		int a, b;
		cin >> a >> b;
		g[a].push_back(b);
	}
    for(u = 1; u <= n; u++)
        for(v = 1; v <= n; v++)
    		work(u);
	cin >> Q;
	while(Q--)
	{
		cin >> u >> v >> d;
		cout << fe[u][v][d] << '\n';
	}
}
```
