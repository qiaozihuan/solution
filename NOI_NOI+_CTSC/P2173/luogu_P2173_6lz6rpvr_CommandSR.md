## 题意

[link](https://www.luogu.com.cn/problem/P2173)

## 题解

注意到 $c \leq 10$，考虑对每一种颜色开一个支持连边，断边，求点权最大值的 lct。

除此之外，我们还需要维护：

1. 一个 map，维护每一条边对应的颜色。
2. 每个颜色下每个点的度数，用于判断操作二的度数限制。

对于操作一，先修改 map，再在相应的 lct 上连边即可。

对于操作二，先在 map 中判有没有这条边，对于条件一判断度数是否大于等于 $2$，对于条件二判断 $u$ 和 $v$ 之前有没有连边即可，最后在旧的 lct 上断边，在新的 lct 上连边。

对于操作三，先检查 $u$ 和 $v$ 之前是否连通，若不连通输出 $-1$，否则输出 lct 维护的点权最大值。


## Code

```cpp
#include <bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define mkpr make_pair
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 2e5 + 5;
int n, m, c, q, val[N];
map<pii, int> mp;
struct LCT {
#define lc(x) tr[x].ch[0]
#define rc(x) tr[x].ch[1]
#define fa(x) tr[x].fa
	int deg[N], mx[N];
	struct Node { int ch[2], fa, lzy; } tr[N];
	bool notroot(int rt) { return lc(fa(rt)) == rt || rc(fa(rt)) == rt; }
	bool rel(int rt) { return rc(fa(rt)) == rt; }
	void connect(int rt, int fa, int dir) { tr[fa].ch[dir] = rt, fa(rt) = fa; }
	void Pushdown(int rt) {
		if (tr[rt].lzy) {
			swap(lc(rt), rc(rt));
			tr[lc(rt)].lzy ^= 1, tr[rc(rt)].lzy ^= 1, tr[rt].lzy ^= 1;
		}
	}
	void Pushup(int rt) {
		mx[rt] = val[rt];
		if (lc(rt) && mx[lc(rt)] > mx[rt]) mx[rt] = mx[lc(rt)];
		if (rc(rt) && mx[rc(rt)] > mx[rt]) mx[rt] = mx[rc(rt)];
	}
	void Pushall(int rt) {
		if (notroot(rt)) Pushall(fa(rt));
		Pushdown(rt);
	}
	void Rotate(int rt) {
		int fa = fa(rt), ffa = fa(fa), kk = rel(rt);
		if (notroot(fa)) tr[ffa].ch[rel(fa)] = rt;
		fa(rt) = ffa;
		connect(tr[rt].ch[kk ^ 1], fa, kk), connect(fa, rt, kk ^ 1);
		Pushup(fa), Pushup(rt);
	}
	void Splay(int rt) {
		Pushall(rt);
		while (notroot(rt)) {
			int fa = fa(rt);
			if (notroot(fa)) (rel(fa) ^ rel(rt) ? Rotate(rt) : Rotate(fa));
			Rotate(rt);
		}
	}
	void Access(int rt) {
		int y = 0;
		while (rt) Splay(rt), rc(rt) = y, Pushup(rt), y = rt, rt = fa(rt);
	}
	void Makeroot(int rt) { Access(rt), Splay(rt), tr[rt].lzy ^= 1; }
	int Findroot(int rt) {
		Access(rt), Splay(rt);
		while (lc(rt)) Pushdown(rt), rt = lc(rt);
		Splay(rt);
		return rt;
	}
	void Link(int x, int y) {
		++deg[x], ++deg[y];
		Makeroot(x);
		if (Findroot(y) != x) fa(x) = y;
	}
	void Cut(int x, int y) {
		--deg[x], --deg[y];
		Makeroot(x);
		if (Findroot(y) == x && !lc(x) && fa(y) == x) fa(y) = rc(x) = 0;
	}
	int Qmax(int x, int y) {
		Makeroot(x), Access(y), Splay(y);
		return mx[y];
	}
	bool Islinked(int x, int y) {
		Makeroot(x);
		return (Findroot(y) == x);
	}
} lct[12];
int main() {
	n = rd(), m = rd(), c = rd(), q = rd();
	F(i, 1, n) val[i] = rd();
	F(i, 1, m) {
		int u = rd(), v = rd(), w = rd() + 1;
		pii e1 = mkpr(u, v), e2 = mkpr(v, u);
		mp[e1] = mp[e2] = w;
		lct[w].Link(u, v);
	}
	F(i, 1, q) {
		int op = rd(), u = rd(), v = rd(), w;
		if (op == 0) {
			val[u] = v;
			F(j, 1, c) lct[j].Splay(u);
		} else if (op == 1) {
			w = rd() + 1;
			pii e1 = mkpr(u, v), e2 = mkpr(v, u);
			if (!mp.count(e1)) { cout << "No such edge.\n"; continue; }
			int pw = mp[e1];
			if (pw == w) { cout << "Success.\n"; continue; } // 这个要先判，即使下面 error 也要输出 success
			if (lct[w].deg[u] >= 2 || lct[w].deg[v] >= 2) { cout << "Error 1.\n"; continue; }
			if (lct[w].Islinked(u, v)) { cout << "Error 2.\n"; continue; }
			cout << "Success.\n";
			lct[pw].Cut(u, v), lct[w].Link(u, v);
			mp[e1] = mp[e2] = w;
		} else {
			++u, w = rd(), swap(u, w);
			if (lct[w].Islinked(u, v)) cout << lct[w].Qmax(u, v) << '\n';
			else cout << "-1\n";
		}
	}
	return 0;
}
```
