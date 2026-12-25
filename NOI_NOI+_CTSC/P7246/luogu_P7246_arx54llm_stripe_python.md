摘自[再谈铲雪](https://www.luogu.com.cn/article/oa00d5vv)。

考虑解决如下形式的问题：

> 给你无向图 $G$，点带权，一次操作将一个特定子图 $G'$ 上所有点的点权减去 $1$，问元素全变成 $0$ 的最少操作数。

## 2.3 树上铲雪

我们会先给出两个前置题目。

### 2.3.1 链上双点铲雪

> $G$ 为链，$G'$ 为任意两点。只需判断可行性而无需最优化。

::::info[提示 1]
去看环上铲雪。你是否得到了一些必要条件？
::::

::::info[提示 2]
能否通过构造说明这些条件是充分的？
::::

:::::success[题解]
我们记 $n$ 为序列长度，$a$ 为序列。

设 $S=\sum \limits_{i=1}^n a_i,M=\max \limits_{i=1}^n a_i$。当且仅当 $S$ 为偶数且 $2M \le S$ 时可行。

::::info[严格证明]
:::info[必要性]{open}
首先 $S$ 为奇数显然不可行。

若 $M > \dfrac{1}{2} S$，则最大值无法被其他数字消去。

由此证明 $S$ 为偶数和 $2M \le S$ 为可行的必要条件。
:::

:::info[充分性]{open}
进行归纳构造。首先容易验证 $n \le 2$ 可行。

仿照环上铲雪的证明，只需重复操作至 $0$ 在序列中。由于 $2M \le S$，一定可以构造出这种情况，于是忽略 $0$ 后得到了若干规模在 $[0,n-1]$ 中的子问题，归纳即可。 
:::
::::
:::::

### 2.3.2 树上双叶铲雪

> $G$ 为树，$G'$ 为一条从叶子到叶子的路径。只需判断可行性而无需最优化。这是 [AGC010C](https://www.luogu.com.cn/problem/AT_agc010_c)。

::::info[提示 1]
先找到一个根，自底向上求一些信息。
::::

::::info[提示 2]
如果我们得到了儿子到父亲的一条路径，这条路径有几种选择？
::::

::::info[提示 3]
去看链上双点铲雪的结论。尝试用数学语言刻画合法的充要条件。
::::

:::::success[题解]
特判 $n=2$。然后选择一个度数不为 $1$ 的点为根。

定义“线头”为一条可以从儿子到父亲的路径。

记 $f_u$ 为 $u$ 作儿子的线头数目，然后设 $s_u=\sum \limits_{v \in \operatorname{son}(u)} f_v$，即 $u$ 作父亲的线头数目。

线头有两种选择：继续向上延伸，或者拐向另一个儿子（我们称这是两个线头合并）。二者的数目分别为 $f_u$ 和 $\dfrac{s_u-f_u}{2}$。容易在 $u$ 处列出方程：

$$
a_u=f_u+\dfrac{s_u-f_u}{2}
$$

移项得

$$
f_u=2a_u-s_u
$$

直接自底向上统计 $f,s$ 即可。考虑可行的必要条件：

- $\forall u, f_u \in [0,a_u]$。这是显然的。
- $\forall v \in \operatorname{son(u)},\max f_v \le a_u$。这是两条线头合并的要求，可以发现这等价于链上双点铲雪。

最终还要求根节点没有线头，即 $f_{\operatorname{root}}=0$。充分性照搬链上双点铲雪的构造即可。

有一些处理细节，给出代码。

:::info[代码]

```cpp
constexpr int N = 1e5 + 86;
int tot = 0, head[N];
struct Edge {int next, to;} edge[N << 1];
void add_edge(int u, int v) {edge[++tot].next = head[u], edge[tot].to = v, head[u] = tot;}

int n, a[N], d[N];
long long f[N], s[N];
bool dfs(int u, int fa) {
	if (d[u] == 1) return f[u] = a[u], true;
	long long mx = 0;
	for (int j = head[u]; j != 0; j = edge[j].next) {
		int v = edge[j].to;
		if (v == fa) continue;
		if (!dfs(v, u)) return false;
		s[u] += f[v], mx = max(mx, f[v]);
	} 
	f[u] = 2 * a[u] - s[u];
	return 0 <= f[u] && f[u] <= a[u] && mx <= a[u];
}

void _main() {
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> a[i];
	if (n == 2) return cout << (a[1] == a[2] ? "YES" : "NO"), void();
	for (int i = 1, u, v; i < n; i++) cin >> u >> v, add_edge(u, v), add_edge(v, u), d[u]++, d[v]++;
	int rt = 1;
	for (int i = 1; i <= n; i++) if (d[i] > 1) rt = i; 
	cout << (dfs(rt, -1) && f[rt] == 0 ? "YES" : "NO");
}
```

:::
:::::

### 2.3.3 真·树上铲雪

> $G$ 为树，$G'$ 为一条简单路径。这是 [P7246](https://www.luogu.com.cn/problem/P7246)，即本题。

::::info[提示 1]
拓展一下树上双叶铲雪的线头思想。
::::

::::info[提示 2]
考虑刻画每个节点的线头合并次数。
::::

:::::success[题解]
仍然记 $f_u$ 为 $u$ 作儿子的线头数目，且 $s_u=\sum \limits_{v \in \operatorname{son}(u)} f_v$。但是由于不要求路径端点为叶子，因此它不满足树上双叶铲雪的递推式。

设 $c_u$ 为 $u$ 节点处线头合并次数，则它对答案的贡献为 $\max(0,a_u-s_u+c_u)-c_u$。结论为 $c_u$ 取到上界时，答案最小。我们考虑求出 $c_u$。

- 显然 $c_u \le a_u$。
- $c_u$ 于来源所有儿子，因此其不能超过儿子的贡献，也即 $c_u \le \sum f_v -a_u$。
- 线头合并需要至少两条，因此 $c_u \le \lfloor \dfrac{1}{2} \sum f_v \rfloor$。
- 考虑木桶效应，$\max f_v$ 也会造成无法继续合并，于是 $c_u \le \sum f_v-\max f_v$。

综合以上四条我们得到：

$$
\begin{aligned}
f_u&=a_u-c_u\\
c_u&=\max(0,\min(a_u,\sum f_v-a_u, \lfloor \dfrac{\sum f_v}{2} \rfloor, \sum f_v -\max f_v))
\end{aligned}
$$

得到 $c$ 以后，$f,s$ 自底向上计算即可。给出代码。

::::info[代码]

```cpp
int opt, n, seed, a[N], u[N], v[N];
int tot = 0, head[N];
struct Edge {
	int next, to;
} edge[N << 1];
inline void add_edge(int u, int v) {
	edge[++tot].next = head[u], edge[tot].to = v, head[u] = tot;
}
long long f[N], s[N], c[N], ans;
void dfs(int u, int fa) {
	long long mx = 0;
	for (int j = head[u]; j != 0; j = edge[j].next) {
		int v = edge[j].to;
		if (v == fa) continue;
		dfs(v, u), s[u] += f[v], mx = max(mx, f[v]);
	}
	c[u] = max(0LL, min<long long>({a[u], s[u] - a[u], s[u] / 2, s[u] - mx}));
	ans += max(0LL, a[u] - s[u] + c[u]) - c[u];
	f[u] = a[u] - c[u];
}

void _main() {
	cin >> opt;
	if (opt == 1) {
		cin >> n;
		for (int i = 1; i <= n; i++) cin >> a[i];
		for (int i = 1; i < n; i++) cin >> u[0] >> v[0], add_edge(u[0], v[0]), add_edge(v[0], u[0]);
	} else {
		cin >> seed >> n;
		Generate::n = n, Generate::seed = seed, Generate::RS(a, u, v);
		for (int i = 1; i < n; i++) add_edge(u[i], v[i]), add_edge(v[i], u[i]);
	}
	dfs(1, -1);
	cout << ans;
}
```

::::

::::info[感性理解]{open}
把线头合并变成延伸的话，可以在当前位置减少一次操作，但会支付未来的两次操作，故一定不优。必要性已经证明。
::::

::::info[严格证明]
必要性其实在分析的过程中已经证明了，我们需要说明充分性。

:::info[充分性]{open}
考虑调整法，即说明 $c_u$ 减小不优。

设 $S=\sum f_v$。当 $a_u > S$ 时，根据递推式知 $c_u=0$，无法调整。

而对于 $a_u \le S$，$c_u \gets c_u-1$ 时 $f_u \gets f_u+1,s_u \gets s_u+2$，答案变化量为 $-1+1+2=2>0$。

因此 $c_u \gets c_u-1$ 只会使得答案变大。 
:::
::::
:::::
