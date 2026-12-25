如果第 $i$ 个地雷不炸，则后面的地雷均不会炸。所以设 $f_i$ 表示考虑前 $i$ 个地雷，第 $i$ 个不炸的方案数（代码中用 `dp[i]` 表示）。考虑转移，枚举 $i$ 左边第一个不炸的地雷 $j$，判断区间 $[i+1,j-1]$ 中的地雷能否炸到 $i$ 和 $j$，可以用两个变量记录炸到的最左位置和最右位置，若炸不到则可以转移。这样做的时间复杂度为 $O(n^2)$。

考虑优化，设 $l_i$ 表示 $i$ 左侧第一个能炸到它的地雷，$r_i$ 表示 $i$ 右侧第一个能炸到它的地雷。转移方程如下：
$$
f_i = \sum_{j=l_i}^{i-1} [r_j \le i] \cdot f_j
$$
其中 $f_j$ 为之前的状态。

$l_i$ 和 $r_i$ 可以用单调栈预处理。转移时使用树状数组，每个点的贡献挂在一个 `vector` 上，失效时删除即可。为了方便，可以设置两个位置分别为正无穷和负无穷、爆炸范围无穷的地雷，答案即为 `f[n+1]`。最终时间复杂度为 $O(n\log n)$。

一个小坑：赋值无穷大和无穷小时不能用 `1e18+10`，因为 `1e18` 是 `double` 类型，会炸精度。

代码如下:

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int mod = 1e9 + 7;
int n, a[300010], b[300010];
int dp[300010], tr[300010];
int pre[300010];
int top, st[300010];
vector<int> g[300010];

void add(int x, int k) {
	while (x <= n + 1) (tr[x] += k) %= mod, x += x & -x;
}
int query(int x) {
	int s = 0;
	while (x) (s += tr[x]) %= mod, x -= x & -x;
	return s;
}

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	n++;
	for (int i = 2; i <= n; i++) cin >> a[i] >> b[i];
	a[1] = -1000000000000000010;
	b[1] = 4000000000000000000;
	a[n + 1] = 2000000000000000010;
	b[n + 1] = 4000000000000000000;
	st[++top] = 1;
	for (int i = 2; i <= n + 1; i++) {
		while (top && a[st[top]] + b[st[top]] < a[i]) top--;
		pre[i] = st[top];
		while (top && a[st[top]] + b[st[top]] < a[i] + b[i]) top--;
		st[++top] = i;
	}
	top = 0;
	st[++top] = n + 1;
	for (int i = n; i >= 1; i--) {
		while (top && a[st[top]] - b[st[top]] > a[i]) top--;
		g[st[top]].push_back(i);
		while (top && a[st[top]] - b[st[top]] > a[i] - b[i]) top--;
		st[++top] = i;
	}
	add(1, dp[1] = 1);
	for (int i = 2; i <= n + 1; i++) {
		dp[i] = ((query(i - 1) - query(pre[i] - 1)) % mod + mod) % mod;
		add(i, dp[i]);
		for (auto t : g[i]) add(t, mod - dp[t]);
	}
	cout << dp[n + 1] << '\n';
	return 0;
}
