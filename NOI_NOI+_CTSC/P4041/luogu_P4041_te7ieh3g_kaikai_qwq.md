$\text{2026.2.8}$：有个标题等级错了，修改了一下。

### 思路

我们一步一步考虑。

首先，可以将询问从小到大排序，这样不管怎样，序列总是单调的，也可以方便进行操作。

我们维护四个懒标记，分别表示加/减法标记、乘法标记、~~神秘~~操作 $4$ 标记、区间赋值标记。

线段树维护区间最小值与区间最大值。

#### 操作 $1$ 与操作 $2$

直接更新最小值、最大值与加/减法标记即可。

```
void maketag_add(int u, int val) {//减法 val 为负数即可
	lzy_add[u] += val;
	w_max[u] += val;
	w_min[u] += val;
}
```

#### 操作 $3$

根据 [P3373](https://www.luogu.com.cn/problem/P3373) 可以知道，除了更新乘法标记，还要更新加法标记，在本题还需要更新操作 $4$ 标记。

```cpp
void maketag_mul(int u, int val) {
	lzy_add[u] *= val;
	lzy_mul[u] *= val;
	lzy_4[u] *= val;
	w_max[u] *= val;
	w_min[u] *= val;
}
```

#### 操作 $4$

这个就有点特殊了。

由于我们已经将序列排序，所以序列都是单调的，最大值的位置和最小值的位置不变，所以不用考虑其他数的变化。

```cpp
void maketag_4(int u, int l, int r, int val) {//l 为最小值的位置，r 为最大值的位置 
	w_max[u] += a[r].val * val;
	w_min[u] += a[l].val * val;
	lzy_4[u] += val;
}
```

#### 打赋值标记

把除赋值以外的标记还原即可。

```cpp
void maketag_fz(int u, int val) {
	lzy_add[u] = 0;
	lzy_mul[u] = 1;
	lzy_4[u] = 0;
	w_max[u] = val;
	w_min[u] = val;
	lzy_fz[u] = val;
}
```

#### pushdown

优先级为：赋值，乘，加/减，操作 $4$。

```cpp
void pushdown(int u, int l, int r) {//l 为最小值的位置，r 为最大值的位置
	if (lzy_fz[u]) {
		maketag_fz(u * 2, lzy_fz[u]);
		maketag_fz(u * 2 + 1, lzy_fz[u]);
		lzy_fz[u] = 0;
	}
	if (lzy_mul[u] != 1) {
		maketag_mul(u * 2, lzy_mul[u]);
		maketag_mul(u * 2 + 1, lzy_mul[u]);
		lzy_mul[u] = 1;
	}
	if (lzy_add[u]) {
		maketag_add(u * 2, lzy_add[u]);
		maketag_add(u * 2 + 1, lzy_add[u]);
		lzy_add[u] = 0;
	}
	if (lzy_4[u]) {
		int mid = (l + r) / 2;
		maketag_4(u * 2, l, mid, lzy_4[u]);
		maketag_4(u * 2 + 1, mid + 1, r, lzy_4[u]);
		lzy_4[u] = 0;
	}
} 
```

#### 取最大值/最小值操作

以和 $R$ 取最小值为例，最大值同理。

若当前区间的最小值已经 $\ge R$ 了，很明显全部元素都 $\ge R$，全部赋值即可。

若当前区间的最大值已经 $\le R$ 了，很明显全部元素都 $\le R$，都不需要取最小值，不需要递归下去了。

```cpp
void update_min(int u, int l, int r) {
	if (w_min[u] >= R) {
		maketag_fz(u, R);
		return;
	}
	if (w_max[u] <= R) return;
	if (l == r) return;
	int mid = (l + r) / 2;
	pushdown(u, l, r);
	update_min(u * 2, l, mid);
	update_min(u * 2 + 1, mid + 1, r);
	pushup(u);
}
void update_max(int u, int l, int r) {
	if (w_max[u] <= L) {
		maketag_fz(u, L);
		return;
	}
	if (w_min[u] >= L) return;
	if (l == r) return;
	int mid = (l + r) / 2;
	pushdown(u, l, r);
	update_max(u * 2, l, mid);
	update_max(u * 2 + 1, mid + 1, r);
	pushup(u);
}
```

#### 建树与求答案

```cpp
void build(int u, int l, int r) {
	lzy_mul[u] = 1;
	if (l == r) {
		w_max[u] = w_min[u] = a[l].val;
		return;
	}
	int mid = (l + r) / 2;
	build(u * 2, l, mid);
	build(u * 2 + 1, mid + 1, r);
	pushup(u);
}
void get_ans(int u, int l, int r) {
	if (l == r) {
		ans[a[l].id] = w_max[u];
		return; 
	}
	int mid = (l + r) / 2;
	pushdown(u, l, r);
	get_ans(u * 2, l, mid);
	get_ans(u * 2 + 1, mid + 1, r);
}
```

### 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN = 1e5 + 10;
int w_max[MAXN * 4], w_min[MAXN * 4];
int lzy_add[MAXN * 4], lzy_mul[MAXN * 4], lzy_4[MAXN * 4], lzy_fz[MAXN * 4];
int n, q, L, R;
char op[MAXN];
int x[MAXN];
struct node {
	int val;
	int id;
} a[MAXN];
bool cmp(node a, node b) {
	return a.val < b.val;
}
int ans[MAXN];
void pushup(int u) {
	w_max[u] = max(w_max[u * 2], w_max[u * 2 + 1]);
	w_min[u] = min(w_min[u * 2], w_min[u * 2 + 1]);
}
void build(int u, int l, int r) {
	lzy_mul[u] = 1;
	if (l == r) {
		w_max[u] = w_min[u] = a[l].val;
		return;
	}
	int mid = (l + r) / 2;
	build(u * 2, l, mid);
	build(u * 2 + 1, mid + 1, r);
	pushup(u);
}
void maketag_add(int u, int val) {
	lzy_add[u] += val;
	w_max[u] += val;
	w_min[u] += val;
}
void maketag_mul(int u, int val) {
	lzy_add[u] *= val;
	lzy_mul[u] *= val;
	lzy_4[u] *= val;
	w_max[u] *= val;
	w_min[u] *= val;
}
void maketag_4(int u, int l, int r, int val) {
	w_max[u] += a[r].val * val;
	w_min[u] += a[l].val * val;
	lzy_4[u] += val;
}
void maketag_fz(int u, int val) {
	lzy_add[u] = 0;
	lzy_mul[u] = 1;
	lzy_4[u] = 0;
	w_max[u] = val;
	w_min[u] = val;
	lzy_fz[u] = val;
}
void pushdown(int u, int l, int r) {//l 为最小值的位置，r 为最大值的位置
	if (lzy_fz[u]) {
		maketag_fz(u * 2, lzy_fz[u]);
		maketag_fz(u * 2 + 1, lzy_fz[u]);
		lzy_fz[u] = 0;
	}
	if (lzy_mul[u] != 1) {
		maketag_mul(u * 2, lzy_mul[u]);
		maketag_mul(u * 2 + 1, lzy_mul[u]);
		lzy_mul[u] = 1;
	}
	if (lzy_add[u]) {
		maketag_add(u * 2, lzy_add[u]);
		maketag_add(u * 2 + 1, lzy_add[u]);
		lzy_add[u] = 0;
	}
	if (lzy_4[u]) {
		int mid = (l + r) / 2;
		maketag_4(u * 2, l, mid, lzy_4[u]);
		maketag_4(u * 2 + 1, mid + 1, r, lzy_4[u]);
		lzy_4[u] = 0;
	}
} 
void update_min(int u, int l, int r) {
	if (w_min[u] >= R) {
		maketag_fz(u, R);
		return;
	}
	if (w_max[u] <= R) return;
	if (l == r) return;
	int mid = (l + r) / 2;
	pushdown(u, l, r);
	update_min(u * 2, l, mid);
	update_min(u * 2 + 1, mid + 1, r);
	pushup(u);
}
void update_max(int u, int l, int r) {
	if (w_max[u] <= L) {
		maketag_fz(u, L);
		return;
	}
	if (w_min[u] >= L) return;
	if (l == r) return;
	int mid = (l + r) / 2;
	pushdown(u, l, r);
	update_max(u * 2, l, mid);
	update_max(u * 2 + 1, mid + 1, r);
	pushup(u);
}
void get_ans(int u, int l, int r) {
	if (l == r) {
		ans[a[l].id] = w_max[u];
		return; 
	}
	int mid = (l + r) / 2;
	pushdown(u, l, r);
	get_ans(u * 2, l, mid);
	get_ans(u * 2 + 1, mid + 1, r);
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> L >> R;
	for (int i = 1; i <= n; i++) cin >> op[i] >> x[i];
	cin >> q;
	for (int i = 1; i <= q; i++) {
		cin >> a[i].val;
		a[i].id = i;
	}
	sort(a + 1, a + q + 1, cmp);
	build(1, 1, q);
	for (int i = 1; i <= n; i++) {
		if (op[i] == '+') maketag_add(1, x[i]);
		else if (op[i] == '-') maketag_add(1, -x[i]);
		else if (op[i] == '*') maketag_mul(1, x[i]);
		else maketag_4(1, 1, q, x[i]);//由于是全局操作，直接标记即可 
		update_min(1, 1, q);
		update_max(1, 1, q);
	}
	get_ans(1, 1, q);
	for (int i = 1; i <= q; i++) cout << ans[i] << '\n';
	return 0;
}
```

看在这个蒟蒻码了这么多字的份上，点一个小小的赞吧qwq
