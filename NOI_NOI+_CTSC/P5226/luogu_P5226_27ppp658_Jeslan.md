## Solution to [P5226 [SCOI2015] 小凸解密码](https://www.luogu.com.cn/problem/P5226)

破环成链，将数组 $B$ 复制一遍，$[x, x+n-1]$ 对应从位置 $x$ 开始的数组 $B$。

$
[1, 2, 3, 4] \to [1, 2, 3, 4, 1, 2, 3, 4]
$

### 维护

用线段树维护数组 $B$ 的最左、次左、最右、次右零区间。注意到 $B_0$ 很特殊，可以在询问时临时修改，于是可以统一当做 $x > 0$ 的情况维护。

以维护最右、次右零区间为例，不妨设某节点维护的最右、次右零区间为 $\{t_1, t_2\}$，左右儿子的分别为 $\{l_1, l_2\}$ 和 $\{r_1, r_2\}$，考虑更新该节点。

先令 $\{t_1, t_2\} \gets \{r_1, r_2\}$；

若 $r_1$（右儿子最右零区间）为空，此时右儿子无零区间，直接令 $\{t_1, t_2\} \gets \{l_1, l_2\}$，结束；

否则，若 $r_2$（右儿子次右零区间）为空，判断 $r_1$ 和 $l_1$ 是否相邻，相邻则合并，再令 $t_2 \gets l_2$，否则令 $t_2 \gets l_1$，结束；

否则判断 $r_2$ 和 $l_1$ 是否相邻，相邻则合并，结束。

### 修改

单点修改，只会影响到四个点（pos, pos+1, pos+n, pos+n+1），依次修改即可。

### 查询

查询，考虑将数组 $B$ 平分为左右两部分，开始分类讨论。

$
[B_0, B_1, B_2, B_3, B_0] \to [B_0, B_1, B_2], [B_3, B_0]
$

两部分均无零区间，输出 $-1$；

有一部分无零区间，输出另一部分的最远零区间到 $B_0$ 的距离；

$
[1, 2, 3], [0, 1]
$

左部分的最右零区间与右部分的最左零区间不相邻（没有零区间跨越两部分），输出两部分的最远零区间到 $B_0$ 的距离的最大值；

$
[1, 0, 3], [0, 1]
$

左部分的最右零区间与右部分的最左零区间相邻（有零区间跨越两部分），此时该零区间到 $B_0$ 的距离不一定是答案，需要再与两部分的次远零区间到 $B_0$ 的距离取最大值。

$
[1, 2, 0, 4, 0], [0, 0, 0, 0, 1]
$

------------

时间复杂度 $O(m \log n)$。

