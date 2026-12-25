**背景**：花了不少时间想明白，写一篇详细题解帮助其它读者，同时巩固自身理解。

### 前置知识

凸包，贪心，双指针，数学（不等式）。

### 朴素想法

对于 $H, W \le 10^3$ 的部分分，显然是一个二维的 DP，此处不做详解。时间复杂度 $O(HW)$，预期得分 $30$ 分。

### 正解

正解与 DP 几乎毫无关联，是完完全全的另一种做法。

我们考虑将最优路径分解为多个形如 $(i,l) \rightarrow (i, r) \rightarrow (j, r)$ 或者 $(i, l) \rightarrow (j, l) \rightarrow (j, r)$ 的折线段。对于每组折线段，设起点为 $(i, l)$，终点为 $(j, r)$。那么有可能的两组路径：$A : (i,l) \rightarrow (i, r) \rightarrow (j, r)$ 或者 $B : (i, l) \rightarrow (j, l) \rightarrow (j, r)$。$A$ 的时间花费是 $w_A = a_i \times (r - l) + b_r \times (j - i)$，$B$ 的花费是 $w_B = a_j \times (r - l) + b_l \times (j - i)$。根据不等式 $w_A < w_B$，化简便得到影响决策的式子。

$$
\frac{b_r - b_l}{r - l} < \frac{a_j - a_i}{j - i}
$$

于是我们根据这个公式决策即可，具体地，将 $(i, a_i)$ 和 $(j, b_j)$ 抽象成点对，每次选择斜率最小的一个方向走。

假如存在 $i, j, k$ 满足 $\frac{a_j - a_i}{j - i} < \frac{a_k - a_j}{k - j}$，那么在 $i \rightarrow j$ 后必然有 $j \rightarrow k$，于是可以将 $i \rightarrow k$ 合并为一条路径。具体地，分别维护 $a$ 和 $b$ 上的凸包，用双指针 $l, r$ 遍历凸包上的点，依次决策即可。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 100005;
int n, m;
ll a[N], b[N];
int cva[N], cvb[N], cnta, cntb; // convex of a and convex of b
ll ans;
bool check_a(int i, int j, int k) {
	return (a[j] - a[i]) * (k - j) >= (a[k] - a[j]) * (j - i);
}
bool check_b(int i, int j, int k) {
	return (b[j] - b[i]) * (k - j) >= (b[k] - b[j]) * (j - i);
}
bool check_ab(int i, int j, int k, int l) {
	return (a[j] - a[i]) * (l - k) <= (b[l] - b[k]) * (j - i);
}
int main(void) {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; ++i)
		cin >> a[i];
	for (int i = 1; i <= m; ++i)
		cin >> b[i];
	for (int i = 1; i <= n; ++i) {
		while (cnta > 1 && check_a(cva[cnta-1], cva[cnta], i))
			--cnta;
		cva[++cnta] = i;
	}
	for (int i = 1; i <= m; ++i) {
		while (cntb > 1 && check_b(cvb[cntb-1], cvb[cntb], i))
			--cntb;
		cvb[++cntb] = i; 
	}
	int l = 1, r = 1; // 双指针
	while (l < cnta || r < cntb) {
		if (l == cnta) {
			ans += (cvb[r+1] - cvb[r]) * a[cva[l]];
			++r;
			continue;
		}
		if (r == cntb) {
			ans += (cva[l+1] - cva[l]) * b[cvb[r]];
			++l;
			continue;
		}
		if (check_ab(cva[l], cva[l+1], cvb[r], cvb[r+1])) {
			ans += (cva[l+1] - cva[l]) * b[cvb[r]];
			++l;
		}
		else {
			ans += (cvb[r+1] - cvb[r]) * a[cva[l]];
			++r;
		}
	}
	cout << ans;
	return 0;
}
```

### 总结

通过这道题，我受益匪浅。

当普通方法不再可行时，不应拘泥于朴素想法的优化，而是去拓展全新的思路，避免陷入思维的漩涡，差一步就美满。
