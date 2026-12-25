设而不求神了，同时这波给到 Trie 做法。

## 思路

我们看到 $A = B$ 的那一个要求后，我们能够想到，$B$ 能够构造出来，那么说明 $A$ 也是能够用同样的方法得到（~~这不是废话吗~~）。

由于操作是针对每一行、每一列的，我令第 $i$ 行的异或值为 $r_i$，第 $j$ 列的异或值为 $c_j$。

易知：

$$
A_{i, j} = r_i \oplus c_j
$$

我们试图把这个东西转化为一个条件，由于 $r$ 与 $c$ 的值是我们需要定下来的，所以我们尝试化掉这个东西，就得到了：

$$
A_{1, 1} \oplus A_{1, j} \oplus A_{i, 1} \oplus A_{i, j} = 0
$$

这个是能不能构造出 $r$、$c$ 的判合法，记得读入完了再判断，不然读入数据会跑到下一组数据里面。

:::info[Code Pt.I]
```cpp
for (int i = 1; i <= n ; i++) {
  for (int j = 1; j <= m; j++) {
	 if (a[i][j] ^ a[1][1] ^ a[1][j] ^ a[i][1]) {
		print(-1ll);
		putchar('\n');
		return ;
	 }
  }
}
```
:::

你既然都来做蓝题了，那你一定能够聪明地想到，还有一点是不合法的——$r$、$c$ 本身的取值不合法。对于任意的合法的取值方式的 $r_i$，$r_i > 2^{(\log_2{R_i} + 1)}$ 时，是不合法的。

简单的来说，就是由于每次异或的取值不能超过 $R_i$ 与 $C_i$。以 $r$ 的情况为例，我们就可以一次取 $R_i$ 的第 $\left\lfloor\log_2{R_i}\right\rfloor$ 位二进制位，再取 $2^{\left\lfloor\log_2{R_i}\right\rfloor} - 1$，最后异或起来，就可以得到我们的最大值：从二进制第 $0$ 位到第 $\left\lfloor\log_2{R_i}\right\rfloor$ 位全部为 $1$ 的值。

不过别忘了题目要我们做什么——求最少操作次数，也就是说，我们有 $0$、$1$、$2$ 三种花费（嗯就这么叫吧）。

$r$、$c$ 数组看起来很难确定，但是，我们要求的结果 $A$ 是一定的。同时，我们知道 $A_{i, j} = r_i \oplus c_j$，也就是说，我们做一点小宝宝都会的变换：

$$
\begin{aligned}
A_{i, j} &= r_i \oplus c_j\\
c_j &= r_i \oplus A_{i, j}\\
r_i &= c_j \oplus A_{i, j}\\

\Rightarrow c_k &= r_i \oplus A_{i, k},\\
r_k &= c_j \oplus A_{k, j}\\
&= r_j \oplus A_{j, j} \oplus A_{k, j}\\
&= r_i \oplus A_{i, i} \oplus A_{k, i}
\end{aligned} 
$$

有点混乱，但是我们发现，$r_k$ 与 $c_k$ 的表达式，在这一刻有了一个共同的值 $r_i$ 和已知的 $A$。也就是说，我们可以通过一个 $r_i$ 得到所有的 $r$、$c$ 的值。

设而不求神了。那就令 $i = 1$，$r_1 = \varphi$ 吧。这个时候，问题就被转化成了求最优的 $\varphi$，使得操作次数最少。

再回头看看约束条件，结合 $\varphi$ 看看？

$$
\begin{aligned}
r_i &\le 2^{(\log_2{R_i} + 1)} \\
\Rightarrow \varphi \oplus A_{1, 1} \oplus A_{i, 1} &\le 2^{(\left\lfloor\log_2{R_i}\right\rfloor + 1)}\\
\\
c_i &\le 2^{(\log_2{C_i} + 1)} \\
\Rightarrow \varphi \oplus A_{1, i} &\le 2^{(\left\lfloor\log_2{C_i}\right\rfloor + 1)}
\end{aligned}
$$

不错，那么花费呢？

$$
\begin{aligned}
\text{cost\_row} &= 
\begin{cases}
0 & \varphi = A_{1, 1} \oplus A_{i, 1} \\
1 & 0 < \varphi \oplus A_{1, 1} \oplus A_{i, 1} \le R_i \\
2 & R_i < \varphi \oplus A_{1, 1} \oplus A_{i, 1} \le 2^{(\left\lfloor\log_2{R_i}\right\rfloor + 1)} - 1
\end{cases} \\ \\
\text{cost\_column} &= 
\begin{cases}
0 & \varphi = A_{1, i} \\
1 & 0 < \varphi \oplus A_{1, i} \le C_i \\
2 & C_i < \varphi \oplus A_{1, i} \le {2^{(\left\lfloor\log_2{C_i}\right\rfloor + 1)} - 1}
\end{cases}
\end{aligned}
$$

