有点 /bb 啊。

设 $n = |S|, m = |T|$。首先容易想到 $O(nm^2)$ DP，即设 $dp_{i, j, k}$ 表示 $S'[1 : i]$ 的后缀是 $T[1 : j]$，$S'[n - i + 1 : n]$ 的前缀是 $T[m - k + 1 : m]$，是否存在 $S'[1 : i] = S'[n - i + 1 : n]$。注意到 $m \le 60$，因此猜测正解可能是在暴力 DP 的基础上压位去掉一维。

这东西具体怎么实现呢？因为 $j$ 与 $k$ 是相对独立的，只需要用 $j$ 和 $k$ 判断一下是否有 $S'[i] = S'[n + 1 - i]$，记作 $u_{j, k}$，剩下的就是 $j$ 和 $k$ 独立的转移了。两者本质相同，这里讨论 $j$ 的转移。

定义 $j = 0$ 时有 $S'[i] = S[i]$。讨论一下合法的 $j'$：

- $j = 0$：即当前位置不被覆盖，有 $j' = 0 \lor j' = m$。
- $j = 1$：因为当前位置是 $T$ 的开头，所以可以覆盖之前的 $T$，有 $j' \in [0, m]$。把 DP 值的或和处理出来，令 $dp_{i, m + 1, k} = \operatorname \lor \limits_{j = 0}^m dp_{i, j, k}$，那么有 $j' = m + 1$。
- $j \gt 1$：除了 $j' = j - 1$ 的情况，还有可能上个位置被之后的 $T$ 覆盖了，因此 $j' = j - 1 \lor j' = m$。

把 $k$ 这一维压掉，考虑怎么转移。$k' = k - 1$ 的情况可以直接移位，其它情况都可以特判掉。记 $a \leftarrow b$ 表示 $a := a \lor b$。具体地：

- $dp_{i, j, k} \leftarrow dp_{i - 1, j', k - 1} (k \gt 1)$，临时令 $dp_{i - 1, j', 0} = 0$，即 $dp_{i, j} \leftarrow 2 dp_{i - 1, j'}$（说人话就是 `dp[i][j] |= (dp[i - 1][j'] ^ (dp[i - 1][j'] & 1)) << 1`）。
- 若 $dp_{i - 1, j', m} = 1$，那么 $dp_{i, j, k} \leftarrow u_{j, k}$，即 $dp_{i, j} \leftarrow u_j$。
- 若 $dp_{i - 1, j', 0} = 1$，那么 $dp_{i, j, 0} \leftarrow 1$，即 $dp_{i, j} \leftarrow 1$。
- 若 $dp_{i - 1, j', m + 1} = 1$，那么 $dp_{i, j, 1} \leftarrow 1$，即 $dp_{i, j} \leftarrow 2$。

上面的 DP 只用做到 $i = \lfloor \frac n 2 \rfloor$。设 $x \equiv n \pmod 2$，定义左侧表示 $S[1 : \lfloor \frac n 2 \rfloor]$，右侧表示 $S[\lceil \frac n 2 \rceil, n]$。考虑答案是怎么求，有以下几种情况：

- 左侧的最后一次操作与右侧的最后一次操作是同一个操作，即 $j + x + k = m$。
- 左侧先于右侧操作，那么右侧的最后一次操作不能影响左侧，即 $m - k \le x$。
- 右侧先于左侧操作，那么左侧的最后一次操作不能影响右侧，即 $m - j \le x$。
- 注意上面的情况都钦定了有操作影响 $S[\lfloor \frac n 2 \rfloor]$ 或 $S[\lceil \frac n 2 \rceil]$，因此还要特判一下 $j = k = 0$ 的情况。

做完了，时间复杂度 $O(nm)$，准确来说是 $O(\frac {nm^2} \omega)$，写出来其实也并没有那么 /bb。

```cpp line-numbers
void trans(int i, int j, int k) {
	if((dp[i & 1 ^ 1][k] >> m) & 1) dp[i & 1][j] |= u[t[j]];
	if(dp[i & 1 ^ 1][k] & 1) dp[i & 1][j] |= 1;
	if(dp[i & 1 ^ 1][k]) dp[i & 1][j] |= 2;
	dp[i & 1][j] |= (dp[i & 1 ^ 1][k] ^ (dp[i & 1 ^ 1][k] & 1)) << 1;
}

void solve() {
	cin >> s >> t;
	n = s.size(), m = t.size();
	s = " " + s, t = " " + t + " ";
	dp[0][0] = dp[0][m + 1] = 1ll << (m + 1) | 1;
	rep(i, 1, n >> 1) {
		t[0] = s[i], t[m + 1] = s[n + 1 - i];
		rep(c, 'A', 'Z') u[c] = 0;
		rep(c, 'a', 'z') u[c] = 0;
		rep(k, 0, m) u[t[m + 1 - k]] |= 1ll << k;
		rep(j, 0, m) {
			if(j == 1) trans(i, j, m + 1);
			else trans(i, j, m), trans(i, j, max(j - 1, 0));
			dp[i & 1][j] &= u[t[j]];
			if(dp[i & 1][j]) dp[i & 1][j] |= 1ll << (m + 1);
			dp[i & 1][m + 1] |= dp[i & 1][j];
		}
		rep(j, 0, m + 1) dp[i & 1 ^ 1][j] = 0;
	}
	ans = dp[(n >> 1) & 1][0] & 1;
	rep(j, 0, m) rep(k, 0, m) {
		if(m - j <= (n & 1) or m - k <= (n & 1) or j + k + 1 == m) {
			ans |= (dp[(n >> 1) & 1][j] >> k) & 1;
		}
	}
	if(ans) puts("Yes");
	else puts("No");
	rep(j, 0, m + 1) dp[0][j] = dp[1][j] = 0;
	return;
}
```
