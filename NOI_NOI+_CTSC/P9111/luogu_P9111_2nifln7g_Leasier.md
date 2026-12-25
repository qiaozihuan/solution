- **涉及图上删点 / 边顺序的问题可以考虑给边定向来表示顺序——毕竟我们不需要计数。**

考虑按删点顺序给边定向，即 $u \to v$ 当且仅当 $u$ 先于 $v$ 删除。

此时难度之和为 $\displaystyle\sum_{i = 1}^n d_i cnt_i$，其中 $cnt_i$ 表示 $i$ 可达点数。

考虑随意钦定根开始 dp，设 $f_{u, i}$ 表示定向 $fa_u \to u$、$u$ 子树内可达点个数为 $i$ 的子树内贡献的最大值，$g_{u, i}$ 表示定向 $u \to fa_u$、$u$ 子树外可达点个数为 $i$ 的子树内贡献的最大值。

那我们在转移时关心什么信息呢？

- 考虑一个点 $u \neq r$，其中 $r$ 为我们钦定的根。
- 若定向 $fa_u \to u$，则 $u$ 可达点皆位于 $u$ 子树内。
- 若定向 $u \to fa_u$，则 $u$ 在子树内外皆有可达点，但 $u$ 子树外的点不可达 $u$。

于是我们同时关心 $u$ 在子树内外可达点数。

遂考虑设 $h_{u, i, j}$ 表示当前 $u$ 子树内可达点个数为 $i$、$u$ 子树内外可达点总数为 $j$ 的最大值。

初值：$h_{u, 1, i} = i d_u$。

转移分为两种情况：

- 加入一个定向 $u \to v$ 的儿子：此时 $h'_{u, i + k, j} \leftarrow \max(h'_{u, i + k, j}, h_{u, i, j} + f_{v, k})$。
- 加入一个定向 $v \to u$ 的儿子：此时 $h'_{u, i, j} \leftarrow \max(h'_{u, i, j}, h_{u, i, j} + g_{v, j})$。

最后令 $f_{u, i} = h_{u, i, i}$，$g_{u, i} = \displaystyle\max_{j = 1}^{size_u - i} h_{u, j, i + j}$ 即可。

答案：$\displaystyle\max_{i = 1}^n f_{r, i}$，这里我们相当于钦定定向 $fa_r \to r$。

时间复杂度为 $O(n^3)$。

代码：
```cpp
#include <stdio.h>

typedef long long ll;

typedef struct {
	int nxt;
	int end;
} Edge;

int cnt = 0;
int d[407], head[407], size[407];
ll dp1[407][407], dp2[407][407], temp1[407][407], temp2[407][407];
Edge edge[407];

inline void add_edge(int start, int end){
	cnt++;
	edge[cnt].nxt = head[start];
	head[start] = cnt;
	edge[cnt].end = end;
}

inline ll max(ll a, ll b){
	return a > b ? a : b;
}

int main(){
	int n;
	ll ans = 0x8000000000000000ll;
	scanf("%d", &n);
	for (int i = 1; i <= n; i++){
		scanf("%d", &d[i]);
	}
	for (int i = 2; i <= n; i++){
		int c;
		scanf("%d", &c);
		add_edge(c, i);
	}
	for (int i = n; i >= 1; i--){
		size[i] = 1;
		for (int j = 1; j <= n; j++){
			temp1[1][j] = (ll)j * d[i];
		}
		for (int j = head[i]; j != 0; j = edge[j].nxt){
			int x = edge[j].end, t = size[i] + size[x];
			for (int k = 1; k <= t; k++){
				for (int l = 1; l <= n; l++){
					temp2[k][l] = -9e18;
				}
			}
			for (int k = 1; k <= size[i]; k++){
				for (int l = k + 1; l <= n; l++){
					for (int y = 1; y <= size[x] && k + y <= l; y++){
						temp2[k + y][l] = max(temp2[k + y][l], temp1[k][l] + dp1[x][y]);
					}
				}
			}
			for (int k = 1; k <= size[i]; k++){
				for (int l = k; l <= n; l++){
					temp2[k][l] = max(temp2[k][l], temp1[k][l] + dp2[x][l]);
				}
			}
			size[i] = t;
			for (int k = 1; k <= t; k++){
				for (int l = 1; l <= n; l++){
					temp1[k][l] = temp2[k][l];
				}
			}
		}
		for (int j = 1; j <= size[i]; j++){
			dp1[i][j] = temp1[j][j];
		}
		for (int j = 1; j <= n; j++){
			dp2[i][j] = -9e18;
			for (int k = 1; k <= size[i] && j + k <= n; k++){
				dp2[i][j] = max(dp2[i][j], temp1[k][j + k]);
			}
		}
	}
	for (int i = 1; i <= n; i++){
		ans = max(ans, dp1[1][i]);
	}
	printf("%lld", ans);
	return 0;
}
```
