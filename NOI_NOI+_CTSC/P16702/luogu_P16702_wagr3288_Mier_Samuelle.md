:::info[Statement]{open}

给定一个长度为 $n$ 的序列 $a_1,a_2,\dots,a_n$。有 $q$ 次操作：

- 若 $op=0$，给定 $l,r,x$，将 $a_l \sim a_r$ 加上 $x$；
- 若 $op=1$，给定 $l,r$，记 $L_i=\max_{l \le j \le i} a_j$，$R_i=\max_{i \le j \le r} a_j$，求 $\sum_{l \le i \le r} \min(L_i,R_i)-a_i$。

其中 $n \le 5 \times 10^6$，$q \le 5 \times 10^4$。

:::

由 $\min(a,b)=a+b-\max(a,b)$ 知：

$$\sum_{l \le i \le r} \min(L_i,R_i)-a_i = \sum_{l \le i \le r} L_i+R_i-\max(L_i,R_i)-a_i$$

易知 $\max(L_i,R_i)=\max_{l \le j \le r} a_j$，记该值为 $M$，则：

$$\sum_{l \le i \le r} \min(L_i,R_i)-a_i = \sum_{l \le i \le r} L_i+\sum_{l \le i \le r}R_i-(r-l+1) \cdot M-\sum_{l \le i \le r} a_i$$

由此可知，我们要维护的就是 $\sum L_i,\sum R_i,M,\sum a_i$ 这四个东西，其中后两个是简单的，麻烦的是前两个，因为合并的时候不能直接相加，以 $L_i$ 为例，还要考虑左边的区间对右边的区间的影响。

据此，我们设 $f_L(u,k)$ 表示：进入线段树上的节点 $u$ 时，前缀 max 已为 $k$，此时 $u$ 代表的区间的 $\sum L_i$。记 $\text{lc}$ 为 $u$ 的左儿子，$\text{rc}$ 为 $u$ 的右儿子。

- 若 $\text{mx}_u \le k$，则 $k$ 会覆盖掉 $u$ 中的所有前缀 max，此时 $f_L(u,k)=\text{len}_u \cdot k$；
- 否则，若 $u$ 是叶子节点，则说明 $\text{mx}_u>k$，此时 $f_L(u,k)=\text{mx}_u$；
- 否则，若 $\text{mx}_{\text{lc}} \le k$，则 $k$ 会覆盖掉 $\text{lc}$ 中的所有前缀 max，并会影响 $\text{rc}$，此时 $f_L(u,k)=\text{len}_{\text{lc}} \cdot k+f_L(\text{rc},k)$；
- 否则 $\text{mx}_{\text{lc}} > k$，则 $k$ 无法覆盖 $\text{lc}$，不会影响 $\text{rc}$，此时 $f_L(u,k)=f_L(\text{lc},k)+L_u-L_{\text{lc}}$。

至此，我们做到了每次只递归一侧子树，单次查询 $O(\log n)$。同理有 $f_R$。考虑怎么处理区间查，需要先把 $[l,r]$ 在线段树上对应的节点拆出来，每次往 $f_L,f_R$ 传入的 $k$ 就是前面/后面所有节点的 max。复杂度 $O(q \log^2 n)$。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
#define lc (u << 1)
#define rc ((u << 1) | 1)
using namespace std;
typedef long long ll;
typedef pair<int, int> pii;
const int MAXN = 5e6 + 10, MAXM = 2e7 + 10;
const ll INF = 0x3f3f3f3f3f3f3f3f;
ll h[MAXN];
int n, q;
vector <int> seg;
struct Segment_tree{
	int len[MAXM], li[MAXM], ri[MAXM];
	ll mx[MAXM], sum[MAXM], ls[MAXM], rs[MAXM], tg[MAXM];
	void pushdown(int u){
		if (tg[u]){
			mx[lc] += tg[u];
			mx[rc] += tg[u];
			sum[lc] += tg[u] * len[lc];
			sum[rc] += tg[u] * len[rc];
			ls[lc] += tg[u] * len[lc];
			ls[rc] += tg[u] * len[rc];
			rs[lc] += tg[u] * len[lc];
			rs[rc] += tg[u] * len[rc];
			tg[lc] += tg[u];
			tg[rc] += tg[u];
			tg[u] = 0;
		}
		return;
	}
	ll findl(int u, ll k){
		if (k >= mx[u]){
			return k * len[u];
		}
		if (li[u] == ri[u]){
			return mx[u];
		}
		pushdown(u);
		if (k >= mx[lc]){
			return k * len[lc] + findl(rc, k);
		}
		return findl(lc, k) + ls[u] - ls[lc];
	}
	ll findr(int u, ll k){
		if (k >= mx[u]){
			return k * len[u];
		}
		if (li[u] == ri[u]){
			return mx[u];
		}
		pushdown(u);
		if (k >= mx[rc]){
			return findr(lc, k) + k * len[rc];
		}
		return rs[u] - rs[rc] + findr(rc, k);
	}
	void pushup(int u){
		mx[u] = max(mx[lc], mx[rc]);
		sum[u] = sum[lc] + sum[rc];
		ls[u] = ls[lc] + findl(rc, mx[lc]);
		rs[u] = findr(lc, mx[rc]) + rs[rc];
		return;
	}
	void build(int u, int l, int r){
		tg[u] = 0;
		len[u] = r - l + 1;
		li[u] = l;
		ri[u] = r;
		if (l == r){
			mx[u] = sum[u] = ls[u] = rs[u] = h[l];
			return;
		}
		int mid = (l + r) >> 1;
		build(lc, l, mid);
		build(rc, mid + 1, r);
		pushup(u);
		return;
	}
	void modify(int u, int ql, int qr, ll val){
		if (ql <= li[u] && ri[u] <= qr){
			mx[u] += val;
			sum[u] += val * (ri[u] - li[u] + 1);
			ls[u] += val * (ri[u] - li[u] + 1);
			rs[u] += val * (ri[u] - li[u] + 1);
			tg[u] += val;
			return;
		}
		int mid = (li[u] + ri[u]) >> 1;
		pushdown(u);
		if (ql <= mid){
			modify(lc, ql, qr, val);
		}
		if (qr > mid){
			modify(rc, ql, qr, val);
		}
		pushup(u);
		return;
	}
	void query(int u, int ql, int qr){
		if (ql <= li[u] && ri[u] <= qr){
			seg.push_back(u);
			return;
		}
		int mid = (li[u] + ri[u]) >> 1;
		pushdown(u);
		if (ql <= mid){
			query(lc, ql, qr);
		}
		if (qr > mid){
			query(rc, ql, qr);
		}
		return;
	}
}tr;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> q;
	for (int i = 0; i < n; i++){
		cin >> h[i];
	}
	tr.build(1, 0, n - 1);
	while (q--){
		int op;
		cin >> op;
		if (op == 0){
			int l, r, x;
			cin >> l >> r >> x;
			tr.modify(1, l, r, x);
		}
		else{
			int l, r;
			cin >> l >> r;
			seg.clear();
			tr.query(1, l, r);
			ll sum = 0, ls = 0, rs = 0, mx = -INF;
			for (int u : seg){
				ls += tr.findl(u, mx);
				mx = max(mx, tr.mx[u]);
				sum += tr.sum[u];
			}
			mx = -INF;
			for (int i = (int)seg.size() - 1; i >= 0; i--){
				int u = seg[i];
				rs += tr.findr(u, mx);
				mx = max(mx, tr.mx[u]);
			}
			cout << ls + rs - (r - l + 1) * mx - sum << "\n";
		}
	}
	return 0;
}
```

:::
