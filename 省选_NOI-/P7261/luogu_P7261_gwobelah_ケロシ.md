题解里为什么都是什么莫队和分块（恼

题目中的这个东西叫做绝对众数，即在可重集中出现次数超过集合大小一半的数。

若一个可重集存在绝对众数，则可以用摩尔投票算法找出解。

简单讲一下尔投票算法，存储两个信息，当前的元素 $x$ 和计数器 $c$，初始 $c=0$。

接下来加入一个元素 $a$，分情况讨论：

- 若 $c=0$，则将当前元素 $x$ 设为 $a$。
- 若 $a=x$，也就是加入相同元素，那么 $c$ 加一。
- 反之，若 $a \ne x$，也就是加入不同元素，那么 $c$ 减一。

```cpp
int x = 0, c = 0;
FOR(i, 1, n) {
	if(c == 0) x = a[i];
	if(a[i] == x) c ++;
	else c --;
}
```

不难发现这个算法可以在存在绝对众数时找出绝对众数，即为最后的 $x$。

然后这个东西构成交换半群，简单来说就是把 $(x,c)$ 作为一个信息，可以和别的信息 $(x',c')$ 合并，并且有交换律和结合律。

```cpp
Node & operator += (Node A) {
	if(x == A.x) c += A.c;
	else if(A.c > c) x = A.x, c = A.c - c;
	else c -= A.c;
	return * this;
}
```

所以直接使用线段树维护，然后再检测一下找出的元素是否是区间的绝对众数即可，两部分均为 $O(m \log n)$，时间复杂度 $O(n+m\log n)$。

```cpp
const int N = 3e5 + 5;
int n, m, q, a[N];
vector<int> e[N];
struct Node { // 摩尔投票信息
	int x, c;
	Node & operator += (Node A) {
		if(x == A.x) c += A.c;
		else if(A.c > c) x = A.x, c = A.c - c;
		else c -= A.c;
		return * this;
	}
	Node operator + (Node A) {
		A += * this;
		return A;
	}
};
struct SgT {
	int le[N << 2], ri[N << 2];
	Node F[N << 2];
	void pushup(int u) {
		F[u] = F[u << 1] + F[u << 1 | 1];
	}
	void build(int u, int l, int r) {
		le[u] = l, ri[u] = r;
		if(l == r) {
			F[u] = {a[l], 1};
			return;
		}
		int mid = l + r >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		pushup(u);
	}
	Node query(int u, int l, int r) {
		if(l <= le[u] && ri[u] <= r) {
			return F[u];
		}
		int mid = le[u] + ri[u] >> 1;
		if(r <= mid) return query(u << 1, l, r);
		if(mid < l) return query(u << 1 | 1, l, r);
		return query(u << 1, l, r) + query(u << 1 | 1, l, r);
	}
} t;
int query(int r, int x) {
	return lower_bound(begin(e[x]), end(e[x]), r + 1) - begin(e[x]);
}
int query(int l, int r, int x) {
	return query(r, x) - query(l - 1, x);
}
void solve() {
	cin >> n >> m;
	FOR(i, 1, n) cin >> a[i];
	FOR(i, 1, n) e[a[i]].push_back(i);
	t.build(1, 1, n);
	cin >> q;
	REP(_, q) {
		int l, r;
		cin >> l >> r;
		auto h = t.query(1, l, r);
		if(query(l, r, h.x) > (r - l + 1) / 2) 
			cout << "yes " << h.x << endl;
		else cout << "no" << endl;
	}
}
```
