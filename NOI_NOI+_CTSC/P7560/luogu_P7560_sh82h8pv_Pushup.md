# P7560 题解

省流：线段树 + 换维扫描线。

## 题意

你需要维护 $n$ 个队列，支持以下操作：

1. `1 L R C K`：表示第 $L$ 到第 $R$ 个队列，每个队列的队尾加入 $K$ 个 $C$。
2. `2 L R K`：表示第 $L$ 到第 $R$ 个队列，每个队列的队头弹出 $K$ 个数，如果队列总元素数量 $<K$ 就清空整个队列。
3. `3 A B`：表示查询第 $A$ 个队列从队头开始数第 $B$ 个数是什么，如果队列总元素数量 $<B$ 就规定答案为 $0$。

其中 $A,L,R\leq n\leq 2.5\times 10^5$，$C\leq 2.5\times 10^5$，$K\leq 10^9$，$B\leq 10^{15}$。

## 思路

### Step1：考虑单个队列的操作序列

删除操作比较难弄，那就**正难则反**，维护出队了多少人。假设查询队列第 $B$ 个元素，查询前历史总出队 $out$ 个元素，其实是问查询前历史总入队的第 $B+out$ 个元素是什么。

我们发现如果没有清空队列的操作，本题将会非常好做，于是考虑让我们不处理清空队列的操作，这时可以带上时间 $t$。具体地：

- **T1**：出入队，修改是在线段树的位置 $t$，$+k$（入队）或者 $-k$（出队），支持查询前缀 $[1,t]$ 的前缀和最小值及其对应的位置。如果前缀和最小值 $<0$，假设对应位置是 $t_0$，说明第 $t_0$ 次出栈操作把队列清空了，以后再也没有清空过队列；如果前缀和最小值 $\geq 0$，让 $t_0=0$。
- **T2**：出队，修改是在线段树的位置 $t$，$+k$（出队），支持查询前缀 $[1,t]$ 的前缀和 $out$。
- **T3**：入队，修改是在线段树的位置 $t$，$+k$（入队），支持查询线段树上第一个前缀和 $\geq$ 给定值 $B+out$ 的 $t$ 在哪，答案就是该操作对应的 $c$。

我们成功解决了单个队列如何维护，那如何扩展至多个队列呢？

### Step2：考虑扩展至多个队列

其实也很简单，用（换维）**扫描线**即可。扫描线扫队列下标，线段树维护该队列对应的操作。

对于在 $[l,r]$ 的操作，在 $l$ 位置加入线段树，在 $r+1$ 移除操作即可。

## 实现

