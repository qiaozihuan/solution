设 $dis_i$ 表示从 $i$ 走到储藏室，再走到 $i+1$ 的最小步数。

设 $dp_i$ 表示完成前 $i$ 个人的需求，最少步数。转移时考虑枚举上一次回到储藏室的时机 $j$，那么贡献就是 $dp_j+dis_j+i-j-1$。所以只需要寻找一个等价条件，判断 $j$ 到达储藏室后，能够直接走到 $i$。

容易维护 $f_i,g_i$，分别表示满足前 $i$ 个人，开封的最少饮料瓶数、饮尽的饮料瓶数。由于 $k\leq m$，发现上面的条件，即 $j$ 能向 $i$ 转移，当且仅当 $f_i-g_j\leq m$。

于是直接写 dp 就是 $\mathcal O(n^2)$ 的了。注意 $f,g$ 均不减，则合法的 $j$ 总是一个区间，且区间左端点不左移。查询区间 min，则单调队列优化 dp 即可做到线性。

疑似是最优解。

```cpp
int n, m, k, p, C, dis[MAXN];
int f[MAXN], g[MAXN], cnt[MAXN];
ll dp[MAXN], val[MAXN]; const ll inf = ~0Ull >> 2;

int main() {
	read(n, m, k, p, C);
	rep1(i, 1, n) {
		int x = read(); f[i] = f[i - 1], g[i] = g[i - 1];
		if (!cnt[x]++) ++f[i];
		if (cnt[x] == p) cnt[x] = 0, ++g[i];
		if (C == 2) dis[i] = 2 * i + 1;
		else if (C == 1) dis[i] = 2 * (n - i) + 1;
		else dis[i] = min(2 * i + 1, (n - i) * 2 + 1);
	} dis[0] = val[0] = 1; f[n + 1] = f[n];
	deque <int> q; q.eb(0);
	rep1(i, 1, n) {
		dp[i] = inf;
		while (q.size() && g[q.front()] < f[i] - m) q.pop_front();
		if (q.size()) dp[i] = val[q.front()] + i - 1;
		// rep1(j, 0, i - 1) if (f[i] - m <= g[j]) gmin(dp[i], dp[j] + dis[j] + i - j - 1);
		val[i] = dp[i] + dis[i] - i;
		while (q.size() && val[q.back()] > val[i]) q.pop_back();
		q.eb(i);
	} printf("%lld", dp[n] + 1);
	return 0;
}
```
