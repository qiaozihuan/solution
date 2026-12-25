DP 好题。

可以和 [P3147](https://www.luogu.com.cn/problem/P3147) 一起做来加深印象。

## 73 分解法

想看 $100\text{pts}$ 的大佬可以直接略过。

发现 $k \le 30$ 竟然有 $73\text{pts}$，而 $k\le 30$ 的解法又是和 P3147 一模一样的，所以直接设 $f_{i,j}$ 表示当 $j$ 为左端点是，合并出数量为 $2^i$ 的城市，右端点的位置，很容易推出转移方程式为：$\large f_{i,j} = f_{i - 1, f_{i - 1, j} + 1}$（当然，）。那么问题就变成了给你多个线段，求线段覆盖的最大区域是多少？（不可以重叠）发现这个问题也是可以用 DP 解决的，用 $st_i$ 记录以 $i$ 为结尾的线段的开头位置的集合，设 $g_i$ 表示前 $i$ 个数，$i$ 一定被覆盖，最多可以合并多少个数，那么可以推出转移方程式：$g_i = \max\{ \max_{1 \le k < j} g_{k} + i-j \}(j ∈ st_i)$，那么答案就是 $n - \max_{1\le i \le n} g_i$。而 $g$ 的最值可以用 $mx$ 数组记录，最多有 $60 \times n$ 个线段，所以时间复杂度为 $O(n)$。

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
#define all(x) begin(x), end(x)
const int N = 1e6 + 2;
int n, f[65][N], mx[N], g[N], res;
vector<int> st[N];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n, res = 2e9;
	rep(i, 1, n) { int x; cin >> x; f[x][i] = i; }
	rep(i, 1, 60) rep(j, 1, n) { 
		if (f[i - 1][j]) f[i][j] = f[i - 1][f[i - 1][j] + 1];
		if (f[i][j]) st[f[i][j]].push_back(j);
	}
	rep(i, 1, n) sort(all(st[i])), st[i].erase(unique(all(st[i])), end(st[i]));
	rep(i, 1, n) {
		for (int j : st[i]) g[i] = max(g[i], mx[j - 1] + i - j);
		mx[i] = max(mx[i - 1], g[i]);
	}
	return cout << n - mx[n], 0;
}
```
:::

## 100 分解法

发现我们想出 $73\text{pts}$ 的解法之后已经离正解很近了，同样使用倍增的思想，设 $f_i$ 表示前 $i$ 个数合并完之后最少剩多少个数，最坏情况下是什么也合并不了，也就是为 $f_{i-1} + 1$，使用 $st$ 数组记录，$st_{i,j}$ 表示以 $i$ 为右端点，合并出 $a_i + j$ 的区间的左端点的位置的前一个位置（这样子就去除的 $k_i \le 10^9$ 这个大麻烦），那么同样的暴力合并，一步步向前跳即可，设可以合并的区间的左端点为 $j+1$，那么可以得到 $f_i = \min \{ f_j + 1 \}$，那么答案就是 $f_n$ 了。由于最多只能合并 $\log n$ 次，所以复杂度为 $O(n \log n)$。

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
#define all(x) begin(x), end(x)
const int N = 1e6 + 2;
int n, f[N], a[N], res;
vector<int> st[N];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	rep(i, 1, n) {
		int p = i - 1, v; cin >> a[i], v = a[i];
		f[i] = f[i - 1] + 1, st[i].push_back(i - 1);
		while (p && v >= a[p] && v - a[p] < (int)st[p].size())
			// v>=a[p]保证了a[p]可以合并出v，v-a[p]<st[p].size()保证了有方案可以合并
			p = st[p][v - a[p]], v++, f[i] = min(f[i], f[p] + 1), st[i].push_back(p);
			// 合并完之后v+1，p向前跳到左端点的位置的前一个位置
	}
	return cout << f[n], 0;
}
```
:::
