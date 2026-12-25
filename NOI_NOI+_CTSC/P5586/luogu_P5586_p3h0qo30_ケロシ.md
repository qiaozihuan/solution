总所周知 fhq-treap 在处理区间复制的时候复杂度未知，所以我们需要复杂度正确的 WBLT （喜（为什么题解区没有 WBLT（恼

前置知识：[P5055 【模板】可持久化文艺平衡树](https://www.luogu.com.cn/problem/P5055) 的 WBLT 做法。

这应该是区间复制的板子题吧（恼

首先如果没有第四种复制操作是好做的，所以我们重点考虑复制操作。

来一个简单的复制例子，假如 WBLT 上的点 $u$ 代表序列 $A=(1,1,4)$，那么再来一个点 $v$，其左右两个儿子都是 $u$，那么 $v$ 就是 $A$ 复制两份出来，也就是 $(1,1,4,1,1,4)$。这就是重复利用平衡树中的节点以达到复制的效果。

但是发现一个问题，若我们想把 $v$ 从 $(1,1,4,1,1,4)$ 变成 $(1,1,4,5,1,4)$，那么肯定会递归到 $u$，然后 $u$ 改为了 $(5,1,4)$，但是因为 $v$ 的两个儿子都是 $u$，$v$ 就变为了 $(5,1,4,5,1,4)$。

所以更改的时候是不能更改 $u$ 的信息的，所以直接上持久化即可，将 $u$ 复制出一个 $u'$，在 $u'$ 上做更改，比如改成 $(5,1,4)$，这样的话 $v$ 就是 $(1,1,4,5,1,4)$ 了。

直接使用可持久化的平衡树维护就行了。

假设 $n,q$ 同阶，时间复杂度 $O(n \log n)$。

接下来是 WBLT 的代码部分，首先值得一提的是，WBLT 的 split 和 merge 都是不会破坏任何信息的，都是增加信息（这就是为什么 WBLT 空间超大（悲）），所以持久化只需要实现 pushdown 的部分即可，每次需要复制出一个新节点。

然后空间有点爆，反正维护的是一个序列，每次快爆的时候重构一下即可。

```cpp
const int N = 3e5 + 5;
const int M = 0.7e7 + 5;
const int P = 1e9 + 7;
inline int add(int x, int y) { return (x + y < P ? x + y : x + y - P); }
inline void Add(int & x, int y) { x = (x + y < P ? x + y : x + y - P); }
inline int mul(int x, int y) { return (1ll * x * y) % P; }
int n, m, a[N], cnt;
int rt, tot;
struct WBLT {
	int ls, rs, sz;
	int F, T1, T2, rev;
} t[M];
inline int add() {
	return ++ tot;
}
inline int add(int x) {
	int u = add();
	t[u] = {0, 0, 1, x, - 1, 0, 0};
	return u;
}
inline int copy(int u) {
	int v = add();
	t[v] = t[u];
	return v;
}
inline void up(int u) {
	t[u].sz = t[t[u].ls].sz + t[t[u].rs].sz;
	t[u].F = add(t[t[u].ls].F, t[t[u].rs].F);
}
inline int up(int l, int r) {
	int u = add();
	t[u] = {l, r, 0, 0, - 1, 0, 0};
	up(u);
	return u;
}
inline int push_rev(int u) {
	int v = copy(u);
	t[v].rev ^= 1;
	swap(t[v].ls, t[v].rs);
	return v;
}
inline int push_set(int u, int x) {
	int v = copy(u);
	t[v].F = mul(t[v].sz, x);
	t[v].T1 = x, t[v].T2 = 0;
	return v;
}
inline int push_add(int u, int x) {
	int v = copy(u);
	Add(t[v].F, mul(t[v].sz, x));
	Add(t[v].T2, x);
	return v;
}
inline void down(int u) {
	if(! t[u].ls) return;
	if(t[u].rev) {
		t[u].ls = push_rev(t[u].ls);
		t[u].rs = push_rev(t[u].rs);
		t[u].rev = 0;
	}
	if(t[u].T1 != -1) {
		t[u].ls = push_set(t[u].ls, t[u].T1);
		t[u].rs = push_set(t[u].rs, t[u].T1);
		t[u].T1 = -1;
	}
	if(t[u].T2) {
		t[u].ls = push_add(t[u].ls, t[u].T2);
		t[u].rs = push_add(t[u].rs, t[u].T2);
		t[u].T2 = 0;
	}
}
int build(int l, int r) {
	if(l == r) {
		return add(a[l]);
	}
	int mid = l + r >> 1;
	return up(build(l, mid), build(mid + 1, r));
}
void print(int u) {
	if(! t[u].ls) {
		a[++ cnt] = t[u].F;
		return;
	}
	down(u);
	print(t[u].ls);
	print(t[u].rs);
}
void rebuild() {
	cnt = 0;
	print(rt);
	tot = 0;
}
inline int merge(int u, int v) {
	if(! u || ! v) return u | v;
	if(t[u].sz <= t[v].sz * 4 && t[v].sz <= t[u].sz * 4) {
		return up(u, v);
	}
	if(t[u].sz >= t[v].sz) {
		down(u);
		int l = t[u].ls, r = t[u].rs;
		if(t[l].sz * 5 >= (t[u].sz + t[v].sz)) return merge(l, merge(r, v));
		down(r);
		return merge(merge(l, t[r].ls), merge(t[r].rs, v));
	}
	else {
		down(v);
		int l = t[v].ls, r = t[v].rs;
		if(t[r].sz * 5 >= (t[u].sz + t[v].sz)) return merge(merge(u, l), r);
		down(l);
		return merge(merge(u, t[l].ls), merge(t[l].rs, r));
	}
}
void split(int u, int k, int & x, int & y) {
	if(! u || ! k) {
		x = 0, y = u;
		return;
	}
	if(t[u].sz == k) {
		x = u, y = 0;
		return;
	}
	down(u);
	if(k <= t[t[u].ls].sz) {
		split(t[u].ls, k, x, y);
		y = merge(y, t[u].rs);
	}
	else {
		split(t[u].rs, k - t[t[u].ls].sz, x, y);
		x = merge(t[u].ls, x);
	}
}
inline void rotate(int u, int o) {
	if(! o) {
		down(t[u].ls);
		t[u].rs = up(t[t[u].ls].rs, t[u].rs);
		t[u].ls = t[t[u].ls].ls;
	}
	else {
		down(t[u].rs);
		t[u].ls = up(t[u].ls, t[t[u].rs].ls);
		t[u].rs = t[t[u].rs].rs;
	}
}
inline void maintain(int u) {
	if(t[t[u].ls].sz > t[t[u].rs].sz * 3)
		rotate(u, 0);
	else if(t[t[u].rs].sz > t[t[u].ls].sz * 3)
		rotate(u, 1);
}
int query(int u, int l, int r) {
	if(! u) return 0;
	chmax(l, 1); chmin(r, t[u].sz);
	if(r - l + 1 == t[u].sz) return t[u].F;
	int res = 0;
	down(u);
	int mid = t[t[u].ls].sz;
	if(l <= mid) Add(res, query(t[u].ls, l, r));
	if(mid < r) Add(res, query(t[u].rs, l - mid, r - mid));
	maintain(u);
	return res;	
}
void solve() {
	n = read(); m = read();
	FOR(i, 1, n) a[i] = read();
	rt = build(1, n);
	int lst = 0;
	FOR(i, 1, m) {
		if(tot > M - N * 5) {
			rebuild();
			rt = build(1, n);
		}
		int opt = read();
		int t0, t1, t2, t3, t4;
		if(opt == 1) {
			int l = read(), r = read();
			l ^= lst, r ^= lst;
			cout << (lst = query(rt, l, r)) << endl;
		}
		if(opt == 2) {
			int l = read(), r = read(), x = read();
			l ^= lst, r ^= lst; x ^= lst;
			split(rt, r, t0, t2);
			split(t0, l - 1, t0, t1);
			t1 = push_set(t1, x);
			rt = merge(merge(t0, t1), t2);
		}
		if(opt == 3) {
			int l = read(), r = read(), x = read();
			l ^= lst, r ^= lst; x ^= lst;
			split(rt, r, t0, t2);
			split(t0, l - 1, t0, t1);
			t1 = push_add(t1, x);
			rt = merge(merge(t0, t1), t2);
		}
		if(opt == 6) {
			int l = read(), r = read();
			l ^= lst, r ^= lst;
			split(rt, r, t0, t2);
			split(t0, l - 1, t0, t1);
			t1 = push_rev(t1);
			rt = merge(merge(t0, t1), t2);
		}
		if(opt == 4) {
			int l1 = read(), r1 = read(), l2 = read(), r2 = read(), o = 0;
			l1 ^= lst, r1 ^= lst; l2 ^= lst, r2 ^= lst;
			if(l1 > l2) swap(l1, l2), swap(r1, r2), o = 1;
			split(rt, r2, t0, t4);
			split(t0, l2 - 1, t0, t3);
			split(t0, r1, t0, t2);
			split(t0, l1 - 1, t0, t1);
			o ? t1 = t3 : t3 = t1;
			rt = merge(merge(merge(merge(t0, t1), t2), t3), t4);
		}
		if(opt == 5) {
			int l1 = read(), r1 = read(), l2 = read(), r2 = read();
			l1 ^= lst, r1 ^= lst; l2 ^= lst, r2 ^= lst;
			if(l1 > l2) swap(l1, l2), swap(r1, r2);
			split(rt, r2, t0, t4);
			split(t0, l2 - 1, t0, t3);
			split(t0, r1, t0, t2);
			split(t0, l1 - 1, t0, t1);
			rt = merge(merge(merge(merge(t0, t3), t2), t1), t4);
		}
	}
	rebuild();
	FOR(i, 1, n) cout << a[i] << " ";
	cout << endl;
}
```
