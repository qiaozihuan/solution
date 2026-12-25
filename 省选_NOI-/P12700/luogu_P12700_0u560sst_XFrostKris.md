蒟蒻搞了好久终于过了，看没有小清新一点的题解，遂作此文。

# Solution
按照题意，删掉 $i$ 必须删掉所有 $a_j \le a_i$ 的 $j$，这启发我们把 $i$ 开进状态里（为啥不用 $a_i$？因为有重复的且很大）

为了方便表述，我们将在底部的车辆视为**底部指针**位于此处，且两者等价

这样：$f_i$ 表示删掉所有 $a_j \le a_i$ 且底部指针在 $i$ 时的答案，发现复杂度很大，怎么办呢？

玄学的来了，定义 $g_i$ 表示删掉所有 $a_j < a_i$ 且底部指针在 $i$ 时的答案，仅差一个等号，但我们能写出更好优化的 DP！

可以列出以下 DP &#x1F345;。

$pre_x$ 表示 $x$ 左侧第一个 $a_i = a_x$。

$suf_x$ 表示 $x$ 右侧第一个 $a_i = a_x$。

$f_i=\min(g_{pre_x}+\operatorname{dis}(pre_x,x),g_{suf_x}+\operatorname{dis}(suf_x,x))$。

含义：最后一步从 $suf_x \rightarrow x$ 或者从 $pre_x \rightarrow x$ 的转移。

$\operatorname{dis}(x,y)$ 表示从底部指针 $x$ 出发，把所有 $a_i = a_x$ 的 $i$ 删掉最后回到 $j$ 的最少步数。

$\displaystyle g_i=\min_{a_j+1=a_i}$ $(f_j+\operatorname{w}(i,j))$。

含义：该颜色第一个删的是谁。

其中 $\operatorname{w}(i,j)=\min(|i-j|,n-|i-j|)$。

绝对值怎么处理，当然是分讨！

当 $i > j$ 时

$$g_i=\min_{a_j+1=a_i}(f_j+i-j,f_j+n-i+j)$$

当 $i \le j$ 时

$$g_i=\min_{a_j+1=a_i}(f_j-i+j,f_j+n+i-j)$$

这里出现了前缀后缀最小值，我们新开数组相应维护即可。

对了：这个转移看似 $f$ 和 $g$ 混在一块毫无章法，实则时按照 $a_i$ 为升序更新的，我们不妨把数组拆成一层层 $a_i$ 均相等的层，方便转移。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 100010;
const int INF = 0x3f3f3f3f;
int f[2][N];//<=ax且指向x
int g[2][N];//<ax且指向x
int bsp1[N], bsf1[N];
int bsp2[N], bsf2[N];
int n;
int a[N];
vector<int>col[N], tmp;
int cur, pre = 1;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		tmp.push_back(a[i]);
	}
	sort(tmp.begin(), tmp.end());
	tmp.erase(unique(tmp.begin(), tmp.end()), tmp.end());
	for (int i = 1; i <= n; i++) {
		a[i] = lower_bound(tmp.begin(), tmp.end(), a[i]) - tmp.begin() + 1;
		col[a[i]].push_back(i);
	}
	int m = tmp.size();
	for (int i = 1; i <= m; i++) {
		swap(pre, cur);
		if (i == 1) {
			for (int j = 0; j < col[i].size(); j++) {
				int pos = col[i][j];
				g[cur][pos] = min(abs(pos - 1), n - abs(pos - 1));
			}
		} else {
			bsp1[0] = bsp2[0] = bsf1[col[i - 1].size() - 1] = bsf2[col[i - 1].size() - 1] = 1e18;
			for (int j = 0; j < col[i - 1].size(); j++) {
				int c = f[pre][col[i - 1][j]] - col[i - 1][j];
				int d = f[pre][col[i - 1][j]] + col[i - 1][j];
				if (!j) bsp1[j] = c, bsp2[j] = d;
				else bsp1[j] = min(bsp1[j - 1], c), bsp2[j] = min(bsp2[j - 1], d);
			}
			for (int j = col[i - 1].size() - 1; j >= 0; j--) {
				int c = f[pre][col[i - 1][j]] + col[i - 1][j];
				int d = f[pre][col[i - 1][j]] - col[i - 1][j];
				if (j == col[i - 1].size() - 1) bsf1[j] = c, bsf2[j] = d;
				else bsf1[j] = min(bsf1[j + 1], c), bsf2[j] = min(bsf2[j + 1], d);
			}
			int p = -1;
			for (int j = 0; j < col[i].size(); j++) {
				while (p + 1 < col[i - 1].size() && col[i - 1][p + 1] < col[i][j]) p++; //第一个>=i
				int x1 = 1e18, y1 = 1e18, x2 = 1e18, y2 = 1e18;
				if (p != -1) x1 = bsp1[p], x2 = bsp2[p] + n;
				if (p + 1 < col[i - 1].size()) y1 = bsf1[p + 1], y2 = bsf2[p + 1] + n;
				int pos = col[i][j];
				g[cur][pos] = min(min(x1 + pos, y1 - pos), min(x2 - pos, y2 + pos));
			}
		}
		for (int j = 0; j < col[i].size(); j++) {
			int pos = col[i][j];
			int toidx = (j + 1) % col[i].size(), frmidx = (j - 1 + col[i].size()) % col[i].size();
			int to = col[i][toidx];
			int from = col[i][frmidx];
			int dis1 = (n + pos - to) % n;
			int dis2 = (n - pos + from) % n;
			f[cur][pos] = min(g[cur][to] + dis1, g[cur][from] + dis2);
		}
	}
	int ans = 1e18;
	for (int j = 0; j < col[m].size(); j++) {
		ans = min(ans, f[cur][col[m][j]]);
	}
	cout << ans << '\n';
	return 0;
}
```
