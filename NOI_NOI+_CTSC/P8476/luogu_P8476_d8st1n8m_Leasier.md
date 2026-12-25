首先考虑一个暴力 dp：

- 设 $dp_{i, j}$ 为 $b_i = j$ 时 $\displaystyle\sum_{k = 1}^i f(b_k, a_k)$ 的最小值。
- 转移：$dp_{i, j} = \displaystyle\min_{k = j} dp_{i - 1, k} + f(j, a_i)$。
- 答案：$\displaystyle\min_{i = 0} dp_{n, i}$。

直接做是 $O(nw)$ 的（其中 $w$ 为值域 $10^9$），显然不能通过。

注意到只有 $j$ 为 $0$ 或某个 $a_i$ 时才有效，则值域降至 $O(n)$，但时间复杂度为 $O(n^2)$，还是不能通过。

考虑把 dp 扔到一个数据结构上维护，来观察一下我们需要执行的操作：

- 前缀加常数。
- 后缀加等差数列。
- 全局取后缀 $\min$。

~~然后我模拟赛时看到最后一种操作就立马放弃了这个想法 /cf~~

注意到在进行前两个操作后 dp 数组必然以 $a_i$ 分界被分为了两个单调不降的段，设 $t = dp_{i, a_i}$，则最后一个操作相当于令 $\forall j \in [0, a_i), dp_{i, j} \leftarrow \min(dp_{i, j}, t)$。

考虑到单调性，则会被更新的 $j$ 为一个后缀。

于是我们用线段树维护 dp，每次在 $[0, a_i)$ 中二分出会被更新的 $j$ 的范围，然后做一次区间赋值即可。

时间复杂度为 $O(n \log n)$。

代码：
```cpp
#include <iostream>
#include <algorithm>
#include <cstdio>

namespace Fread {
	const int BUFFER_SIZE = 1 << 25;
	char buffer[BUFFER_SIZE + 7];
	char *pstart = buffer, *pend = buffer;
	
	inline char getchar(){
		if (pstart < pend) return *pstart++;
		pstart = buffer;
		pend = buffer + fread(buffer, 1, BUFFER_SIZE, stdin);
		return pstart == pend ? EOF : *pstart++;
	}
	
	inline int read(){
		int ans = 0;
		char ch = getchar();
		while (ch < '0' || ch > '9'){
			ch = getchar();
		}
		while (ch >= '0' && ch <= '9'){
			ans = ans * 10 + (ch ^ 48);
			ch = getchar();
		}
		return ans;
	}
}

using namespace std;

typedef long long ll;

typedef struct {
	int l;
	int r;
	ll assign;
	ll constant;
	int arithmetical;
	ll max;
} Node;

int a[1000007], b[1000007];
Node tree[4000007];

void build(int x, int l, int r){
	tree[x].l = l;
	tree[x].r = r;
	tree[x].assign = -1;
	if (l == r) return;
	int mid = (l + r) >> 1;
	build(x * 2, l, mid);
	build(x * 2 + 1, mid + 1, r);
}

inline void push_add_constant(int x, ll k){
	tree[x].constant += k;
	tree[x].max += k;
}

inline void push_assign(int x, ll k){
	tree[x].assign = tree[x].max = k;
	tree[x].constant = tree[x].arithmetical = 0;
}

inline void push_add_arithmetical(int x, int k){
	tree[x].arithmetical += k;
	tree[x].max += (ll)k * b[tree[x].r];
}

inline void pushdown(int x){
	int ls = x * 2, rs = x * 2 + 1;
	if (tree[x].assign != -1){
		push_assign(ls, tree[x].assign);
		push_assign(rs, tree[x].assign);
		tree[x].assign = -1;
	}
	if (tree[x].constant != 0){
		push_add_constant(ls, tree[x].constant);
		push_add_constant(rs, tree[x].constant);
		tree[x].constant = 0;
	}
	if (tree[x].arithmetical != 0){
		push_add_arithmetical(ls, tree[x].arithmetical);
		push_add_arithmetical(rs, tree[x].arithmetical);
		tree[x].arithmetical = 0;
	}
}

inline void update(int x){
	tree[x].max = tree[x * 2 + 1].max;
}

void add_constant(int x, int l, int r, int k){
	if (l <= tree[x].l && tree[x].r <= r){
		push_add_constant(x, k);
		return;
	}
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	if (l <= mid) add_constant(x * 2, l, r, k);
	if (r > mid) add_constant(x * 2 + 1, l, r, k);
	update(x);
}

void add_arithmetical(int x, int l, int r, int k){
	if (l <= tree[x].l && tree[x].r <= r){
		push_add_arithmetical(x, k);
		return;
	}
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	if (l <= mid) add_arithmetical(x * 2, l, r, k);
	if (r > mid) add_arithmetical(x * 2 + 1, l, r, k);
	update(x);
}

ll get_val(int x, int pos){
	if (tree[x].l == tree[x].r) return tree[x].max;
	pushdown(x);
	if (pos <= ((tree[x].l + tree[x].r) >> 1)) return get_val(x * 2, pos);
	return get_val(x * 2 + 1, pos);
}

int find(int x, int l, int r, ll k){
	if (tree[x].r <= r){
		if (tree[x].max < k) return -1;
		if (tree[x].l == tree[x].r) return tree[x].l;
		int ans;
		pushdown(x);
		ans = find(x * 2, l, r, k);
		if (ans == -1) ans = find(x * 2 + 1, l, r, k);
		return ans;
	}
	int ans;
	pushdown(x);
	ans = find(x * 2, l, r, k);
	if (r > ((tree[x].l + tree[x].r) >> 1) && ans == -1) ans = find(x * 2 + 1, l, r, k);
	return ans;
}

void assign(int x, int l, int r, ll k){
	if (l <= tree[x].l && tree[x].r <= r){
		push_assign(x, k);
		return;
	}
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	if (l <= mid) assign(x * 2, l, r, k);
	if (r > mid) assign(x * 2 + 1, l, r, k);
	update(x);
}

int main(){
	int n = Fread::read(), c = Fread::read(), m = 0;
	b[++m] = 0;
	for (register int i = 1; i <= n; i++){
		a[i] = b[++m] = Fread::read();
	}
	sort(b + 1, b + m + 1);
	m = unique(b + 1, b + m + 1) - b - 1;
	for (register int i = 1; i <= n; i++){
		a[i] = lower_bound(b + 1, b + m + 1, a[i]) - b;
	}
	build(1, 1, m);
	for (register int i = 1; i <= n; i++){
		add_constant(1, a[i], m, -b[a[i]]);
		add_arithmetical(1, a[i], m, 1);
		if (a[i] > 1){
			ll val = get_val(1, a[i]);
			add_constant(1, 1, a[i] - 1, c);
			assign(1, find(1, 1, a[i], val), a[i], val);
		}
	}
	cout << get_val(1, 1);
	return 0;
}
```
