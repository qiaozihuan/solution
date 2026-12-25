赛时被自己蠢笑了，因为看完 $d_{b_i} \le d_{b_{i + 1}}$ 就忘了，一度认为不可做（。

****

首先有 $d_{b_i} \le d_{b_{i + 1}}$ 的限制，又要满足 $S_1 = \cap_{i = 2}^{k + 1} S_i$，所以至少需要满足所有的点都选在同一深度。

对于每一个节点 $i$，我们将它子树中最深的深度 $D_i$ 预处理出来。

然后开始逐层考虑。

先固定这一层存在的 $D_u$ 为 $v$，并作为 $b_1$，记这一层的 $v$ 出现数量为 $G_{v}$，比 $v$ 大的所有节点数量为 $F_{v}$。

发现满足 $S_1 = \cap_{i = 2}^{k + 1} S_i$ 的情况当且仅当：

- $G_{v}$ 必须 $\geq 2$，不然其他节点不可能并起来等于它，下面的讨论都在此基础上开展。

- 先选出一个 $D_y = v$，然后再选出 $k - 2$ 个节点的 $D$ 均大于等于 $v$ 即可。

:::info[方案数]
考虑先从 $G_{v}$ 中选出 $m(m\geq 2)$ 个，再从 $F_{v}$ 中选出 $k - m$ 个，然后任意固定一个点当 $b_1$：

$$
\sum_{m = 2} m \binom{G_{v}}{m} \binom{F_{v}}{k - m}
$$

可以化简为：

$$
G_{v} [\binom{G_{v} + F_{v}}{k - 1} - \binom{F_{v}}{k - 1}]
$$
:::

- 把所有 $> v$ 的先选走，剩下留给根节点 $1$ 刚好选到 $v$。

:::info[方案数]
只有刚好大于 $v$ 的数量有 $k - 1$ 个的时候才有可能。

方案数就是 $G_{v}$（任意一个作为开头）。
:::

预处理组合数把上面两种情况加起来，最后再乘一个 $(k - 1)!$ 即可（后面 $k - 1$ 个没有固定），有一点边界需要判一下。

时间复杂度 $O(n\log n)$ 需要排序。

:::success[Code]
```c++
void dfs (i64 u, i64 fa) noexcept {
	dep[u] = dep[fa] + 1, mdep[u] = dep[u];
	
	for (auto it : G[u]) {
		if (it != fa) {
			dfs (it, u);
			mdep[u] = std::max (mdep[it], mdep[u]); /*预处理出深度和每个点的最大深度*/
		}
	}
}

std::map <i64, i64> V[MAXN]; /*处理出每一个深度相同的 D_u 有多少*/

int main() noexcept{
	// freopen ("divide.in", "r", stdin);
	// freopen ("divide.out", "w", stdout);
	read (n, k); init ();
	
	for (i32 i = 2; i <= n; i++) {
		i64 x; read (x);
		G[x].push_back (i); /*读入图*/
	}
	
	dfs (1, 0); /*预处理*/
	
	for (i32 i = 1; i <= n; i++)
		V[dep[i]][mdep[i]]++; /*预处理*/
	
	for (i32 i = 1; i <= n; i++) {
		cnt = 0;
		for (auto it : V[i])
			p[++cnt] = it.second; /*先把有哪些值扒拉下来*/
		b[cnt] = p[cnt], b[cnt + 1] = p[cnt + 1] = 0;
		for (i32 j = cnt - 1; j > 0; j--)
			b[j] = b[j + 1] + p[j]; /*b 数组是 F*/
		
		for (i32 j = 1; j <= cnt; j++) {
			if (b[j] >= k + 1) { /*情况一*/
				i64 c = b[j], g = p[j], d = b[j + 1];
				(ans += g * (C (g + d - 1, k - 1) - C (d, k - 1) + mod) % mod) %= mod;
			} 
			if (b[j] >= k + 1 && b[j + 1] == k - 1) /*情况二*/
				(ans += p[j]) %= mod;
		}
	
	put (ans * fac[k - 1] % mod); /*最后对没有固定顺序的 k - 1 个全排列一下*/
    return 0;
}
```
:::
