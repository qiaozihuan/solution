### 思路

对于两家生产公司 $i, j$，如果 $d_i\le d_j, p_i\le p_j$，那么和第 $j$ 家生产公司签订合同永远是亏的，那么不考虑第 $j$ 家生产公司；同理，对于两家消费公司 $i, j$，如果 $e_i\le e_j, q_i\le q_j$，那么和第 $i$ 家消费公司签订合同永远是亏的，所以不考虑第 $i$ 家消费公司。

处理后生产公司按 $d$ 升序排列，$p$ 严格降序；处理后的消费公司按 $e$ 升序排列，$q$ 严格降序。

我们定义利润函数 $w(i, j)= (e_j - d_i)(q_j - p_i)$，可以看出 $w$ 满足决策单调性，也就是对于 $j_1 < j_2$，都有 $\operatorname{opt}(j_1)\le \operatorname{opt}(j_2)$。

::::info[证明]

对于所有 $i_1 < i_2, j_1 < j_2$，四边形不等式成立：

$$
w(i_1, j_2) + w(i_2, j_1)\le w(i_1, j_1) + w(i_2, j_2)
$$

我们定义差值：

$$
\Delta = w(i_1, j_1) + w(i_2, j_2) - w(i_1, j_2) - w(i_2, j_1)
$$

对于四边形不等式成立，就是 $\Delta \ge 0$。

我们将 $w$ 带入 $\Delta$ 并化简：

$$
\begin{aligned}
\Delta &= (e_{j_1} - d_{i_1})(q_{j_1} - p_{i_1}) + (e_{j_2} - d_{i_2})(q_{j_2} - p_{i_2}) - (e_{j_2} - d_{i_1})(q_{j_2} - p_{i_1}) - (e_{j_1} - d_{i_1})(q_{j_1} - p_{i_2}) \\
              &= -e_{j_1}p_{i_1} - e_{j_2}p_{i_2} + e_{j_2}p_{i_1} + e_{j_1}p_{i_2} - d_{i_1}q_{j_1} - d_{i_2}q_{j_2} + d_{i_1}q_{j_2} + d_{i_2}q_{j_1}\\
              &= (e_{j_2} - e_{j_1})(p_{i_1} - p_{i_2}) + (q_{j_2} - q_{j_1})(d_{i_1} - d_{i_2})
\end{aligned}
$$

由于 $e$ 是升序的，所以 $e_{j_2}\ge e_{j_1}, e_{j_2} - e_{j_1}\ge 0$，其他同理，按照数组单调性判断符号即可。

判断完可以发现，对于第一项 $(e_{j_2} - e_{j_1})(p_{i_1} - p_{i_2})\ge 0$，第二项 $(q_{j_2} - q_{j_1})(d_{i_1} - d_{i_2})\ge 0$，那么 $\Delta\ge 0$，原式满足四边形不等式。

证毕。
::::

套模板分治即可。

### 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 5e5 + 10;
int n, m, dp[MAXN];
struct node {
	int x, y;
} a[MAXN], b[MAXN];
bool cmp1(node a, node b) {
	if (a.x == b.x) return a.y < b.y;
	return a.x < b.x;
}
bool cmp2(node a, node b) {
	if (a.x == b.x) return a.y > b.y;
	return a.x > b.x;
}
int w(int i, int j) { 
    if (b[i].x <= a[j].x || b[i].y <= a[j].y) return 0;
    return (b[i].x - a[j].x) * (b[i].y - a[j].y);
}
void solve(int l, int r, int L, int R) {
	if (l > r) return;
	int mid = (l + r) >> 1, p = R;
	for (int i = L; i <= R; i++)
		if (w(i, mid) > dp[mid]) dp[mid] = w(i, mid), p = i;
	solve(l, mid - 1, p, R);
	solve(mid + 1, r, L, p);
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i].x >> a[i].y;
	sort(a + 1, a + n + 1, cmp1);
	int tot = 1;
	for (int i = 2; i <= n; i++)
		if (a[i].y < a[tot].y) a[++tot] = a[i];
	n = tot;
	for (int i = 1; i <= m; i++) cin >> b[i].x >> b[i].y;
	sort(b + 1, b + m + 1, cmp2);
	tot = 1;
	for (int i = 2; i <= m; i++)
		if (b[i].y > b[tot].y) b[++tot] = b[i];
	m = tot;
	solve(1, n, 1, m);
    int ans = 0;
    for (int i = 1; i <= n; i++) ans = max(ans, dp[i]);
    cout << ans;
	return 0;
}
```
