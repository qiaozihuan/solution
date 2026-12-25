## 题意

你有一棵 $n$ 个点的根节点为 $1$ 的有根树，现在你要对这棵树进行剪枝，每次你可以选择一个还未被剪掉的节点 $u$ 进行操作，然后剪掉 $u$ 的子树所有点（包括 $u$）。当且仅当你剪掉 $1$ 时，操作停止。

你需要在第 $k$ 次剪枝时对 $x$ 进行操作，而非仅仅将其剪掉，即你不能在第 $k$ 次及以前对其祖先进行操作使其被连带剪掉。 

求有多少种不同的操作序列，答案对 $10^9+7$ 取模。

$n \le 5000$.

## 思路

限制相当于是祖先不能比自己的后代操作得更早。
因为我们最终只关心 $x$ 在最终操作序列中的位置，那么对于不在 $1 \leadsto x$ 这条链上的点，其子树内不包含 $x$，故其子树内操作序列具体顺序如何我们并不关心，只需要记录长度信息。

设 $f_{u, i}$ 表示 $u$ 子树内长度为 $i$ 的操作序列的个数，转移平凡：

先不考虑 $u$ 操作情况，合并所有子树，显然是无限制合并，单次转移如下：
$$
f'_{u, i + j} \xleftarrow{+} f_{u, i} \times f_{v, j} \times \binom {i + j} i
$$

最后考虑 $u$ 是否操作，操作则只能加到最后面，有转移：
$$
f'_{u, i} \xleftarrow{:=} f_{u, i} + f_{u, i - 1} 
$$

---

对于一个链上的点 $u \not = x$，设其在链上的儿子为 $v$，则称 $u$ 的非链子树为 $\mathrm{subtree}_u \setminus \mathrm{subtree}_v$。

接着考虑链上的情况，此时一种想法是从下往上考虑这条链，设当前走到 $u$，就往操作序列里面合并上 $u$ 的非链子树。

那么为了计算最终 $x$ 前面恰好有 $k - 1$ 个操作的方案数，我们需要实时记录当前操作序列里面 $x$ 前面有多少个点。另外，$u$ 这里新插入的操作可以放在原来操作序列的任何位置，包括 $x$ 的后面，也就是还需要记录 $x$ 后面有多少个操作，复杂度炸了。

考虑从上往下走，设当前走到链上从上往下第 $i$ 个点，编号为 $u$。同样地，为了计算最终 $x$ 前面恰好有 $k - 1$ 个操作的方案数，我们需要维护一个 $j$ 表示当前操作序列中 $u$ 前面有多少个。这里就很妙了，$u$ 往下走时，后面的操作都不能插入到 $u$ 后面，这是题目条件严格限制的，于是就不需要再记录 $u$ 后面有多少个操作了，状态复杂度 $\mathcal O(n ^ 2)$。

考虑转移，从上往下走，每次把当前点 $u$ 的非链子树的操作序列合并进去，转移方程：

设 $g_{i, j}$ 为链从上往下走到第 $i$ 个点 $u$，此时 $u$ 前面有 $j$ 个操作。

操作 $u$ 时：
$$
g_{i, j} \leftarrow \binom j k f_{u, k} \left( \sum _ {j' \ge j - k} g_{i - 1, j'} \right) \\
$$

显然可以后缀和优化一下做到每个 $k$ 都 $\mathcal O(1)$ 转移。
组合意义即为先将 $u$ 插入到 $[1, j']$ 中，再枚举 $k$ 表示第 $i$ 个点非链子树里合并过来的序列长度，再卷积一下。

但这里有一个小问题，以上所有讨论都基于第 $i$ 个点本身是操作的，如果不操作呢？把 $u$ 的定义改成第 $i$ 个点及其祖先中深度最大的，操作的点即可。

那么还有转移，即不操作 $u$ 时：
$$
g_{i, j} \leftarrow \binom j k f_{u, k} \times g_{i - 1, j - k}
$$

那么就做完了，时间复杂度 $\mathcal O (n ^ 2)$。

## 代码

代码实现里，$g$ 的计算是先在一个点父亲出处理出 $\sum _ k \left( \left( \sum \limits _ {j' \ge j - k} g_{i - 1, j'} \right) + g_{i - 1, j - k} \right)$，在遍历到该点本身时和 $f$ 卷积起来。

[Submission](https://www.luogu.com.cn/record/301860019)

```cpp
const int N = 5005;
const ll mod = 1e9 + 7;

int n, k, x;
vector<int> tr[N];
bool chain[N];
int fa[N], siz[N];
vector<ll> f[N], g[N], suf[N];

void add(ll &a, ll b){ a = (a + b) > mod ? (a + b - mod) : (a + b); }
void sub(ll &a, ll b){ a = (a - b) < 0 ? (a - b + mod) : (a - b); }

ll frac[N], inv[N];
ll qpow(ll a, ll b){
	ll res = 1;
	while(b){
		if(b & 1) res = res * a % mod;
		a = a * a % mod;
		b >>= 1;
	}
	return res;
}
void init_math(){
	frac[0] = 1;
	rep(i, 1, n) frac[i] = frac[i - 1] * i % mod;
	inv[n] = qpow(frac[n], mod - 2);
	per(i, n - 1, 0) inv[i] = inv[i + 1] * (i + 1) % mod;
}
ll binom(int a, int b){
	if(a < b || a < 0 || b < 0) return 0;
	return frac[a] * inv[b] % mod * inv[a - b] % mod;
}

vector<ll> merge(const vector<ll> &a, const vector<ll> &b){
	vector<ll> c(a.size() + b.size() - 1, 0);
	rep(i, 0, (int)a.size() - 1) if(a[i])
		rep(j, 0, (int)b.size() - 1) if(b[j])
			add(c[i + j], binom(i + j, i) * a[i] % mod * b[j] % mod);
	return c;
}
void dfs1(int u){
	siz[u] = 1;
	for(int v : tr[u]){
		if(v == fa[u]) continue;
		fa[v] = u;
		dfs1(v);
		if(chain[v]) chain[u] = 1;
		siz[u] += siz[v];
	}
}
void dfs2(int u){
	f[u].assign(1, 1);
	for(int v : tr[u]){
		if(v == fa[u]) continue;
		dfs2(v);
		if(chain[v]) continue;
		f[u] = merge(f[u], f[v]);
	}
	if(!chain[u]){
		f[u].push_back(0);
		per(i, (int)f[u].size() - 1, 1) add(f[u][i], f[u][i - 1]);
	}
}
void dfs3(int u){
	g[u] = merge(g[u], f[u]);
	suf[u].assign(g[u].size(), 0);
	
	ll sum = 0;
	per(i, (int)g[u].size() - 1, 0){
		add(sum, g[u][i]);
		suf[u][i] = sum;
	}
	
	for(int v : tr[u]){
		if(v == fa[u] || !chain[v]) continue;
		if(v == x) g[v] = suf[u];
		else{
			g[v] = g[u];
			rep(i, 0, (int)g[v].size() - 1) add(g[v][i], suf[u][i]);
		}
		dfs3(v);
	}
}
void Solve(){
	n = read(), k = read(), x = read();
	chain[x] = 1;
	rep(i, 1, n - 1){
		int u = read(), v = read();
		tr[u].push_back(v);
		tr[v].push_back(u);
	}
	
	init_math();
	dfs1(1);
	dfs2(1);
	g[1].assign(1, 1);
	dfs3(1);
	
	if(k - 1 < (int)g[x].size()) write(g[x][k - 1]);
	else write(0);
}

```
