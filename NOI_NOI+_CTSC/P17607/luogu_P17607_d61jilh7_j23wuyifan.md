感觉挺难的。

设以 $u$ 为根的满二叉树高度为 $h$，根的深度为 $0$。
第 $i$ 层的编号是
$$
u2^i,u2^i+1,\ldots,(u+1)2^i-1
$$
这一层的和为
$$
\frac{(u2^i+(u+1)2^i-1) \times 2^i}{2}=\frac{(2u+1)4^i-2^i}{2}
$$
因此整棵子树的和为
$$
F(u,h)
=\sum_{i=0}^{h}\frac{(2u+1)4^i-2^i}{2}=\frac{(2u+1)(4^{h+1}-1)}6-\frac{2^{h+1}-1}2
$$
设当前总天数为 $T$，这棵子树在第 $s$ 天只有根，之后一直正常生长，则 $h=T-s$，整理得
$$
F(u,T-s)
=\frac{2(2u+1)}3\,4^{-s}\cdot4^T
-2^{-s}\cdot2^T
+\frac{1-u}{3}
$$
容易发现答案是 
$$
A_u4^T+B_u2^T+\frac{1-u}{3}
$$
的形式。

若 $u$ 的两个儿子都存在，则
$$
S_u=u+S_{2u}+S_{2u+1}.
$$
容易发现常数项满足
$$
u+\frac{1-2u}{3}+\frac{1-(2u+1)}3
=\frac{1-u}{3}.
$$
所以对于所有点的答案都可以这样维护。

直接用动态开点 Trie 维护即可。注意判断一下 $u$ 是否存在即可。

时空复杂度都是 $O(n \log V)$。

```cpp
inline void apply(int p, int u, int s, int c) {
	//c = 2 ^ -s
	tr[p].s = -s - 1;
	tr[p].c = c;
	tr[p].a = 2 * (2 * u % mod + 1) * inv3 % mod * c % mod * c % mod;
	tr[p].b = mod - c;
}
inline void pushdown(int p, int u) {
	if (tr[p].s >= 0) return;
	int s = -tr[p].s - 1, c = tr[p].c * inv2 % mod;
	tr[p].s = s;
	if (tr[p].lc) apply(tr[p].lc, u << 1, s + 1, c);
	if (tr[p].rc) apply(tr[p].rc, u << 1 | 1, s + 1, c);
}
inline int calc(int p, int u) {
	return (tr[p].a * z % mod * z + z * tr[p].b + (1 - u % mod + mod) * inv3) % mod;
}
inline int solve(int p, int u, int x, int k, int op) {
	if (k < 0) {
		if (op == 2) return calc(p, u);
		apply(p, u, t, iz);
		return 0;
	}
	int s = tr[p].s;
	if (s < 0) s = -s - 1;
	if (s == t) return 0;
	pushdown(p, u);
	int d = x >> k & 1, v = u << 1 | d;
	signed &q = d ? tr[p].rc : tr[p].lc;
	if (!q) {
		q = ++ tot;
		apply(q, v, s + 1, tr[p].c * inv2 % mod);
	}
	int a = tr[q].a, b = tr[q].b;
	int res = solve(q, v, x, k - 1, op);
	if (op == 1) {
		tr[p].a = (tr[p].a + tr[q].a - a + mod) % mod;
		tr[p].b = (tr[p].b + tr[q].b - b + mod) % mod;
	}
	return res;
}
```
