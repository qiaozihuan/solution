## 思路：

设 $f_{i,j,k}$ 表示 $i$ 到 $j$ 这个区间后有 $k$ 个颜色与第 $j$ 块颜色相同。只需先预处理第 $i$ 块后有多少个颜色与第 $i$ 块相同的方块。


计算时分为两种情况：

①：$l \sim r-1$ 一起消，$r$ 和后面 $k$ 个一起消。

②：把 $l \sim r$ 分为 $l \sim i$ 和 $i+1 \sim r$ 两端，$l \sim i$ 一起消，$i+1 \sim r$ 和后面 $j$ 个一起消。

## 代码：
$a_{i}$ 表示第 $i$ 块的颜色。

$s_{i}$ 表示第 $i$ 块的数量。

$b_{i}$ 表示第 $i$ 块后有多少与第 $i$ 块颜色相同的方块。


```
#include<bits/stdc++.h>
using namespace std;

const int M = 55, N = 1e3 + 5; // N = 50 * 20 + 5，k 表示 j 后有 k 个颜色与第 j 块颜色相同的方块，所以 k 这一维要开大点！！！ 
int m, a[M], s[M], b[M], f[M][M][N];

inline void init() {
	for(int i = 1; i <= m; i++)
		for(int j = i + 1; j <= m; j++)
			if(a[i] == a[j]) b[i] += s[j];
	memset(f, -0x3f, sizeof(f));
	for(int i = 1; i <= m; i++)
		for(int j = 0; j <= b[i]; j++)
			f[i][i][j] = max(f[i][i][j], (s[i] + j) * (s[i] + j));
	return;
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> m;
	for(int i = 1; i <= m; i++) cin >> a[i];
	for(int i = 1; i <= m; i++) cin >> s[i];
	init();
	for(int len = 2; len <= m; len++) {
		for(int l = 1; l <= m - len + 1; l++) {
			int r = l + len - 1;
			
			// 情况 1 
			for(int k = 0; k <= b[r]; k++)
				f[l][r][k] = max(f[l][r][k], f[l][r - 1][0] + (s[r] + k) * (s[r] + k));
				
			// 情况 2 
			for(int i = l; i < r; i++)
				if(a[i] == a[r])
					for(int j = 0; j <= b[r]; j++)
						f[l][r][j] = max(f[l][r][j], f[l][i][s[r] + j] + f[i + 1][r - 1][0]);
		}
	}
	cout << f[1][m][0] << "\n";
	return 0;
}
```
