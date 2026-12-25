~~出题人你说话，为什么我用平衡树一开始被卡常，结果后面过了？~~

### 题意简述

修改操作：给定 $l, r$，枚举 $i \in [l, r]$。如果 $A_i - A_{i - 1} = -1$，则令所有 $j \geq i$ 的 $A_j$ 增加 $2$；反之则令所有 $j \geq i$ 的 $A_j$ 减少 $2$。

定义差分数组 $D_i = A_i - A_{i - 1}$，我们可以发现：一次操作会对 $D_i (i \in [l, r])$ 的符号取反。

查询操作：给定 $l, r, k$，求有多少个长度为 $t = r - l + 1$ 的序列 $B$ 满足：

- 对于所有 $i(1 \le i < t)$，有 $|B_{i + 1} - B_i| = 1$。
- 对于所有 $i(1 \le i \le t)$，有 $|B_i - A_i| = k$。

1. 若 $k = 0$，显然答案为 $1$。
2. 若 $k \ge 2$，那么有 $B_i = A_i - k$ 或 $B_i = A_i + k$，答案为 $2$。

那么我们只需要看 $k = 1$ 的情况。

设 $B_i = A_i + S_i$，其中 $S_i \in \{1, -1\}$。相邻差的条件为

$$|B_{i + 1} - B_i| = |D_i + S_{i + 1} - S_i| = 1.$$

枚举四种 $(S_i, S_{i + 1})$ 组合，可得转移矩阵 $T_{D_i}$：

$$T_{+1} = \begin{pmatrix}1&1\\0&1\end{pmatrix},
T_{-1} = \begin{pmatrix}1&0\\1&1\end{pmatrix}.$$

并且 $T_{-1} = (T_{+1})^\mathsf{T}$。

整个子段 $[l,r]$ 的方案数等于矩阵乘积

$$P = T_{D_l} T_{D_{l+1}} \cdots T_{D_{r-1}}$$

的所有元素之和。若 $l=r$，$P$ 为单位矩阵，四个元素之和为 $2$。

因此查询转化为：维护差分数组，支持区间符号翻转和区间矩阵乘积查询。

那么直接使用隐式 Treap 来维护差分数组。

### 如何维护（或者说，怎么打）隐式 Treap？

首先，这是我代码里用的变量：

| 变量名 | 含义 |
| - | - |
| `vl` | 该段差分符号 |
| `ln` | 该段长度（请开 `long long`） |
| `mt` | 该段的转移矩阵 ${T_{vl}}^{ln}$ |
| `sm`（别管） | 子树总长度 |
| `pd` | 子树中序遍历顺序的矩阵乘积 |
| `fp` | 子树逆序遍历并转置后的矩阵乘积 |
| `ft` | 懒标记：该子树需要整体符号取反 |

维护：`push_up`

``` cpp
pd[u] = pd[lc] * mt[u] * pd[rc];
fp[u] = fp[lc] * mt[u].transpose() * fp[rc];
```

这里 `fp` 的定义确实非常反人类，但是是这个代码实现的关键。

区间翻转：`apply_flip`

当整个子树符号取反时：

- 每个矩阵变成其转置
- 新的正向乘积就是旧的逆序乘积
- 新的逆序乘积就是旧的正向乘积

``` cpp
vl[u] = -vl[u];
mt[u] = mt[u].transpose();
swap(pd[u], fp[u]);
ft[u] ^= 1;
```

分裂：`split(u, k)`

按长度分裂前 $k$ 个元素。重点是处理切割点在节点内部的情况：

``` cpp
// 切割点落在当前节点内部
ll ofs = k - ls;        // 左半段长度
int nl = new_node(), nr = new_node();
vl[nl] = vl[nr] = vl[u];
ln[nl] = ofs;
ln[nr] = ln[u] - ofs;
mt[nl] = create_mat(vl[nl], ln[nl]);
mt[nr] = create_mat(vl[nr], ln[nr]);
c[nl][0] = c[u][0];     // nl 继承左子树
c[nr][1] = c[u][1];     // nr 继承右子树
```

合并：按随机优先级合并，保证中序遍历顺序。

### 操作流程

修改：
1. 解密得到真实 $l, r$。
2. 差分区间为 $[l-1, r-1]$。
3. 三次分裂取出该区间。
4. 对其调用 `apply_flip`。
5. 合并回去。

查询：
1. 解密得到真实 $l, r, k$。
2. 特判 $k = 0$ 或 $k \ge 2$。
3. $k = 1$ 时取出差分区间 $[l, r-1]$。
4. 取 `pd` 矩阵四元素之和。
5. 合并回去，更新 `lastans`。

时间复杂度 $O(m \log m)$，但是会被卡常。

贴出 AC code。

**警告：本代码被卡常过，不保证可以无 TLE 通过，我用的是优化后的代码，这里先不贴了**

