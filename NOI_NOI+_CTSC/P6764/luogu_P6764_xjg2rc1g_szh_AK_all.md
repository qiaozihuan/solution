### 分析
显然，这是一道动态规划题目。设 $f_{i,j}$ 表示由第 $j$ 个承包商来刷第 $i$ 段墙，最多能往后再刷多少段墙。考虑如何转移。

既然是从第 $j$ 个承包商开始刷，那么下一段墙，也就是第 $i+1$ 段墙，便应该由第 $j$ 个承包商的下一位承包商来刷，也就是 $f_{i,j}=f_{i+1,nxt_j}+1$，其中 $nxt_j$ 表示第 $j$ 个承包商的下一位承包商，当 $j<m$ 时，$nxt_j=j+1$；当 $j=m$ 时，$nxt_j=1$。

再考虑一些细节：

- $f_{i,j}$ 有意义当且仅当第 $j$ 个承包商可以刷第 $i$ 段墙，所以在枚举 $j$ 时，只需枚举可以刷第 $i$ 段墙的承包商。
- 由于 $f_{i,j}$ 是由 $f_{i+1,nxt_j}$ 转移而来的，所以 $i$ 应该从大到小枚举。
- $N\times M$ 的空间会爆掉，所以使用滚动数组。
- 最后计算最少要求数时，可以转换为拼接线段的模型，每次尽量拼接上可以拼接的最远的线段。并且，拼接的开头位置为 $N-(M-1)=N-M+1$。因为从第 $x$ 个位置开始，可以到达第 $x+M-1$ 个位置。

### Code
```cpp
#include <bits/stdc++.h>
using namespace std;
int a[400005];
int f[2][400005];
vector<int>c[400005];
int p[400005];
vector<int>k[400005];

int minimumInstructions(int N, int M, int K, vector <int> C, vector <int> A, vector <vector <int> > B) {
	for (int i = 1; i <= N; i++)
		a[i] = C[i - 1] + 1;
	for (int i = 1; i <= M; i++)//c[x]记录第x种颜色可以由哪些承包商来刷
		for (int j = 0; j < (int)B[i - 1].size(); j++)
			c[B[i - 1][j] + 1].push_back(i);
	for (int i = 1; i <= N; i++)
		k[i] = c[a[i]];//k[x]记录第x段墙可以由哪些承包商来刷
	for (int i = N; i >= 1; i--) {
		for (int j = 0; j < (int)k[i].size(); j++) {
			int x = k[i][j] + 1;//下一个承包商
			if (x > M)//第M个承包商的下一个承包商为第1个承包商
				x = 1;
			f[i & 1][k[i][j]] = f[1 - (i & 1)][x] + 1;//f[i][j]=f[i+1][j+1]+1
			if (f[i & 1][k[i][j]] >= M)//刷的格子数>=M，代表这段可行
				p[i] = 1;
		}
		for (int j = 0; j < (int)k[i + 1].size(); j++)//滚动数组
			f[1 - (i & 1)][k[i + 1][j]] = 0;
	}
	int ans = 0;
	for (int i = N - M + 1; i >= 1; i--) {
		if (!p[i])
			return -1;
		ans++;
		for (int j = max(i - M, 1); j < i; j++) {
			if (p[j]) {//接到哪一段
				i = j + 1;
				break;
			}
		}
	}
	return ans;
}
```
