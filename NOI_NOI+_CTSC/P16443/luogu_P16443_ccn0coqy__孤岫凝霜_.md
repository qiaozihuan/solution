这道 XJTUPC 的题出得特别巧，看起来是纯矩阵数学题，其实把图论的欧拉回路藏得很深。我当时卡了好一会儿才转过来这个弯，那让我们看一下此题目。

:::info[题目到底在说什么]{open}
给你一个 $n$ 行 $n$ 列的矩阵 $B$，要你造一个同样大小的矩阵 $A$，满足三个条件：

1. 把 $A$ 沿着对角线翻折（转置），再和原来的 $A$ 加起来，正好等于 $B$；

2. $A$ 的每一行的和，必须是 $B$ 对应行和的一半左右 —— 要么向下取整，要么向上取整，不能差更多；

3. 每一列的和也要满足同样的要求。造不出来就输出 `No`。
:::

当然有些情况还是要排除的。

:::error[先排除绝对不可能的情况]
从第一个最基本的等式 $A [i][j]+A [j][i]=B [i][j]$，直接就能推出两个硬条件，只要有一个不满足，直接输出 `No` 就行：

1. $B$ 必须是对称矩阵。因为等式左边把 $i$ 和 j 换个位置值完全不变，所以右边的 $B$ 也必须对称，不然永远不可能相等。

2. $B$ 对角线上的数必须全是偶数。对角线上的位置 $i = j$，等式就变成了 $B [i][i]=2 \times A [i][i]$，奇数肯定不能拆成两个相等的整数。先把能填的都填上有解的情况下，我们先给 $A$ 的每个位置都填上 $B$ 对应位置的一半，向下取整。
:::

我们现在考虑有解情况：

:::success[先把能填的都填上]
我们先给 $A$ 的每个位置都填上 $B$ 对应位置的一半，向下取整。

这时候你会发现：

- 如果 $B [i][j]$ 是偶数，那 $A [i][j]+A [j][i] = B [i][j]$，这部分就搞定了；
- 如果 $B [i][j]$ 是奇数，加起来就会比 $B$ 少 $1$。这多出来的 $1$，我们要么给 $A [i][j]$，要么给 $A [j][i]$，二选一。
:::

**最关键的一步**：把矩阵变成图这是整道题的灵魂。

:::warning[矩阵成图]{open}
我们可以把矩阵的每一行看作一个点，对于所有 $B [i][j]$ 是奇数的位置，我们就在点 $i$ 和点 $j$ 之间连一条无向边。

现在问题就完全变了：我们要给每条边定一个方向，$i \to j$ 就表示把多出来的 $1$ 给 $A [i][j]$，$j $ 到 $ i$ 就给 $A [j][i]$。我们的目标就是给所有边定好方向，满足行和的要求。
:::

**行和要求到底是什么**

:::info[我们来推一下这个约束]
设 $S_i$ 是 $B$ 第 $i$ 行的和，$deg (i)$ 是点 $i$ 连的边数（也就是第 $i$ 行有多少个奇数的 $B [i] [j]$），$out (i)$ 是点 $i$ 的出度（也就是我们给第 $i$ 行加了多少个 $1$）。
那么 $A$ 第 $i$ 行的和 $R_i$ 就等于：所有 $B [i][j]$ 一半的和，加上 $out (i)$。

所有 $B [i][j]$ 一半的和，其实就是 $(S_i - deg (i))/2$—— 因为每个奇数的 $B [i][j]$ 都少算了 $0.5$，加起来正好少了 $deg (i)/2$。

所以 $R_i=(S_i - deg (i))/2 + out (i)$。

题目要求 $R_i$ 在 $S_i/2$ 的上下取整之间，代入进去化简一下，最后就能得到：$|2 \times out (i) - deg (i)| \le 1$。
翻译过来就是：每个点的入度和出度的差不能超过 $1$。

这里有个特别巧的地方：列和根本不用管。因为 $B$ 是对称的，第 $j$ 列的和等于第 $j$ 行的和 $S_j$，而 $A$ 第 $j$ 列的和 $C_j = S_j - R_j$。只要 $R_j$ 满足要求，$C_j$ 自然也满足要求。
:::

**怎么给边定向**：*现在问题变成了：给一个无向图定向，让每个点的入度出度差不超过 $1$。*

这不就是欧拉路径的性质吗？

