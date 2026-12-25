# 『PG2』模拟最大流 【题解】

注意到两个关键点：$k\le7$、$v-u\in[0,k]$（第二点保证了边只从编号小的点往编号大的点连，无后效性）。$k$ 小且无后效性，考虑状压 $dp$。

从最大流角度难以考虑 $dp$ 状态的实际意义，因此从最小割考虑，设 $dp_{i,S}$ 为考虑前 $i$ 个点，$S$ 在二进制下第 $j$ 位（从 $0$ 开始编号）为 $1$ 则表示第 $i-j$ 个点可从 $1$ 走到，为 $0$ 表示不可从 $1$ 走到（即从 $1$ 到此处已被割断），时最少要割掉多少流量，$dp$ 值初始为 $INF$。

$dp_{i,S}$ 可以向 $i+1$ 转移，枚举 $i + 1$ 是否可从 $1$ 到达，若可达，则直接转移：

$$dp_{i+1, (S << 1 | 1)} = \min(dp_{i+1,(S << 1 | 1)},dp_{i,s})$$

若不可达，则需将 $S$ 中为 $1$ 的点与 $i+1$ 相连的边全部割掉：

$$dp_{i+1,S<<1}=\min(dp_{i+1,S<<1},dp_{i,S}+\text{割边掉这些边的代价})$$

因为 $v-u\in[0,k]$，所以从 $i$ 向后转移的时候只需要用到 $[i-k+1,i]$ 这些点（虽然 $i-k$ 可能会向 $i$ 连边，但转移的时候关键在于是否有向 $i+1$ 连接的边，$(i+1)-(i-k+1)=k$，因此只保留到 $i-k+1$ 即可），转移的同时及时通过与上 $(1<<k)-1$ 把 $S$ 中没用的信息删掉即可。

此时能够实现 $O(nk2^k)$，卡卡常能过，发现复杂度中乘进去的 $k$ 是在计算“割掉这些边的代价”时导致的，可以通过预处理优化掉它，实现 $O(n2^k)$。做法：记 $f_{i,S}$ 为割掉 $S$ 中为 $1$ 的点连向 $i+1$ 的边所需的代价，记 $\operatorname{ctz}(S)$ 为 $S$ 在二进制下后导零数量（即尾部连续的 $0$ 的数量），此功能可使用 GNU 标准编译器的 `__builtin_ctz()` 函数实现，OI 系列赛事可用。这时 $f_{i,S} = f_{i,S \oplus (1 << \operatorname{ctz}(S))} + val_{j - \operatorname{ctz}(S)-1,i+1}$。$val_{x,y}$ 为 $x$ 连向 $y$ 的边的权值，没有则为 $0$。

代码：

```cpp
#include <bits/stdc++.h>

using namespace std;
const int N = 8e4 + 10, K = 8; 
int dp[N][1 << K], n, m, k, val[N][K], f[N][1 << K];
void dmin(int& x, int y) { if(x > y) x = y; }
int main() {
	ios::sync_with_stdio(0); cin.tie(0); // 不关同步流可能会 T 至 40，我 T 了好几次。 
	cin >> n >> m >> k;
	const int U = 1 << k, MSK = U - 1;
	int x, y, v;
	for (int i = 1; i <= m; i++) {
		cin >> x >> y >> v;
		if (x == y) continue; // 自环无用，不判可能也没事。 
		val[y][y - x] += v; // 存图时通过两点距离（y - x）储存，与 dp 状态统一，使用 += 避免重边时计算错误。 
	}
	memset(dp, 0x3f, sizeof dp); // 初始化 1。 
	for (int s = 0; s < (1 << (k - 1)); s++)
		dp[1][s << 1 | 1] = 0; // 初始化 2。 
	for (int i = 1; i < n; i++) {
		for (int s = 1; s < U; s++) {
			int p = __builtin_ctz(s);
			f[i][s] = f[i][s ^ (1 << p)] + val[i + 1][p + 1];
		}
	}
	for (int i = 1; i < n; i++) {
		for (int s = 0; s < U; s++) {
			dmin(dp[i + 1][(s << 1) & MSK], dp[i][s] + f[i][s]);
			dmin(dp[i + 1][(s << 1 | 1) & MSK], dp[i][s]);
		}
	}
	int ans = 0x3f3f3f3f;
	for (int s = 0; s < (1 << (k - 1)); s++) {
		dmin(ans, dp[n][s << 1]);
	}
	cout << ans << endl;
	return 0;
} 
```
