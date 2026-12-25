## Problem

> 给定 $N$ 个分布在 $(1,1)\sim(M,M)$ 的点，每两点之间的距离定义为 $(X_1-X_2)^2+(Y_1+Y_2)^2$，对于每个点有一个收益 $V_i$，问只能向右下方走时从 $(1,1)$ 走到 $(M,M)$，所能得到的最大收益为多少，收益是每个点的总收益减去总路程。

## Solution

又是一道适合练手的斜优好题。  
第一眼的思路肯定是设 $f_i$ 表示经过前 $i$ 个岛的收益。  
但是显然是 $\mathcal{O(n^2)}$ 的，而且斜优不好弄。  
注意到 $m$ 很小，考虑换一种做法，设 $f_{i,j}$ 表示到 $(i,j)$ 的收益。  
再有一个性质，从行越大的点转移过来的代价越小，所以可以对前面每一列记一个行最大的转移点。  
然后展开式子，这样固定了一个坐标，就可以斜优了。  
式子为   
$$f_{i,j}=a_{i,j}-j^2+\max\limits_{k=1}^{j-1}2jk+f_{pos_k,k}-dis_k-k^2$$  
其中 $dis_k$ 为 $(i - pos_k)^2$。  
即  
$$f_{pos_k,k}-dis_k-k^2=-(\max\limits_{k=1}^{j-1}2jk)+f_{i,j}+j^2-a_{i,j}$$  
故 $y=f_{pos_k,k}-dis_k-k^2$，斜率 $K$ 为 $-2j$，$x$ 为 $k$，$b$ 为 $f_{i,j}+j^2-a_{i,j}$。  
因为是维护最大值，那么是上凸包，又因斜率小于 $0$，所以单调递减。 

### 关于斜率优化 DP

- 在判断维护上凸包或下凸包时，应该是看维护最大值 or 最小值的，具体证明不会，不过我猜想是因为切上凸包时，不管斜率正负，截距都是最大的，所以维护最大值的 DP，要维护上凸包；反之则是下凸包。
- 判断是否能直接单调队列维护到 $O(n)$ 时，应该看式子中的 $k$ 是否单增或单降。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define x first
#define y second

using namespace std;

typedef pair<double, double> PDD;

const int N = 200010, M = 1010;
const double eps = 1e-9;

int n, m;
int g[M][M];
int f[M][M], pos[M];
PDD q[N];
double dis[M];

double get(PDD x, PDD y)
{
	return (y.y - x.y) / (y.x == x.x ? eps : (y.x - x.x));
}

signed main()
{
	cin >> n >> m;
	for (int i = 1; i <= n; i ++ )
	{
		int x, y, w;
		cin >> x >> y >> w;
		g[x][y] = w;
	}
	
	f[1][1] = g[1][1], pos[1] = 1;
	for (int i = 1; i <= m; i ++ )
	{
		int hh = 0, tt = -1;
		for (int j = 1; j <= m; j ++ )
			if (pos[j]) dis[j] = (i - pos[j]) * (i - pos[j]);
			else dis[j] = 0;
		for (int j = 1; j <= m; j ++ )
		{
			if (pos[j])
			{
				PDD t = {j, f[pos[j]][j] - dis[j] - j * j};
				while (hh < tt && get(q[tt - 1], t) >= get(q[tt - 1], q[tt])) tt -- ;
				q[ ++ tt] = t;
			}
			if (g[i][j] && (i > 1 || j > 1))
			{
				while (hh < tt && -(2 * j) <= get(q[hh], q[hh + 1])) hh ++ ;
				auto k = q[hh];
				f[i][j] = g[i][j] - j * j + 2 * j * k.x + k.y;
				pos[j] = i, dis[j] = 0;
				PDD t = {j, f[i][j] - dis[j] - j * j};
				while (hh < tt && get(q[tt - 1], t) >= get(q[tt - 1], q[tt])) tt -- ;
				q[ ++ tt] = t;
			}
		}
	}
	
	cout << f[m][m] << '\n';
	
	return 0;
}
```
