**这是一篇没有使用指令集、O3 等邪恶优化的题解。**

首先题面很显然，不用多说。

由于题目中只需要求最后 $m$ 位，如果一个数加上 $x$ 后超过了 $m$ 位，那超出的部分就可以省略了，相当于对 $2^m$ 取模。

我们考虑用线段树维护。但如果只维护异或和，区间加就做不了，如果维护值的话，没有办法转换为异或和。

由于 $m$ 很小，所以我们考虑在每个节点上暴力存储第 $i$ 个数出现了几次，一共只需要维护 $2^m$ 位。

由于 $x\oplus x = 0$，所以区间异或时出现次数 $>1$ 是可以直接转换为次数为 $0$ 或 $1$，而且区间加相当于是对这 $2^m$ 个数循环移位，所以这个出现次数是不会改变的。

我们考虑用 bitset 维护这 $2^m$ 个位，然后查询直接暴力遍历 bitset。

::::info[这是 40pts 代码，未加卡常]

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ls (p << 1)
#define rs (p << 1 | 1)
#define mid (l + r >> 1)
const int M = 10;
const int N = 1e5 + 1;
int tag[N << 2], n, m, q, op, l, r, x, b[N];
bitset <1 << M> a[N << 2];
inline void pushdown(int p) {
	if(!tag[p]) return ;
	bitset <1 << M> b1,b11;
	for(int i = 0; i < m; i++) b11[(i + tag[p]) % m] = a[ls][i], b1[(i + tag[p]) % m] = a[rs][i];
	a[ls] = b11, a[rs] = b1, tag[ls] += tag[p], tag[rs] += tag[p], tag[p] = 0;
}
inline void build(int p, int l, int r) {
	if(l == r) {
		a[p][b[l] % m] = 1;
		return ;
	}
	build(ls, l, mid);
	build(rs, mid + 1, r);
	a[p] = a[ls] ^ a[rs];
}
inline void update (register int p, int l, int r, int ql, int qr, int x) {
	if (ql <= l && r <= qr) {
		bitset <1 << M> b11;
		for(int i = 0; i < m; i++) b11[(i + x) % m] = a[p][i];
		a[p] = b11, tag[p] += x;
		return ;
	}
	pushdown(p);
	if(ql <= mid) update(ls, l, mid, ql, qr, x);
	if(mid < qr) update(rs, mid + 1, r, ql, qr, x);
	a[p] = a[ls] ^ a[rs];
}
inline int query (int p, int l, int r, int ql, int qr) {
	if(ql <= l && r <= qr) {
		int ans = 0;
		for(int i = 0; i < m; i++) if(a[p][i]) ans ^= i;
		return ans;
	}
	pushdown(p);
	int ans = 0;
	if(ql <= mid) ans ^= query(ls, l, mid, ql, qr);
	if(mid < qr) ans ^= query(rs, mid + 1, r, ql, qr);
	return ans;
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m >> q;
	m = (1 << m);
	for (int i = 1; i <= n; i++) cin >> b[i];
	build(1, 1, n);
	while (q--) {
		cin >> op >> l >> r;
		if (op == 1) cin >> x, update(1, 1, n, l, r, x);
		else cout << query(1, 1, n, l, r) << '\n'; 
	}
}
```

::::


::::info[这是 60pts 代码，使用了位运算快速循环移位]

```
#include <bits/stdc++.h>
using namespace std;
#define ls (p << 1)
#define rs (p << 1 | 1)
#define mid (l + r >> 1)
const int M = 10;
const int N = 1e5 + 5;
int tag[N << 2], n, m, q, op, l, r, x, b[N];
bitset<1 << M> a[N << 2], mask;
inline void pushdown(int p) {
	int shift = tag[p];
	if (shift) a[ls] = ((a[ls] << shift) | (a[ls] >> (m - shift))) & mask, a[rs] = ((a[rs] << shift) | (a[rs] >> (m - shift))) & mask, tag[ls] = (tag[ls] + shift) & (m - 1), tag[rs] = (tag[rs] + shift) & (m - 1), tag[p] = 0;
}
inline void build(int p, int l, int r) {
	if (l == r) {
		a[p][b[l]] = 1;
		return;
	}
	build(ls, l, mid), build(rs, mid + 1, r);
	a[p] = a[ls] ^ a[rs];
}
inline void update(int p, int l, int r, int ql, int qr, int x) {
	if (ql <= l && r <= qr) {
		if (x) a[p] = ((a[p] << x) | (a[p] >> (m - x))) & mask, tag[p] = (tag[p] + x) & (m - 1);
		return;
	}
	pushdown(p);
	if (ql <= mid) update(ls, l, mid, ql, qr, x);
	if (mid < qr) update(rs, mid + 1, r, ql, qr, x);
	a[p] = a[ls] ^ a[rs];
}
inline int query(int p, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) {
		int ans = 0;
		for (int i = a[p]._Find_first(); i < m; i = a[p]._Find_next(i)) ans ^= i;
		return ans;
	}
	pushdown(p);
	int ans = 0;
	if (ql <= mid) ans ^= query(ls, l, mid, ql, qr);
	if (mid < qr) ans ^= query(rs, mid + 1, r, ql, qr);
	return ans;
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> m >> q;
	m = 1 << m;
	for (int i = 0; i < m; ++i) mask[i] = 1;
	for (int i = 1; i <= n; ++i) cin >> b[i], b[i] &= (m - 1);
	build(1, 1, n);
	while (q--) {
		cin >> op >> l >> r;
		if (op == 1) {
			cin >> x;
			x &= (m - 1);
			if (x) update(1, 1, n, l, r, x);
		} else {
			cout << query(1, 1, n, l, r) << '\n';
		}
	}
	return 0;
}
```
::::
::::info[DeepSeek 优化后 100pts]
```cpp
/*本代码使用 DeekSeep 编写*/
#include <bits/stdc++.h>
using namespace std

