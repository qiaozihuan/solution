哦很好的一道题啊，不过比较套路就是了。

首先肯定要树上差分。不妨设每个点的新权值 $nw_u = w_{u} - w_{fa}$。那么每个点的实际权值就是它到根的路径和。于是两个操作被等价成：

- 操作 $1$：任意选取一个点 $u$，并将 $a_u$ 加上 $1$。

- 操作 $2$：任意选取一个叶子 $u$，设 $u$ 到根的路径是 $\{p\}$。将与 $p$ 直接相连且不属于 $p$ 的点 $v$ 的权值加上 $1$。最后将根节点权值 $-1$。

可以发现除了对于根节点，其他点无论怎么操作权值都变大。即若存在 $u \ge 2$ 使得 $nw_u > 0$ 则无解。

可以发现，如果一个点权值是负的，则可以通过操作 $1$ 将其变成 $0$。因此接下来如果 $nw_1 \le 0$ 则一定有解。

接下来考虑 $nw_1 > 0$ 的情况。这需要看用操作 $2$ 最多能减掉多少。

不妨设 $f_u$ 表示以 $u$ 为根的子树，它的叶子最多能减掉多少。考虑一下怎么转移。

假设 $u$ 的儿子集合是 $\{son(u)\}$，大小为 $|son(u)|$。则我们需要对每个儿子都选择一个值贡献到 $u$ 上。假设 $v$ 的贡献是 $b_v$。首先要满足 $b_v \le f_v$。

由于每个值一定不能给他弄成正的，所以这里还有别的限制。不妨设 $s = \sum_{v \in son(u)} b_i$。$\forall v \in son(u)$，都应该满足 $s - b_v \le lim_v$，其中 $lim_v = |nw_v|$。

这个限制怎么理解呢？其实就是说，对于所有不经过 $v$ 且经过 $u$ 的那些路径（我指经过 $u$ 的），$v$ 一定与他们直接相邻；但是经过 $v$ 的则不是。因此这种方案下，$nw_v$ 在操作二下增加了 $s - b_v$。而它又必须是负的。

上面我们得到了两个限制：$s - lim_v \le b_v \le f_v$。由于 $s$ 的大小一定具有单调性，所以可以进行二分。

不妨设当前二分到的就是 $s$。如何检查 $s$ 是否合法呢？

首先假设所有的 $b_v$ 都取到了上界即 $f_v$。如果他们的和仍然小于 $s$，说明 $s$ 无法达到。

否则，假设所有 $b_v$ 都取到了下界即 $\max\{s - lim_v, 0\}$。如果有某个 $b_v > f_v$ 则也是不符合条件的。他们的和 $s'$ 如果大于 $s$，那么也说明 $s$ 是不可取到的。其他情况下都是合法的。

这样去转移可以得到 $f_1$。如果 $f_1 \ge |nw_1|$，则说明可以将 $1$ 减成 $0$。否则不能。

时间复杂度 $O(n \log V)$。

```cpp
const int N = 100010;
const int INF = 1e13;
int f[N], fa[N], nw[N], w[N], n;
vector<int> E[N]; int id;
int lim[N], b[N];
bool check(int u, int mid) {
	int m = E[u].size(); int s = 0;
	rop(i, 0, m) s += f[E[u][i]];
	if (s < mid) return 0;
	rop(i, 0, m) b[i] = max(0ll, mid - lim[i]);
	s = 0; rop(i, 0, m) s += b[i];
	if (s > mid) return 0; return 1;
}
void dfs(int u) {
	int m = E[u].size();
	if (!m) { f[u] = INF; return; }
	for (auto v : E[u]) dfs(v);
	rop(i, 0, m) lim[i] = abs(nw[E[u][i]]);
	int mn = INF; rop(i, 0, m) mn = min(mn, f[E[u][i]] + lim[i]);
	int l = 0, r = mn;
	while (l < r) {
		int mid = l + r + 1 >> 1;
		if (check(u, mid)) l = mid;
		else r = mid - 1;
	} f[u] = l;
}
void sub(int o) {
	read(n);
	rep(i, 1, n) f[i] = 0;
	rep(i, 2, n) read(fa[i]);
	rep(i, 1, n) E[i].clear();
	rep(i, 1, n) E[fa[i]].push_back(i);
	rep(i, 1, n) read(w[i]);
	rep(i, 1, n) nw[i] = w[i] - w[fa[i]];
	rep(i, 2, n) if (nw[i] > 0) {
		return puts("Shuiniao"), void();
	} dfs(1); 
	if (f[1] >= w[1]) puts("Huoyu");
	else puts("Shuiniao"); return;
}
signed main() {
	read(id); read(T);
	rep(o, 1, T) sub(o);
	return 0;
}
```
