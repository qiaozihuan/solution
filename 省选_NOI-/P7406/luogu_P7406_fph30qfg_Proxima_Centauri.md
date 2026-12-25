[原题传送门](https://www.luogu.com.cn/problem/P7406)
# 题意
给一个序列 $h$，一次操作是交换相邻两项。最终局面合法定义为 $\forall i < n, a_i < 2 + a_{i + 1}$。
# 分析
模拟赛看出来性质，但是只会 $O(n)$ 算代价（）
## 壹：性质
首先我们观察到最终序列一定是由一堆连续段，每段由 $l \sim r$ 降序排列而成，并且这一段的最大值等于下一段的最小值减一。

有点难理解，举个例子：$3, 2, 1, 7, 6, 5, 4, 8, 10, 9$。这个序列可以分为四段。

具体原因的话，由于 $a_{i + 1} \ge a_i - 1$ 所以说，如果这个序列要下降，那么最多减少 $1$。那么每一段下降，如果没下降到要求的最小值，那么以后就再也不可能降到这里了——所以每一段一定是连续下降，一直到上一段的最大值加一。

（例如：$1, 2, 3, 7, 6, 5$ 之后必须接 $4$，否则无论后面怎么填 $4$ 都没法被填到了，因为 $4$ 以前的数最大最大可能是 $5$，可是 $5$ 一下被填过了）
## 贰：实现
这个性质启发我们在值域上进行 DP，从小往大扫。

考虑朴素 $O(n ^ 2)$ 的 DP，$f_i$ 表示 $1 \sim i$ 安排好，钦定最后一段的最大值就是 $i$ 的最小值。转移枚举上一段结尾 $j, f_i = \min \{f_j + calc(j + 1, i)\}$。

考虑 $O(1)$ 计算 $calc(l, r)$。此时，我们已经把 $1 \sim l - 1$ 移到了最左边并安排好，只需要考虑 $l \sim n$ 的答案。

还是使用例子进行说明——$1, 3, 2$ 已经排好。我们要排 $4, 5, 6, 7$，现在序列是 $1, 3, 2, 9, 7, 8, 6, 4, 5$。

1. 不妨先考虑把 $4, 5, 6, 7$ 移到左边这些位置来，即变成 $7, 6, 4, 5, 9, 8$。

2. 然后再内部交换，$7, 6, 5, 4, 9, 8$。

我们分析一下次数。首先第一种类型，相当于是每一个 $y > r$，对每个 $l \le x \le r$ 且 $pos_x > pos_y$ 都产生了 $1$ 的贡献，其中 $pos$ 表示的是 $x$ 数在原序列出现的位置。理解上类比逆序对即可。（因为每次交换都会让这个的数量减少 $1$，一直到符合要求，所以次数就是这个）用式子表示如下：
$$\sum_{i = 1}^{n}\sum_{j = i + 1}^{n}[l \le h_j \le r][h_i > r]$$
然后看第二种类型：相当于是求 $[l, r]$ 区间中，顺序对的个数——同理，每次交换会让这个东西减少 $1$ 直到结束。方案数：
$$\sum_{i = 1}^{n}\sum_{j = i + 1}^{n}[l \le a_i \le r][l \le a_j \le r][a_i < a_j]$$
考虑计算这俩式子。第一个可以二维前缀和，对于每个 $i, j$ 记录前 $i$ 个数，$\le j$ 的有多少。然后就直接查询就行。

第二个，我们预处理每一个顺序对 $(x, y)$，那么在坐标轴上 $(a_x, a_y)$ 点的地方记录一个 $1$。然后查询 $[l, r]$ 的顺序对，就是 $x \in [l, r], y \in [l, r]$ 的和——二维前缀和也能做。

然后就做完了。好困难的题啊啊啊啊啊。复杂度是 $O(n ^ 2)$ 的。
# AC code
```
#include <iostream>
#include <cstdio>
#include <cstring>
#include <vector>
#include <algorithm>
using namespace std;
const int N = 5010;
int pre[N][N], nxd[N][N];
int h[N], pos[N], f[N];
int n;
inline int calc(int l, int r)
{
	int temp = pre[n][r] - pre[n][l - 1] - pre[r][r] + pre[r][l - 1];
	temp += nxd[r][r] - nxd[l - 1][r] - nxd[r][l - 1] + nxd[l - 1][l - 1];
	return temp;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++)
	{
		cin >> h[i];
		pos[h[i]] = i;
	}
	for (int i = 1; i <= n; i++)
		for (int j = i + 1; j <= n; j++)
			pre[h[i]][h[j]]++, nxd[h[i]][h[j]] = (h[i] < h[j]);
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= n; j++)
			pre[i][j] += pre[i - 1][j] + pre[i][j - 1] - pre[i - 1][j - 1], nxd[i][j] += nxd[i - 1][j] + nxd[i][j - 1] - nxd[i - 1][j - 1];
	memset(f, 0x3f, sizeof(f)), f[0] = 0;
	for (int i = 1; i <= n; i++)
		for (int j = 0; j < i; j++)
			f[i] = min(f[i], f[j] + calc(j + 1, i));
	cout << f[n] << "\n";
	return 0;
}
```