```cpp
#include <iostream>

using std::min;
using std::max;

const int MAXN = 2e5+5;

struct Range {
	int l, r;
};

struct Node {
	Range l, l2, r, r2;
} node[MAXN*4];

#define mid ((l+r)>>1)
#define lc (i<<1)
#define rc ((i<<1)|1)

int n, m;
int a[MAXN], b[MAXN];
char c[MAXN];

int getB(int idx) {
	int prev = (idx-1) ? (idx-1) : (n);
	if(c[idx] == '+') return (a[idx] + a[prev]) % 10;
	else return (a[idx] * a[prev]) % 10;
}

void update(Node &t, const Node l, const Node r) {
	t.r = r.r;
	t.r2 = r.r2;
	if(t.r.l < 0) {
		t.r = l.r;
		t.r2 = l.r2;
	}
	else if(t.r2.l < 0) {
		if(l.r.r + 1 == t.r.l) {
			t.r.l = l.r.l;
			t.r2 = l.r2;
		}
		else {
			t.r2 = l.r;
		}
	}
	else if(l.r.r + 1 == t.r2.l) {
		t.r2.l = l.r.l;
	}
	t.l = l.l;
	t.l2 = l.l2;
	if(t.l.l < 0) {
		t.l = r.l;
		t.l2 = r.l2;
	}
	else if(t.l2.l < 0) {
		if(r.l.l - 1 == t.l.r) {
			t.l.r = r.l.r;
			t.l2 = r.l2;
		}
		else {
			t.l2 = r.l;
		}
	}
	else if(r.l.l - 1 == t.l2.r) {
		t.l2.r = r.l.r;
	}
}

void build(int i, int l, int r) {
	if(l == r) {
		static int cnt = 0;
		if(b[++cnt] == 0) {
			node[i].l = node[i].r = {l, r};
			node[i].l2 = node[i].r2 = {-9, -9};
		}
		else {
			node[i].l = node[i].r = {-9, -9};
			node[i].l2 = node[i].r2 = {-9, -9};
		}
		return;
	}
	build(lc, l, mid);
	build(rc, mid+1, r);
	update(node[i], node[lc], node[rc]);
}

void modify(int i, int l, int r, int idx) {
	if(l == r) {
		if(b[idx] == 0) {
			node[i].l = node[i].r = {l, r};
			node[i].l2 = node[i].r2 = {-9, -9};
		}
		else {
			node[i].l = node[i].r = {-9, -9};
			node[i].l2 = node[i].r2 = {-9, -9};
		}
		return;
	}
	if(idx <= mid) modify(lc, l, mid, idx);
	else modify(rc, mid+1, r, idx);
	update(node[i], node[lc], node[rc]);
}

Node query(int i, int l, int r, int ql, int qr) {
	if(ql <= l && r <= qr) return node[i];
	Node ret = {{-9, -9}, {-9, -9}, {-9, -9}, {-9, -9}};
	if(ql <= mid) ret = query(lc, l, mid, ql, qr);
	if(qr > mid) update(ret, ret, query(rc, mid+1, r, ql, qr));
	return ret;
}

int solve(int pos, Node resl, Node resr) {
	bool
		hasL = resl.r.l > 0,
		hasR = resr.l.l > 0,
		hasL2 = resl.r2.l > 0,
		hasR2 = resr.l2.l > 0,
		beCnt = resl.r.r + 1 == resr.l.l;
	int
		distL = resl.r.l - pos,
		distR = pos + n - resr.l.r,
		distL2 = resl.r2.l - pos,
		distR2 = pos + n - resr.l2.r;
	if(!hasL && !hasR) {
		return -1;
	}
	else if(!hasL) {
		return distR;
	}
	else if(!hasR) {
		return distL;
	}
	else {
		if(beCnt) {
			int ret = min(distL, distR);
			if(hasL2) ret = max(ret, distL2);
			if(hasR2) ret = max(ret, distR2);
			return ret;
		}
		else {
			return max(distL, distR);
		}
	}
}

int main() {
	scanf("%d %d", &n, &m);
	for(int i=1; i<=n; ++i) {
		scanf("%d %c", a+i, c+i);
	}
	for(int i=1; i<=n; ++i) {
		a[i+n] = a[i];
		c[i+n] = c[i];
		b[i+n] = b[i] = getB(i);
	}
	build(1, 1, n*2);
	while(m--) {
		int op;
		scanf("%d", &op);
		if(op == 1) {
			int pos, num;
			char opt;
			scanf("%d %d %c", &pos, &num, &opt);
			pos++;
			a[pos] = num;
			c[pos] = opt;
			b[pos] = getB(pos);
			b[pos+1] = getB(pos+1);
			a[pos+n] = a[pos];
			c[pos+n] = c[pos];
			b[pos+n] = b[pos];
			b[pos+n+1] = b[pos+1];
			modify(1, 1, n*2, pos);
			modify(1, 1, n*2, pos+1);
			modify(1, 1, n*2, pos+n);
			modify(1, 1, n*2, pos+n+1);
		}
		else if(op == 2) {
			int pos;
			scanf("%d", &pos);
			pos++;
			b[pos] = a[pos];
			b[pos+n] = b[pos];
			modify(1, 1, n*2, pos);
			modify(1, 1, n*2, pos+n);
			Node resl = query(1, 1, n*2, pos, pos+(n>>1));
			Node resr = query(1, 1, n*2, pos+(n>>1)+1, pos+n);
			b[pos] = getB(pos);
			b[pos+n] = b[pos];
			modify(1, 1, n*2, pos);
			modify(1, 1, n*2, pos+n);
			printf("%d\n", solve(pos, resl, resr));
		}
	}
	return 0;
}
```
