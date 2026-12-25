> ——欸？为什么我的 set 它 T 了 ？  
——试试线段树，超级简单的……

### 题解：P4477 [BJWC2018] 基础匹配算法练习题

前置知识：普通莫队、单点修改+单点查询线段树、二分 ~~（这个应该是人都会）~~。

题目给定一个长度为 $N$ 的序列 $A$ 和长度为 $M$ 的序列 $B$ 以及 $Q$ 个询问：求对于区间 $[L,R]$，点对 $(i,j)$ 满足 $i \in [1,N],j \in [L,R],A_i+B_j \le Z$ 的最大数量，其中 $Z$ 为给定常量，同一个 $i$ 只能出现一次，同一个 $j$ 也只能出现一次。

看到“区间”，就可以考虑使用莫队解决这道题，那么怎么实现 add 和 del 呢？可以想到将 $A$ 从小到大排序，二分地预处理 $mx_j$ 表示最大的 $i$ 使 $A_i+B_j \le Z$，并维护线段树 $suma$、$sumb$ 分别表示区间 $[l,r]$ 内未匹配的 $A$ 的数量和 $mx$ 值在区间 $[l,r]$ 内的未匹配的 $B$ 的数量。

对于加入的 $idx$，我们先检查 $mx_{idx}$ 是否已经被匹配，若其没被匹配，即 $suma[mx_{idx},mx_{idx}]=1$，贪心地将 $mx_{idx}$ 和 $idx$ 匹配，将 $suma[mx_{idx},mx_{idx}]$ 减 $1$ 变为 $0$；若其已匹配，即 $suma[mx_{idx},mx_{idx}]=0$，则将 $sumb[mx_{idx},mx_{idx}]$ 加 $1$。

对于删除 $idx$，我们先检查还有没有其它的 $k$ 满足 $mx_k = mx_{idx}$，若没有，即 $sumb[mx_{idx},mx_{idx}] = 0$，那么根据之前 $\textup{add}$ 中的贪心逻辑，$mx_{idx}$ 肯定和 $idx$ 匹配了，故应该将 $suma[mx_{idx},mx_{idx}]$ 加 $1$ 变为 $1$；若有，即 $sumb[mx_{idx},mx_{idx}] \neq 0$，直接将 $sumb[mx_{idx},mx_{idx}]$ 减 $1$ 即可（不论 $mx_{idx}$ 是否与 $idx$ 匹配，因为 $mx_{idx}$ 与 $idx$、$k$ 匹配是等价的）。

如何计算答案呢？——将 $suma$ 与 $sumb$ 合并。

很容易想到直接将 $suma[ls]$ 与 $suma[rs]$ 相加，$sumb[ls]$ 与 $sumb[rs]$ 相加，但这样做漏掉了一种可能：$ls$ 中的 $A$ 与 $rs$ 中的 $B$ 匹配！回顾之前的定义，$sumb$ 是 $mx$ 值在区间 $[l,r]$ 内的未匹配的 $B$ 的数量。既然 $i$ 的 $mx$ 值在 $rs$ 中，那么 $B_i$ 一定可以和 $rs$ 前的 $A$ 匹配，故它也可以和 $ls$ 中的 $A$ 匹配，而匹配的数量显然是 $\min\{suma[ls],sumb[rs]\}$。

最后，整个区间内的未匹配的 $B$ 的数量就是 $sumb[1]$，答案便是 $R-L+1-sumb[1]$。

不过，这个算法还有个坑，可能加入的 $idx$ 与任何一个 $A$ 都无法匹配，这种情况下，我们需要维护一个 $cnt$ 变量，用来表示这种情况的出现次数，每当 $B_{idx}+A_1>Z$ 时，将 $cnt$ 加 $1$。删除时同理，将加 $1$ 改为减 $1$ 即可。

That's all。接下来就是代码环节了：

```cpp
#include <bits/stdc++.h>

using namespace std;

const int MAX_N = 2e5 + 50;

int N, M, Z, Q, A[MAX_N], B[MAX_N];
int suma[MAX_N << 2], sumb[MAX_N << 2];

#define ls(cur) cur << 1
#define rs(cur) cur << 1 | 1

void pushup(int cur) {
	int tmp = min(suma[ls(cur)], sumb[rs(cur)]);
	suma[cur] = suma[ls(cur)] + suma[rs(cur)] - tmp;
	sumb[cur] = sumb[ls(cur)] + sumb[rs(cur)] - tmp;
}

void tree_add(int* tr, int cur, int l, int r, int idx, int val) {
	if (l == r) {
		tr[cur] += val;
		return ;
	}
	int mid = l + r >> 1;
	if (idx <= mid)
		tree_add(tr, ls(cur), l, mid, idx, val);
	else
		tree_add(tr, rs(cur), mid + 1, r, idx, val);
	pushup(cur);
}

int tree_query(int* tr, int cur, int l, int r, int idx) {
	if (l == r)
		return tr[cur];
	int mid = l + r >> 1;
	if (idx <= mid)
		return tree_query(tr, ls(cur), l, mid, idx);
	else
		return tree_query(tr, rs(cur), mid + 1, r, idx);
}

int pos[MAX_N], ans[MAX_N], mx[MAX_N], cnt;
struct Query {
	int l, r, id;
	bool operator < (const Query& q) const {
		if (pos[l] != pos[q.l])
			return pos[l] < pos[q.l];
		return (pos[l] & 1) ? r < q.r : r > q.r;
	}
} q[MAX_N];

void add(int idx) {
	if (B[idx] + A[1] > Z) {
		cnt++;
		return ;
	}
	if (tree_query(suma, 1, 1, N, mx[idx]) == 1)
		tree_add(suma, 1, 1, N, mx[idx], -1);
	else
		tree_add(sumb, 1, 1, N, mx[idx], 1);
}

void del(int idx) {
	if (B[idx] + A[1] > Z) {
		cnt--;
		return ;
	}
	if (tree_query(sumb, 1, 1, N, mx[idx]) == 0)
		tree_add(suma, 1, 1, N, mx[idx], 1);
	else
		tree_add(sumb, 1, 1, N, mx[idx], -1);
}

void mo_algo() {
	const int size = sqrt(M);
	for (int i = 1; i <= M; i++)
		pos[i] = i / size + 1;
	sort(q + 1, q + Q + 1);
	int l = 1, r = 0;
	for (int i = 1; i <= Q; i++) {
		int ql = q[i].l, qr = q[i].r;
		while (l > ql) add(--l);
		while (r < qr) add(++r);
		while (l < ql) del(l++);
		while (r > qr) del(r--);
		ans[q[i].id] = r - l + 1 - cnt - max(sumb[1], 0);
	}
}

int main() {
	cin >> N >> M >> Z;
	for (int i = 1; i <= N; i++) {
		cin >> A[i];
		tree_add(suma, 1, 1, N, i, 1);
	}
	sort(A + 1, A + N + 1);
	for (int i = 1; i <= M; i++) {
		cin >> B[i];
		mx[i] = upper_bound(A + 1, A + N + 1, Z - B[i]) - A - 1;
	}
	cin >> Q;
	for (int i = 1; i <= Q; i++) {
		q[i].id = i;
		cin >> q[i].l >> q[i].r;
	}
	mo_algo();
	for (int i = 1; i <= Q; i++)
		cout << ans[i] << '\n';
    return 0;
}
```

（好像什么都没讲，又好像什么都讲了，算了，就这样了……