``` cpp
#include<bits/stdc++.h>
#define ios ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
#define pii pair<int, int>
using ll = long long;
using namespace std;
struct IO {
#define mxsz (1 << 21)
	char buf[mxsz], * p1, * p2;
	IO() : p1(buf), p2(buf) {}
	inline char gc() {
		if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, mxsz, stdin);
		return p1 == p2 ? ' ' : *p1++;
	}
	inline ll read() {
		ll r = 0;
		char c = gc();
		bool rev = 0;
		while (c < '0' || c > '9') rev |= (c == '-'), c = gc();
		while (c >= '0' && c <= '9') r = r * 10 + (c ^ 48), c = gc();
		return rev ? ~r + 1 : r;
	}
} io; // 感谢官方大大给出的快读
const ll MOD = 19990721;
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
int rand_prio() {
	return uniform_int_distribution<int>(1, 1000000000)(rng);
}
struct Matrix {
	ll a[2][2];
	Matrix() {
		a[0][0] = a[1][1] = 1;
		a[0][1] = a[1][0] = 0;
	}
	Matrix(ll a00, ll a01, ll a10, ll a11) {
		a[0][0] = a00 % MOD;
		a[0][1] = a01 % MOD;
		a[1][0] = a10 % MOD;
		a[1][1] = a11 % MOD;
	}
	static Matrix I() {
		return Matrix();
	}
	Matrix transpose() const {
		return Matrix(a[0][0], a[1][0], a[0][1], a[1][1]);
	}
	Matrix operator*(const Matrix& other) const {
		Matrix res(0, 0, 0, 0);
		res.a[0][0] = (a[0][0] * other.a[0][0] + a[0][1] * other.a[1][0]) % MOD;
		res.a[0][1] = (a[0][0] * other.a[0][1] + a[0][1] * other.a[1][1]) % MOD;
		res.a[1][0] = (a[1][0] * other.a[0][0] + a[1][1] * other.a[1][0]) % MOD;
		res.a[1][1] = (a[1][0] * other.a[0][1] + a[1][1] * other.a[1][1]) % MOD;
		return res;
	}
};
const int N = 2000005;
int c[N][2], pri[N], vl[N];
ll ln[N], sm[N];
Matrix mt[N], pd[N], fp[N];
bool ft[N];
int nc = 0, rt = 0;
Matrix create_mat(int v, ll length) {
	ll lmod = length % MOD;
	if (v == 1) return Matrix(1, lmod, 0, 1);
	else return Matrix(1, 0, lmod, 1);
}
int new_node() {
	int u = ++nc;
	c[u][0] = c[u][1] = 0;
	pri[u] = rand_prio();
	ft[u] = false;
	sm[u] = 0;
	return u;
}
void push_up(int u) {
	int lc = c[u][0], rc = c[u][1];
	sm[u] = sm[lc] + ln[u] + sm[rc];
	Matrix lprod = lc ? pd[lc] : Matrix::I();
	Matrix rprod = rc ? pd[rc] : Matrix::I();
	pd[u] = lprod * mt[u] * rprod;
	Matrix lflip = lc ? fp[lc] : Matrix::I();
	Matrix rflip = rc ? fp[rc] : Matrix::I();
	fp[u] = lflip * mt[u].transpose() * rflip;
}
void apply_flip(int u) {
	if (!u) return;
	vl[u] = -vl[u];
	mt[u] = mt[u].transpose();
	swap(pd[u], fp[u]);
	ft[u] ^= 1;
}
void push_down(int u) {
	if (ft[u]) {
		apply_flip(c[u][0]);
		apply_flip(c[u][1]);
		ft[u] = false;
	}
}
pii split(int u, ll k) {
	if (!u) return {0, 0};
	push_down(u);
	ll ls = sm[c[u][0]];
	if (k <= ls) {
		auto [l, r] = split(c[u][0], k);
		c[u][0] = r;
		push_up(u);
		return {l, u};
	} else if (k >= ls + ln[u]) {
		auto [l, r] = split(c[u][1], k - ls - ln[u]);
		c[u][1] = l;
		push_up(u);
		return {u, r};
	} else {
		ll ofs = k - ls;
		int nl = new_node(), nr = new_node();
		vl[nl] = vl[nr] = vl[u];
		ln[nl] = ofs;
		ln[nr] = ln[u] - ofs;
		mt[nl] = create_mat(vl[nl], ln[nl]);
		mt[nr] = create_mat(vl[nr], ln[nr]);
		c[nl][0] = c[u][0];
		c[nl][1] = 0;
		push_up(nl);
		c[nr][0] = 0;
		c[nr][1] = c[u][1];
		push_up(nr);
		return {nl, nr};
	}
}
int merge(int l, int r) {
	if (!l || !r) return l + r;
	push_down(l);
	push_down(r);
	if (pri[l] > pri[r]) {
		c[l][1] = merge(c[l][1], r);
		push_up(l);
		return l;
	} else {
		c[r][0] = merge(l, c[r][0]);
		push_up(r);
		return r;
	}
}
int main() {
	ios
	ll n = io.read(), m = io.read();
	if (n > 1) {
		ll nn = n - 1;
		rt = new_node();
		ln[rt] = nn;
		vl[rt] = 1;
		mt[rt] = create_mat(1, nn);
		push_up(rt);
	}
	ll la = 0;
	while (m--) {
		int o = io.read();
		if (o == 0) {
			ll lp = io.read(), rp = io.read();
			ll l = (lp + la) % n + 2;
			ll r = (rp + la) % n + 2;
			ll L = l - 1, R = r - 1;
			auto [lf, mr] = split(rt, R);
			auto [l2, md] = split(lf, L - 1);
			apply_flip(md);
			rt = merge(merge(l2, md), mr);
		} else {
			ll lp = io.read(), rp = io.read(), k = io.read();
			ll l = (lp + la) % n + 1;
			ll r = (rp + la) % n + 1;
			ll ans;
			if (k == 0) ans = 1;
			else if (k >= 2) ans = 2;
			else {
				if (l == r) ans = 2;
				else {
					ll L = l, R = r - 1;
					auto [lf, mr] = split(rt, R);
					auto [l2, md] = split(lf, L - 1);
					Matrix res = md ? pd[md] : Matrix::I();
					ans = (res.a[0][0] + res.a[0][1] + res.a[1][0] + res.a[1][1]) % MOD;
					rt = merge(merge(l2, md), mr);
				}
			}
			ans %= MOD;
			cout << ans << '\n';
			la = ans;
		}
	}
}
```