:::success[欧拉路径的性质]
欧拉路径里，只有起点和终点的入度出度差是 $1$，其他所有点的入度和出度都相等，正好完美符合我们的要求。

那怎么实现呢？用 Hierholzer 算法找欧拉路径就行。

不过这里有个小技巧：如果图里有奇数度的点，这样的点一定有偶数个，我们把它们两两之间连一条临时的边，这样所有点的度数就都是偶数了，就能跑欧拉回路了。这些临时边我们最后不会处理，不会影响结果。
:::

下面为代码细节，注意一下。

:::warning[代码里的几个关键细节]
我写的是迭代版的 Hierholzer，因为递归版在 $n = 2200$ 的时候会栈溢出。

代码里的 $m_0$ 是原始边的数量，后面加的都是临时边，所以只有当边的 $id$ 小于 $m_0$ 的时候，我们才给 $A$ 对应的位置加 $1$。

还有，Hierholzer 算法是回溯的时候存边的，所以边的方向是反的，因此代码里写的是 $A [ve][ue]++$，而不是 $A [ue][ve]++$，这个地方很容易写错。
:::

AC 代码：

```cpp
#include <bits/stdc++.h>
#define re register
#define il inline
typedef long long ll;
#define F(i, a, b) for (int i = a; i <= b; ++i)
using namespace std;
const int N = 2205;
const int M = 5e6 + 10;

il ll rd() {
	ll x = 0, f = 1;
	char ch = getchar();
	while (ch < '0' || ch > '9') {
		if (ch == '-') f = -1;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9')
		x = (x << 3) + (x << 1) + ch - '0', ch = getchar();
	return x * f;
}
il void wt(ll x) {
	if (x > 9) wt(x / 10);
	putchar(x % 10 + '0');
}

ll B[N][N], A[N][N];
vector<pair<int, int>> adj[N];
bool used[M];

int main() {
	int T = rd();
	while (T--) {
		int n = rd();
		bool ok = 1;
		F(i, 1, n) F(j, 1, n) {
			B[i][j] = rd();
			if (j < i && B[i][j] != B[j][i]) ok = 0;
		}
		F(i, 1, n) if (B[i][i] & 1) ok = 0;
		if (!ok) {
			puts("No");
			continue;
		}

		F(i, 1, n) F(j, 1, n) A[i][j] = B[i][j] / 2;
		F(i, 1, n) adj[i].clear();
		int m = 0;

		F(i, 1, n) F(j, i + 1, n) {
			if (B[i][j] & 1) {
				adj[i].emplace_back(j, m);
				adj[j].emplace_back(i, m);
				m++;
			}
		}
		int m0 = m;	 // 原始边的数量，后面加的是临时边

		// 把奇度节点两两连临时边，变成欧拉回路
		vector<int> odds;
		F(i, 1, n) if (adj[i].size() & 1) odds.push_back(i);
		for (int i = 0; i < odds.size(); i += 2) {
			int u = odds[i], v = odds[i + 1];
			adj[u].emplace_back(v, m);
			adj[v].emplace_back(u, m);
			m++;
		}

		memset(used, 0, sizeof(bool) * m);
		F(i, 1, n) {
			if (adj[i].empty()) continue;
			stack<int> st;
			stack<tuple<int, int, int>> est;
			st.push(i);
			while (!st.empty()) {
				int u = st.top();
				if (!adj[u].empty()) {
					pair<int, int> e = adj[u].back();
					adj[u].pop_back();
					int v = e.first, id = e.second;
					if (used[id]) continue;
					used[id] = 1;
					st.push(v);
					est.emplace(u, v, id);
				} else {
					st.pop();
					if (!est.empty()) {
						tuple<int, int, int> e = est.top();
						est.pop();
						int ue = get<0>(e), ve = get<1>(e), ide = get<2>(e);
						if (ide < m0) A[ve][ue]++;	// 回溯时边方向反转
					}
				}
			}
		}

		puts("Yes");
		F(i, 1, n) {
			F(j, 1, n) {
				wt(A[i][j]);
				putchar(' ');
			}
			putchar('\n');
		}
	}
	return 0;
}
```

这道题真的是竞赛题里的经典，把一个看起来完全不相关的矩阵问题，转化成了图论里最基础的欧拉回路问题。很多时候难的不是算法本身，而是能不能想到这个转化。