我用的一棵线段树，线段树上维护多个信息。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 25e4+10;
int n, m, q, ans[N];
struct Operation {
	int op;
	int k;
	int c;
} ops[N];
vector<int>add[N], rem[N], ord, que[N];
int lson(int id) {
	return id + id;
}
int rson(int id) {
	return id + id + 1;
}
struct segment_tree {
	int sum, in, out, min_pref, min_pos;
} t[N * 4];
void pushup(int id, int l, int r) {
	int mid = (l + r) >> 1;
	t[id].sum = t[lson(id)].sum + t[rson(id)].sum;
	t[id].in = t[lson(id)].in + t[rson(id)].in;
	t[id].out = t[lson(id)].out + t[rson(id)].out;
	int c1 = t[lson(id)].min_pref;
	int c2 = t[lson(id)].sum + t[rson(id)].min_pref;
	if (c1 < c2) {
		t[id].min_pref = c1;
		t[id].min_pos = t[lson(id)].min_pos;
	} else if (c1 > c2) {
		t[id].min_pref = c2;
		t[id].min_pos = mid -l + 1 + t[rson(id)].min_pos;
	} else if (c1 == c2) {
		t[id].min_pref = c1;
		t[id].min_pos = max(mid - l + 1 + t[rson(id)].min_pos,
							t[lson(id)].min_pos);				  ;
	}
}
void build(int id,int l,int r){
	t[id]={0,0,0,LLONG_MAX,0};
	if(l==r)return;
	int mid=(l+r)>>1;
	build(lson(id),l,mid);
	build(rson(id),mid+1,r);
}
void update(int id, int l, int r, int pos, int sum, int in, int out, int min_pref, int min_pos) {
	if (l == r) {
		t[id].sum = sum;
		t[id].in = in;
		t[id].out = out;
		t[id].min_pref = min_pref;
		t[id].min_pos = min_pos;
		return;
	}
	int mid = (l + r) >> 1;
	if (pos <= mid) update(lson(id), l, mid, pos, sum, in, out, min_pref, min_pos);
	else update(rson(id), mid + 1, r, pos, sum, in, out, min_pref, min_pos);
	pushup(id, l, r);
}
int query_out(int id, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) return t[id].out;
	int mid = (l + r) >> 1;
	int res = 0;
	if (ql <= mid) res += query_out(lson(id), l, mid, ql, qr);
	if (qr > mid)  res += query_out(rson(id), mid + 1, r, ql, qr);
	return res;
}
pair<int, int> query_pref(int id, int l, int r, int ql, int qr, int &acc) {
	if (ql <= l && r <= qr) {
		int val = acc + t[id].min_pref;
		int pos = t[id].min_pos + (l - 1);
		acc += t[id].sum;
		return {val, pos};
	}
	int mid = (l + r) >> 1;
	pair<int, int> res = {LLONG_MAX, 0};
	if (ql <= mid) {
		auto left = query_pref(lson(id), l, mid, ql, qr, acc);
		if (left.first < res.first || (left.first == res.first && left.second > res.second))
			res = left;
	}
	if (qr > mid) {
		auto right = query_pref(rson(id), mid + 1, r, ql, qr, acc);
		if (right.first < res.first || (right.first == res.first && right.second > res.second))
			res = right;
	}
	return res;
}
bool find_first(int id, int l, int r, int ql, int qr, int &acc, int target, int &pos) {
	if (r < ql || l > qr) return 0;
	if (ql <= l && r <= qr) {
		if (acc + t[id].in < target) {
			acc += t[id].in;
			return 0;
		}
		if (l == r) {
			pos = l;
			return 1;
		}
	}
	int mid = (l + r) >> 1;
	if (find_first(lson(id), l, mid, ql, qr, acc, target, pos)) return 1;
	if (find_first(rson(id), mid + 1, r, ql, qr, acc, target, pos)) return 1;
	return 0;
}

signed main() {
	cin >> n >> m >> q;
	for (int i = 1; i <= q; i++) {
		int t;
		cin >> t;
		if (t == 1) {
			int l, r, c, k;
			cin >> l >> r >> c >> k;
			ops[i].op = 1;
			ops[i].k = k;
			ops[i].c = c;
			add[l].push_back(i);
			rem[r + 1].push_back(i);
		} else if (t == 2) {
			int l, r, k;
			cin >> l >> r >> k;
			ops[i].op = 2;
			ops[i].k = k;
			add[l].push_back(i);
			rem[r + 1].push_back(i);
		} else if (t == 3) {
			int a, b;
			cin >> a >> b;
			ops[i].op = 3;
			ops[i].k = b;
			ord.push_back(i);
			que[a].push_back(i);
		}
	}
	for (int i = 1; i <= n; i++) {
		for (int id : rem[i]) {
			update(1, 1, q, id, 0, 0, 0, 0, 0);
		}
		for (int id : add[i]) {
			if (ops[id].op == 1) {
				int k = ops[id].k;
				update(1, 1, q, id, k, k, 0, k, 1);
			} else {
				int k = ops[id].k;
				update(1, 1, q, id, -k, 0, k, -k, 1);
			}
		}
		for (int id : que[i]) {
			int b = ops[id].k;
			int acc = 0;
			pair<int, int>p = query_pref(1, 1, q, 1, id, acc);
			int t0 = 0;
			if (p.first < 0) t0 = p.second;
			int out = 0;
			if (t0 < id)out = query_out(1, 1, q, t0 + 1, id);
			int target = b + out;
			int pos = -1;
			acc = 0;
			if (t0 < id && find_first(1, 1, q, t0 + 1, id, acc, target, pos)) {
				ans[id] = ops[pos].c;
			} else {
				ans[id] = 0;
			}
		}
	}
	for (int id : ord) {
		cout << ans[id] << '\n';
	}
}
