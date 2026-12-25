## 题意
给出大小为 $n$ 的可重集 $S$ 和一个数 $v$，求 $v$ 在 $S$ 的子集异或和中的排名。$1\leq n\leq 10^5$，$1\leq v,a_i\leq 10^9$。

## 题解
我们指出，对于含 $n$ 个数的可重集 $S$，考虑其线性基 $B$，则 $S$ 的所有子集异或和有 $2^{|B|}$ 种本质不同的数，每个数出现 $2^{n-|B|}$ 次。

**证明**：向 $B$ 中插入数时，有 $k$ 个数插入成功，有 $n-k$ 个数插入失败。我们只需证明，对于每个 $B$ 能表出的数 $x$，选择插入失败的数集的任意子集，都有对应方案选择插入成功的数集的子集，使得这两个子集的异或和为 $x$。设 $B$ 中将 $x$ 表出的子集为 $T$，$R=B\backslash T$，从插入失败的数集中选出的子集异或和为 $v$。首先显然 $v$ 能由 $B$ 表出，设将 $v$ 表出的子集为 $V$，我们对其情况进行分类讨论：

- 若 $V\subseteq R$，在 $B$ 中选择 $T\cup V$ 即可。
- 若 $V\subseteq T$，在 $B$ 中选择 $T\backslash V$ 即可。
- 若 $V$ 既不是 $R$ 的子集也不是 $T$ 的子集，我们结合上面两种做法，把 $V$ 拆成 $V_1\subseteq R$ 和 $V_2\subseteq T$，满足 $V_1\cup V_2=V,V_1\cap V_2=\varnothing$，在 $B$ 中选择 $V_1\cup (T\backslash V_2)$ 即可。

因此对于每个 $B$ 能表出的数 $x$，插入失败的数集的 $2^{n-|B|}$ 个子集中的任何一个都能从插入成功的数集中选择对应数集表示出 $x$。**证毕。**

接下来我们只需求出给定的数 $x$ 在 $B$ 的子集异或和中的排名 $rk$，那么 $2^{n-|B|}rk+1$ 就是它在原可重集的子集异或和中的排名了。我们遍历 $x$ 的二进制 $1$ 位就能确定它在 $B$ 中的表出方案，若 $p_i$ 在表出的子集中就令 $rk\leftarrow rk+2^i$，其中 $p_i$ 表示 $B$ 中第 $i$ 小的数。这样就能求出 $rk$ 了。时间复杂度 $\mathcal{O}(n\log{V})$。

## 代码
```cpp
const int N = 1e5 + 5, B = 31, MOD = 10086;

int add_mod(int x, int y) { int res = x + y; return res >= MOD ? res - MOD : res; }
int sub_mod(int x, int y) { int res = x - y; return res < 0 ? res + MOD : res; }

int n, m, k, rk, a[N], p[B + 5], t[B + 5];

int qpow(int a, ll b) {
	int res = 1;
	for (; b; b >>= 1) {
		if (b & 1) res = 1ll * res * a % MOD;
		a = 1ll * a * a % MOD;
	}
	return res;
}

void insert(int x) {
	for (int i = B; ~i; --i) {
		if (!(x >> i & 1)) continue;
		if (!p[i]) { p[i] = x; return; }
		x ^= p[i];
	}
}

int main() {
    ios::sync_with_stdio(false), cin.tie(nullptr);
    cin >> n;
    for (int i = 1, x; i <= n; ++i) cin >> x, insert(x);
    for (int i = 0; i <= B; ++i) if (p[i]) t[k++] = i;
    cin >> m;
    for (int i = 0; i < k; ++i) if (m >> t[i] & 1) rk |= 1 << i;
    rk = 1ll * rk * qpow(2, n - k) % MOD;
    cout << add_mod(rk, 1);
    return 0;
}
```
