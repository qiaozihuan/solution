## Problem

> 给定一个 $n\times m$ 的矩阵，对于每一个位置 $(i,j)$，有一个代价 $w_{i,j}$。同时给定 $K$ 个矩阵，规定若选择矩阵 $i$，则在范围为以 $(x1_i,y1_i)$ 为左上角，以 $(x2_i,y2_i)$ 为右下角的矩形中挪移的代价为 $0$。  
> 现要求从 $(1,1)$ 四联通走不超过 $n+m-1$ 步到达 $(n,m)$，求最小代价之和。

## Solution

首先，看到只能走四联通且不能超过 $n+m-1$ 步到达，肯定想到只能往右或往下走，这样总步数最小，不超过 $n+m-1$。  
然后看一眼数据范围，$1\le n,m,K\le200$，$1\le w\le100$，比较小，大概率就是 DP 了。  
设 $f_{i,j,k}$ 表示走到 $(i,j)$ 选取 $k$ 个矩形时的最小代价。  
这个转移不好弄，要枚举每个矩形以判断 $(i-1,j)$ 与 $(i,j-1)$ 是否可以通过选取矩形或怎样到达，这样是 $\mathcal O(nmkw)$ 的，一看就过不了。  
于是我们换一种视角，对于选择的一个矩形，我们可以在其中往下往右跳，这样看似更麻烦了，但事实上我们只要预处理每个位置能从哪里跳过来即可，用优先队列是 $\mathcal O(logn)$ 的。  
考虑用两个优先队列 $heap1,heap2$。  
$heap1_{i,k}$ 记录选 $k$ 个矩形时，第 $i$ 行上面跳下来最靠下的边界；$heap2_{j,k}$ 记录选 $k$ 个矩形时，第 $j$ 列左边跳过来最靠右的边界，每次更新从这里面拿出来即可。  
然后维护这两个优先队列也是一件麻烦事，考虑再开两个数组 $mn1,mn2$，分别记录从每个矩形上边界上面一行跳下来的最小代价和左边界左边一行跳过来的最小代价。  
额外的，在维护 $mn1,mn2$ 时，要记录一下每个位置被包含的矩形编号。  
最后答案即为 $\min\limits_{0\le i\le w}f_{n,m,i}$。

## Digression

注意是先输入所有横坐标，再输入所有纵坐标，而不是先输左上角坐标，再输右下角坐标。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

typedef pair<int, int> PII;

const int N = 210;

int n, m, K, w;
int f[N][N][N];
priority_queue<PII, vector<PII>, greater<PII>> heap1[N][N], heap2[N][N];
int mn1[N][N], mn2[N][N];  //  第 i 个矩形选 j 个的周围一圈 f 最小值。
int d[N][N];
int _x1[N], _x2[N], _y1[N], _y2[N];
vector<int> id1[N][N], id2[N][N];

signed main()
{
	cin >> n >> m >> K >> w;
	if (w > K) w = K;
	for (int i = 1; i <= n; i ++ )
		for (int j = 1; j <= m; j ++ )
			cin >> d[i][j];
	
	memset(mn1, 0x3f, sizeof mn1);
	memset(mn2, 0x3f, sizeof mn2);
	for (int i = 1; i <= K; i ++ )
	{
		cin >> _x1[i] >> _x2[i] >> _y1[i] >> _y2[i];
		if (_x1[i] == 1 && _y1[i] == 1)
		{
			for (int j = _x1[i]; j <= _x2[i]; j ++ )
				for (int k = 0; k <= w; k ++ )
					heap1[j][k].push({0, _y2[i]});
			for (int j = _y1[i]; j <= _y2[i]; j ++ )
				for (int k = 0; k <= w; k ++ )
					heap2[j][k].push({0, _x2[i]});
		}
			
		for (int j = _x1[i]; j <= _x2[i]; j ++ ) id1[j][_y1[i] - 1].push_back(i);
		for (int j = _y1[i]; j <= _y2[i]; j ++ ) id2[_x1[i] - 1][j].push_back(i);
	} 
	for (int i = 1; i <= n; i ++ )
		for (int j = 1; j <= m; j ++ )
			for (int k = w; ~k; k -- )
				{
					if (i == 1 && j == 1) f[i][j][k] = d[i][j];
					else if (i == 1) f[i][j][k] = d[i][j] + f[i][j - 1][k];
					else if (j == 1) f[i][j][k] = d[i][j] + f[i - 1][j][k];
					else f[i][j][k] = d[i][j] + min(f[i][j - 1][k], f[i - 1][j][k]);
					while (heap1[i][k - 1].size() && heap1[i][k - 1].top().second < j) heap1[i][k - 1].pop();
					while (heap2[j][k - 1].size() && heap2[j][k - 1].top().second < i) heap2[j][k - 1].pop();
					if (k)
					{
						if (heap1[i][k - 1].size()) f[i][j][k] = min(f[i][j][k], heap1[i][k - 1].top().first);
						if (heap2[j][k - 1].size()) f[i][j][k] = min(f[i][j][k], heap2[j][k - 1].top().first);
					}
					for (int t : id1[i][j])
					{
						mn1[t][k] = min(mn1[t][k], f[i][j][k]);
						heap1[i][k].push({mn1[t][k], _y2[t]});
					}
					for (int t : id2[i][j])
					{
						mn2[t][k] = min(mn2[t][k], f[i][j][k]);
						heap2[j][k].push({mn2[t][k], _x2[t]});
					}
				}
	
	int res = 1e18;
	for (int i = 0; i <= w; i ++ ) res = min(res, f[n][m][i]);
	
	cout << res << '\n';
	
	return 0;
} 
```
