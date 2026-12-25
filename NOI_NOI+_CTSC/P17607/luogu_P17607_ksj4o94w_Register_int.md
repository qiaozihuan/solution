本题是签到。你问我为啥就这点人过吗，我感觉可能是榜太歪了根本没多少人开导致的。

我们将删除以标记的方式进行记录。设点 $u$ 在第 $t_u$ 时刻开始生长的（$t_1=0$，若没有标记可以从祖先递推得到 $t_u$），那么它就祖先而言的贡献其实是：

- 将这部分子树换成了自己长出来的子树。

设 $u$ 上次长出来是在时刻 $t'_u$，那么其贡献应该新子树减旧子树，即为：

$$w(u,T-t_u)-w(u,T-t'_u)$$

其中 $T$ 为当前时刻，$w(u,k)$ 表示 $u$ 为根的深度为 $k$ 的满二叉树的所有点编号之和（根深度为 $0$）。

直接将原树视作 Trie 维护，那么我们需要维护每个节点上的修改与子树内贡献和。

对于删除操作，我们先在 Trie 上找到对应的点 $u$。之后，将 $u$ 子树内的所有节点全部删除，向上更新子树贡献和即可。对于查询，答案就是 $w(u,T-t'_u)$ 加上子树内的贡献和。

但是 $w$ 内的 $T$ 还没拆出来。考虑计算 $w(u,k)$ 的值：

$$
\begin{aligned}
w(u,k)&=\sum^k_{i=0}\sum^{2^i-1}_{j=0}\left(u\times 2^i+j\right)\\
&=\sum^k_{i=0}\left(u\times 4^i+\frac{2^i(2^i-1)}2\right)\\
&=u\sum^k_{i=0}4^i+\frac12\sum^k_{i=0}\left(4^i-2^i\right)\\
&=\frac{4^{k+1}-1}3\times u+\frac12\left(\frac{4^{k+1}-1}3-\left(2^{k+1}-1\right)\right)\\
\end{aligned}
$$

于是有：

$$
\begin{aligned}
w(u,T-k)&=\frac{4^{T-k+1}-1}3\times u+\frac12\left(\frac{4^{T-k+1}-1}3-\left(2^{T-k+1}-1\right)\right)\\
&=\left(\frac16+\frac13u\right)4^{T-k+1}-2^{T-k}+\left(\frac13-\frac13u\right)\\
&=\left(\frac16+\frac13u\right)4^{-k+1}4^T+\left(-2^{-k}\right)2^T+\left(\frac13-\frac13u\right)\\
&=A4^T+B2^T+C\\
\end{aligned}
$$

可以发现是关于 $2^T$ 的函数。于是只要维护 $A,B,C$ 的和，查询时代入 $T$ 即可。总时间复杂度 $\mathcal{O}(n\log V)$。
:::info[std]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 1.2e7 + 10;
const int mod = 998244353;
const int mod1 = mod - 1;
const int inv3 = (mod + 1) / 3;
const int inv6 = (mod + 1) / 6;

inline int add(int x, int y) { return x += y, x < mod ? x : x - mod; }
inline int sub(int x, int y) { return x -= y, x < 0 ? x + mod : x; }
inline void cadd(int &x, int y) { x += y, x < mod || (x -= mod); }
inline void csub(int &x, int y) { x -= y, x < 0 && (x += mod); }

inline 
int qpow(int b, int p) {
	int res = 1;
	for (; p; p >>= 1, b = (ll)b * b % mod) if (p & 1) res = (ll)res * b % mod;
	return res;
}

struct node {
	int a, b, c;
	node(int a = 0, int b = 0, int c = 0) : a(a), b(b), c(c) {}
	node operator + (const node &rhs) const { return node(add(a, rhs.a), add(b, rhs.b), add(c, rhs.c)); }
	node operator - (const node &rhs) const { return node(sub(a, rhs.a), sub(b, rhs.b), sub(c, rhs.c)); }
	int operator () (ll T) {
		int x = qpow(2, T % mod1);
		return ((ll)a * x % mod * x + (ll)b * x + c) % mod;
	}
};

inline 
node w(ll u, ll k) {
	k %= mod1, u %= mod; return node(
		(inv6 + (ll)u * inv3) % mod * qpow(4, mod1 - k + 1) % mod, 
		sub(mod, qpow(2, mod1 - k)), (ll)(mod - u + 1) * inv3 % mod
	);
}

int c[MAXN][2], fa[MAXN]; int cnt = 1;

ll t[MAXN]; node f[MAXN], sum[MAXN];

void erase(int p) {
	if (!p) return ; erase(c[p][0]), erase(c[p][1]);
	c[p][0] = c[p][1] = 0, fa[p] = 0;
	t[p] = 0, f[p] = sum[p] = node();
}

inline 
void insert(ll u, ll dt) {
	int len = __lg(u), p = 1;
	for (int i = len - 1; ~i; i--) {
		if (!c[p][u >> i & 1]) {
			c[p][u >> i & 1] = ++cnt;
			fa[cnt] = p, t[cnt] = t[p] + 1;
		}
		p = c[p][u >> i & 1];
	}
	if (dt <= t[p]) return ;
	erase(c[p][0]), erase(c[p][1]), c[p][0] = c[p][1] = 0;
	f[p] = w(u, dt) - w(u, t[fa[p]] + 1), t[p] = dt;
	for (node tmp = f[p] - sum[p]; p; p = fa[p]) sum[p] = sum[p] + tmp;
}

inline 
int query(ll u, ll k) {
	int len = __lg(u), p = 1;
	for (int i = len - 1; ~i; i--) {
		if (!c[p][u >> i & 1]) {
			c[p][u >> i & 1] = ++cnt;
			fa[cnt] = p, t[cnt] = t[p] + 1;
		}
		p = c[p][u >> i & 1];
	}
	if (k < t[p]) return 0;
	return (w(u, t[fa[p]] + 1) + sum[p])(k);
}

int n, op; ll k, T;

int main() {
    for (*t = -1, scanf("%d", &n); n--; ) {
    	scanf("%d%lld", &op, &k);
    	if (op == 0) T += k;
    	else if (op == 1) insert(k, T);
    	else printf("%d\n", query(k, T));
	}
}
```
:::