const int N = 1e5 + 5
const int MAX_WC = 16 // 2^10 / 64 = 16
int n, m, q, M, tmask, wc
uint64_t tree_w[N << 2][MAX_WC]
int tag[N << 2]
uint32_t table[65536]
uint64_t mmask
int b[N]

#define ls (p << 1)
#define rs (p << 1 | 1)
#define mid ((l + r) >> 1)

// 快读
const int S = 1 << 20
char buf[S], *p1 = buf, *p2 = buf
inline char gc() { return p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, S, stdin), p1 == p2) ? EOF : *p1++ }
inline int read() {
	int x = 0 char c = gc()
	while (c < '0' || c > '9') c = gc()
	while (c >= '0' && c <= '9') x = x * 10 + (c ^ 48), c = gc()
	return x
}
void write(int x) {
	if (x > 9) write(x / 10)
	putchar(x % 10 + '0')
}

// 初始化表
void init_table() {
	for (int i = 0 i < 65536 ++i) {
		int s = 0, c = 0
		for (int j = 0 j < 16 ++j)
			if (i >> j & 1) s ^= j, c ^= 1
		table[i] = s | (c << 16)
	}
}

// 循环左移 x 位 (值增加 x mod M)
inline void rotate(uint64_t* a, int x) {
	if (!x) return
	if (wc == 1) {
		uint64_t v = a[0]
		a[0] = ((v << x) | (v >> (M - x))) & mmask
		return
	}
	int rshift = (M - x) & tmask // 左移 x 等价于右移 M-x
	if (!rshift) return
	uint64_t t[MAX_WC << 1]
	memcpy(t, a, wc * 8)
	memcpy(t + wc, a, wc * 8)
	int idx = rshift >> 6, off = rshift & 63
	if (!off) {
		for (int i = 0 i < wc ++i) a[i] = t[idx + i]
	} else {
		int inv = 64 - off
		for (int i = 0 i < wc ++i)
			a[i] = (t[idx + i] >> off) | (t[idx + i + 1] << inv)
	}
	if (mmask != ~0ULL) a[wc - 1] &= mmask
}

// 计算 bitset 的异或和
inline int compute_xor(uint64_t* w) {
	uint64_t ans = 0
	for (int i = 0 i < wc ++i) {
		uint64_t v = w[i]
		if (!v) continue
		uint32_t p0 = table[v & 0xffff]
		uint32_t p1 = table[(v >> 16) & 0xffff]
		uint32_t p2 = table[(v >> 32) & 0xffff]
		uint32_t p3 = table[v >> 48]
		uint64_t res = (p0 & 0xffff) ^ (p1 & 0xffff) ^ (p2 & 0xffff) ^ (p3 & 0xffff)
		res ^= ((p1 >> 16) & 1) * 16
		res ^= ((p2 >> 16) & 1) * 32
		res ^= ((p3 >> 16) & 1) * 48
		if ((p0 ^ p1 ^ p2 ^ p3) >> 16) res ^= (uint64_t)i << 6
		ans ^= res
	}
	return (int)ans
}

void build(int p, int l, int r) {
	if (l == r) {
		int v = b[l]
		tree_w[p][v >> 6] |= 1ULL << (v & 63)
		return
	}
	build(ls, l, mid) build(rs, mid + 1, r)
	for (int i = 0 i < wc ++i)
		tree_w[p][i] = tree_w[ls][i] ^ tree_w[rs][i]
}

inline void pushdown(int p) {
	int s = tag[p]
	if (s) {
		rotate(tree_w[ls], s) tag[ls] = (tag[ls] + s) & tmask
		rotate(tree_w[rs], s) tag[rs] = (tag[rs] + s) & tmask
		tag[p] = 0
	}
}

void update(int p, int l, int r, int ql, int qr, int x) {
	if (ql <= l && r <= qr) {
		if (x) rotate(tree_w[p], x), tag[p] = (tag[p] + x) & tmask
		return
	}
	pushdown(p)
	if (ql <= mid) update(ls, l, mid, ql, qr, x)
	if (qr > mid) update(rs, mid + 1, r, ql, qr, x)
	for (int i = 0 i < wc ++i)
		tree_w[p][i] = tree_w[ls][i] ^ tree_w[rs][i]
}

int query(int p, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) return compute_xor(tree_w[p])
	pushdown(p)
	int ans = 0
	if (ql <= mid) ans ^= query(ls, l, mid, ql, qr)
	if (qr > mid) ans ^= query(rs, mid + 1, r, ql, qr)
	return ans
}

int main() {
	n = read() m = read() q = read()
	M = 1 << m tmask = M - 1
	wc = (M + 63) >> 6
	mmask = (M & 63) ? (1ULL << (M & 63)) - 1 : ~0ULL
	init_table()
	for (int i = 1 i <= n ++i) b[i] = read() & tmask
	build(1, 1, n)
	while (q--) {
		int op = read(), l = read(), r = read()
		if (op == 1) {
			int x = read() & tmask
			if (x) update(1, 1, n, l, r, x)
		} else {
			write(query(1, 1, n, l, r))
			putchar('\n')
		}
	}
	return 0
}
```
::::

欢迎大佬提出错误！