很好， 这就可以了。我们知道，约束条件本质上就是要让 $\left \lfloor \frac{\varphi\oplus A_{1, 1} \oplus A_{i, 1}}{2^{\left\lfloor\log_2{R_i}\right\rfloor}}\right\rfloor = 0$、$\left \lfloor \frac{\varphi\oplus A_{1, j}}{2^{\left\lfloor\log_2{C_i}\right\rfloor}}\right\rfloor = 0$。

什么，你说你看不懂？用人类语言讲，就是 $\varphi$ 与它异或的那个值在超过当前行或列的约束值的最高二进制位上完全相同。也就是说，它限制了在高位有哪些位置是一定要为 $1$。那么不同行、列对同一个高位提出的锁定要求，就有可能出现全局的冲突问题。我们可以通过存储全局的限制条件，检验当前的行、列约束是否合法。

:::info[Code Pt.II]
```cpp
// 表示异或的那一坨、本行或本列的要求
inline bool check(int v, int mval) {
	// 找到限制的最高位
	int p = (mval > 0) ? 32 - __builtin_clz(mval) : 0;
	if (p >= 30) {
		return true;
	}
	int nmsk = ((1 << 30) - 1) ^ ((1 << p) - 1);
	if ((msk & nmsk) != 0) {
		if ((val & msk & nmsk) != (v & msk & nmsk)) {
			return false;
		}
	}
	val = (val & msk) | (v & nmsk);
	msk |= nmsk;
	return true
}
```
:::

最后，我们思考如何省掉最多的操作个数。对于二进制中自由的低位，使用暴力枚举肯定超时。

那，怎么省呢？我们发现我们可以把所有的省操作的条件建成一棵 01-Trie，作树上的节点权值存在。这个时候，寻找最优的 $\varphi$ 的值就转化成在 01-Trie 树上自顶向下进行决策，寻找一条能累加到最大权值和的路径。

当然如果路径在低位走到了叶子节点，说明剩余的位完全自由，我们已经得到了该前缀下的最高收益。

:::info[Code Pt.III]
```cpp
inline void add(int v, int mval) {
	int u = 1;
	for (int i = 29; i >= 0; i--) {
		int vb = (v >> i) & 1;     // v 在这一位是 0 还是 1
		int mb = (mval >> i) & 1;  // mval 在这一位是 0 还是 1

		if (mb == 1) {
			// φ 对应位和 vb 相同，在这一个位置结果符合要求（< mval）
			if (ch[u][vb] == 0) {
				tot++;
				ch[u][vb] = tot;
			}
			// 标记省了一次操作
			w[ch[u][vb]]++;
			// 拓展 φ 对应位和 vb 相反的情况
			if (ch[u][vb ^ 1] == 0) {
				tot++;
				ch[u][vb ^ 1] = tot;
			}
			u = ch[u][vb ^ 1];
		} else {
			// 异或结果一定要为 0
			if (ch[u][vb] == 0) {
				tot++;
				ch[u][vb] = tot;
			}
			u = ch[u][vb];
		}
	}
	w[u]++; // 走到了最底端说明合法，标记这个点省了一次操作
	
	// φ 和 v 完全一样
	u = 1; // 回到起点
	for (int i = 29; i >= 0; i--) {
		int vb = (v >> i) & 1; // 每一位与 vb 相同
		if (ch[u][vb] == 0) {
			tot++;
			ch[u][vb] = tot;
		}
		u = ch[u][vb];
	}
	// 可行，多省一次所以只 +1
	w[u]++;
}
```
:::

接着，愉快地在 Trie 上搜索吧，注意判断边界条件。

:::info[Code Pt.IV]
```cpp
inline void dfs(int u, int b, int curw) {
	// 掉出了 Trie，更新答案
	if (!u) { 
		if (curw > maxw) {
			maxw = curw;
		}
		return;
	}
	curw += w[u];
	// 走到底了，更新答案
	if (b < 0) {
		if (curw > maxw) {
			maxw = curw;
		}
		return;
	}
	
	// 要求
	int rq = -1; // -1 代表没要求
	
	if (((msk >> b) & 1) != 0) { 
		// 这一位要求为 1
		rq = (val >> b) & 1;
	}
	if (rq != -1) {
		// 有要求
		dfs(ch[u][rq], b - 1, curw);
	} else {
		// 没有要求
		dfs(ch[u][0], b - 1, curw);
		dfs(ch[u][1], b - 1, curw);
	}
}
```
:::

最后输出答案就好。
