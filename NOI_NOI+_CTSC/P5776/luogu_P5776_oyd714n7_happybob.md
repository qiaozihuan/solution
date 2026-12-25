考虑生成边双联通子图，只需要从一个开始不断加耳形成。

朴素做法是记 $f_S$ 表示将集合 $S$ 内的点连成边双联通图的最小权值和。转移枚举 $S$ 补集的所有子集转移。这个和枚举子集是一样的，复杂度不少于 $O(3^n)$，无法通过。

考虑优化枚举过程。改变状态。记 $f_{S,i,j}$ 表示当前已经在边双联通图和耳上的点集合为 $S$，现在在耳上拓展到了点 $i$，钦定了耳的终点为 $j$ 的最小值。这样转移只需要枚举耳下一个不在集合内的任一点转移，或者直接连到 $j$ 结束耳。

但写了写发现其实不对，因为我们没有处理过重边的问题。首先重边必然只保留最小的两条，但是转移时并没有处理过一个仅包含两个点的开耳拓展时要选两条边。于是把状态加上一个 $0/1$ 表示目前这个 $i$ 是否是刚刚从耳的第一个点出来，且耳的起点等于终点。转移简单改改就行了。复杂度 $O(2^nn^3)$。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <vector>
#include <queue>
using namespace std;

const int N = 13, INF = (int)1e9;

int f[1 << N][N][N][2], w[N][N][2];
int t, n, m;

void chkmin(int& x, int y)
{
	x = min(x, y);
}

inline bool chk(int S, int i)
{
	return (S >> (i - 1)) & 1;
}

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> t;
	while (t--)
	{
		cin >> n >> m;
		for (int i = 0; i < (1 << n); i++)
		{
			for (int j = 0; j <= n; j++)
			{
				for (int k = 0; k <= n; k++)
				{
					f[i][j][k][0] = f[i][j][k][1] = (int)1e9;
				}
			}
		}
		for (int i = 1; i <= n; i++)
		{
			for (int j = 1; j <= n; j++) w[i][j][0] = w[i][j][1] = (int)1e9;
		}
		for (int i = 1; i <= m; i++)
		{
			int u, v, w;
			cin >> u >> v >> w;
			if (::w[u][v][0] > w)
			{
				::w[u][v][1] = ::w[u][v][0];
				::w[u][v][0] = w;
			}
			else if (::w[u][v][1] > w)
			{
				::w[u][v][1] = w;
			}
			if (::w[v][u][0] > w)
			{
				::w[v][u][1] = ::w[v][u][0];
				::w[v][u][0] = w;
			}
			else if (::w[v][u][1] > w)
			{
				::w[v][u][1] = w;
			}
		}
		for (int i = 1; i <= n; i++)
		{
			f[1 << (i - 1)][0][0][0] = 0;
		}
		for (int i = 1; i < (1 << n); i++)
		{
			for (int j = 1; j <= n; j++)
			{
				for (int k = 1; k <= n; k++)
				{
					// case1: 从 0 转移
					// 1.1: x != k
					for (int x = 1; x <= n; x++)
					{
						if (w[j][x][0] != INF && j != k && !chk(i, x))
						{
							chkmin(f[i | (1 << (x - 1))][x][k][0], f[i][j][k][0] + w[j][x][0]);
						}
					}
					// 1.2 trans to k
					if (w[j][k][0] != INF)
					{
						chkmin(f[i][0][0][0], f[i][j][k][0] + w[j][k][0]);
					}
					// case2: 从 1 转移
					// 2.1: x != k
					for (int x = 1; x <= n; x++)
					{
						if (w[j][x][0] != INF && j != k && !chk(i, x))
						{
							chkmin(f[i | (1 << (x - 1))][x][k][0], f[i][j][k][1] + w[j][x][0]);
						}
					}
					// 2.2 x = k
					if (w[j][k][1] != INF)
					{
						chkmin(f[i][0][0][0], f[i][j][k][1] + w[j][k][1]);
					}
				}
			}
			// trans from f[i][0][0][0]
			for (int st = 1; st <= n; st++)
			{
				if (!chk(i, st)) continue;
				for (int ed = 1; ed <= n; ed++)
				{
					if (!chk(i, ed)) continue;
					for (int x = 1; x <= n; x++)
					{
						if (w[st][x][0] != INF && !chk(i, x))
						{
							chkmin(f[i | (1 << (x - 1))][x][ed][st == ed], f[i][0][0][0] + w[st][x][0]);
						}
					}
				}
			}
		}
		if (f[(1 << n) - 1][0][0][0] == INF) cout << "impossible\n";
		else cout << f[(1 << n) - 1][0][0][0] << "\n";
	}
	return 0;
}
```
