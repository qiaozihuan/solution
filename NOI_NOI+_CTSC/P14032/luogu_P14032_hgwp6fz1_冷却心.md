题面比较长，简而言之，有一个序列 $\{a_n\}$，每次操作 $(x,y)$，按照 $b_i\gets a_{i\oplus x}$ 然后让 $a$ 赋值为 $b$ 的方式变换序列后，查询 $\sum_{i\le y} a_i$，但是这里不需要你计算答案，你可以用若干变量，只能使用至多 $A$ 次预处理变量加法，把任意询问的答案表示为不超过 $B$ 个变量的和。

首先异或有结合律所以我们记录一下在此操作之前所有操作的异或和 $s$，便只关系初始序列，查询 $\sum_{i\oplus s\le y} a_i$。

trivial 的做法是直接考虑 01Trie。不妨令 $y$ 自增一，限制变为 $i\oplus s < y$。这样合法的 $i$ 可以在 01Trie 上被拆解为不超过 $n$ 个子树之和。具体而言考虑以下过程：

- 维护 $p$ 表示当前所在 01Trie 结点，初始为根。
- 从高往低考察 $s$ 和 $y$ 每一位。
- 若 $y$ 这一位为 $1$：那么 $i$ 的这一位如果选择 $\neg(s\oplus y)$，他的后续便没有限制，对这颗子树求和，另一种则选择 $(s\oplus y)$，顶到 $y$ 上界，$p$ 走该边，继续往下递归。
- 若 $y$ 这一位为 $0$：那么 $i$ 的这一位只能选择 $(s\oplus y)$，$p$ 走该边，继续往下递归。

这样求的子树和个数为 $\text{popcount}(y)$，预处理子树和需要的操作次数是 $2^n-1$，可以通过 22pts。

既然选择了 01Trie 那么优化尝试压位。我们假设把二进制下一段 $w$ 长度压为一位。

观察上面的过程，发现等于在 01Trie 上按照 $(s\oplus y)$ 来向下遍历，每次碰到 $y$ 为 $1$ 的位对另一颗子树求和。

那么对于这一段长为 $w$ 的位，直接预处理 $f_{a,b}$ 表示只考虑这 $w$ 位，$s\oplus y=a$，$y=b$，求得的总和。直接暴力模拟上述过程预处理的操作次数大约是是 $w4^w$。

注意到这个东西可以递推，找到 $y$ 的 lowbit，只计算 lowbit 的贡献，前面的贡献可以用之前计算的 $f$，这样每个 $f$ 只调用一次 `assgin`，操作次数 $4^w$。

再注意到，如果 $y$ 有一段二进制位后缀都是 $0$，那么这一段 $s\oplus y$ 不管怎么走都无用，所以我们只记录 $\text{lowbit}(a)\ge \text{lowbit}(b)$ 的 $f_{a,b}$。此外，如果 $f_{a,b}$ 代表的直接是一个子节点的和，那么都不需要加法。这样优化之后的 `assgin` 次数是 $1+\sum_{i=0}^{w-1} 2^{2i+1} - 2^w$。

直接平均分块长 $w$ 不太优秀，用一个 dp 或者搜子搜一下最优方案得到（以下均只考虑 $n=20$ 情况）：

- $B=5$ 时块长从高位往低位依次为 $[9,5,3,2,1]$。
- $B=6$ 时块长从高位往低位依次为 $[8,5,3,2,1,1]$。
- $B=7$ 时块长从高位往低位依次为 $[8,4,3,2,1,1,1]$。

并且能注意到用上述的块长正好卡到题目的限制可以通过本题。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 3.6e6 + 10;
int n, m, A, B, X;
vector<int> length;

int ptot, rt; vector<int> nxt[N]; vector<vector<int> > res[N];

int sum[10][1 << 10];

void build(int& p, int l, int r, int d, int pt) {
	if (l + 1 == r) { p = l; return ; }
	p = ++ ptot; 
	int len = length[pt]; nxt[p].resize(1 << len);
	int pw = (1 << (d - len)), tot = (1 << len);
	for (int s = 0; s < tot; s ++) {
		build(nxt[p][s], l + s * pw, l + (s + 1) * pw, d - len, pt + 1);
	}
	res[p].resize(tot); for (int s = 0; s < tot; s ++) res[p][s].resize(tot); 
	for (int s = 0; s < tot; s ++) sum[0][s] = nxt[p][s];
	for (int l = 1; l < len; l ++) {
		for (int s = 0; s < (1 << (len - l)); s ++) {
			sum[l][s] = ++ ptot; 
			assign(sum[l - 1][(s << 1)], sum[l - 1][(s << 1) | 1], sum[l][s]);
		}
	}
	assign(sum[len - 1][0], sum[len - 1][1], p);
	for (int s = 0; s < tot; s ++) for (int t = 1; t < tot; t ++) {
		if (s && (s & -s) < (t & -t)) continue;
		if (__builtin_popcount(t) == 1) {
			int cur = 0; 
			for (int i = len - 1; i >= 0; i --) {
				int c = ((s >> i) & 1);
				if ((t >> i) & 1) {
					int q = (cur << 1) | (!c);
					res[p][s][t] = sum[i][q];
					break;
				}
				cur = (cur << 1) | c;
			}
		} else {
			int cur = 0;
			int _t = t ^ (t & -t), _s = s;
			for (int i = 0; i < len; i ++) {
				if ((_t >> i) & 1) break;
				if ((_s >> i) & 1) _s ^= (1 << i);
			} 
			for (int i = len - 1; i >= 0; i --) {
				int c = ((s >> i) & 1);
				if ((1 << i) == (t & -t)) {
					int q = (cur << 1) | (!c);
					assign(res[p][_s][_t], sum[i][q], res[p][s][t] = ++ ptot);
					break;
				}
				cur = (cur << 1) | c;
			}
		}
		
	}
	return ;
}


namespace BF {

int nxt[N][2], ptot, rt, X;

void build(int &p, int l, int r) {
	if (l == r) { p = l; return ; }
	p = ++ ptot; int mid = (l + r) >> 1;
	build(nxt[p][0], l, mid), build(nxt[p][1], mid + 1, r);
	assign(nxt[p][0], nxt[p][1], p);
}

void init() {
	ptot = (1 << n) - 1;
	build(rt, 0, (1 << n) - 1);
}

std::vector<int> query(int x, int y) {
	X ^= x; x = X; ++ y;
	if (y == (1 << n)) return {rt};
	int p = rt; vector<int> Ans;
	for (int i = n - 1; i >= 0; i --) {
		int c = ((x ^ y) >> i) & 1, t = (y >> i) & 1;
		if (t) Ans.push_back((nxt[p][!c] < (1 << n) ? (nxt[p][!c] ^ X) : nxt[p][!c]));
		p = nxt[p][c];
	}
	return Ans;
}

}

void init(int _n, int _m, int _A, int _B) {
	n = _n, m = _m, A = _A, B = _B; 
	if (B >= n) {
		BF::init(); return ;
	} else {
		n = 20; B = min(B, 7);
		if (B == 5) length = {9, 5, 3, 2, 1}; 
		else if (B == 6) length = {8, 5, 3, 2, 1, 1};
		else length = {8, 4, 3, 2, 1, 1, 1};
	}
	ptot = (1 << n) - 1;
	build(rt, 0, 1 << n, n, 0);
}

std::vector<int> query(int x, int y) {
	if (B >= n) return BF::query(x, y);
	X ^= x; x = X; ++ y;
	if (y == (1 << n)) return {rt};
	int p = rt; vector<int> Ans;
	for (int i = 0, d = n; i < B; i ++) {
		int len = length[i]; 
		int s = (x >> (d - len)) & ((1 << len) - 1), 
			t = (y >> (d - len)) & ((1 << len) - 1);
		d -= len;
		if (t) {
			int a = t, b = s ^ t;
			for (int i = 0; i < len; i ++) {
				if ((a >> i) & 1) break;
				if ((b >> i) & 1) b ^= (1 << i);
			}
			int q = res[p][b][a];
			if (q < (1 << n)) q ^= X;
			Ans.push_back(q);
		}
		p = nxt[p][s ^ t];
	}
	return Ans;
}
```
