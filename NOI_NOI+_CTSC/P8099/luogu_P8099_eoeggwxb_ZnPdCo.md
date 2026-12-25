容易发现如果两个草堆绝对值超过 $k$，它们无论如何都无法交换。

也就是说，对于 $x<y$，如果有 $|h[x]-h[y]| >k$，在答案里也必定有 $x<y$。

所以从 $x$ 向 $y$ 连边，一个合法的拓扑序也是一个合法的答案。

那么题目就是要求最小的拓扑序。

对于这种具有重复值的最小拓扑序似乎是不可做的，但是我们可以挖掘性质。

在这一题中，我们可以发现如果有 $h[x]=h[y],x<y$，那么 $y$ 的出边一定是 $x$ 出边的子集。也就是说，选择 $y$ 能去的点选择 $x$ 一定能去，选择 $x$ 能去的点选择 $y$ 不一定能去。所以选择 $x$ 会更优。

所以说，我们可以使用优先队列，以 $h$ 为第一关键字，在 $h$ 相同的情况下，优先选下标小的。

另外，发现这道题的点有点多，可以使用可持久化线段树优化建图。对于每一个 $i$ 建一个只有下标为 $(i,n]$ 这些点的线段树版本，然后每次连值域在 $[1,h-k)$ 与 $(h+k,\inf)$ 的边就好了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define N 100010
ll n, k, tot, rt;
ll h[N], h2a[N];
struct node {
	ll val, Id;
	node(ll a=0,ll b=0):val(a), Id(b) {}
} a[N];
ll ls[N * 100], rs[N * 100];
ll head[N * 100], nxt[N * 100], to[N * 100], cnt, in[N * 100];
void addEdge(ll u, ll v) {
	cnt ++;
	to[cnt] = v;
	nxt[cnt] = head[u];
	head[u] = cnt;
	
	in[v] ++;
}
void build(ll l, ll r, ll &pos) {
	pos = ++ tot;
	if(l == r) {
		addEdge(pos, a[l].Id);
		return;
	}
	ll mid = (l + r) >> 1;
	build(l, mid, ls[pos]);
	build(mid + 1, r, rs[pos]);
	addEdge(pos, ls[pos]);
	addEdge(pos, rs[pos]);
}
void update(ll x, ll l, ll r, ll &pos) {
	ls[++ tot] = ls[pos];
	rs[tot] = rs[pos];
	pos = tot;
	if(l == r) {
		return;
	}
	ll mid = (l + r) >> 1;
	if(x <= mid)
		update(x, l, mid, ls[pos]);
	if(mid < x)
		update(x, mid + 1, r, rs[pos]);
	addEdge(pos, ls[pos]);
	addEdge(pos, rs[pos]);
}
void link(ll x, ll nl, ll nr, ll l, ll r, ll pos) {
	if(nl <= l && r <= nr) {
		addEdge(x, pos);
		return;
	}
	ll mid = (l + r) >> 1;
	if(nl <= mid) {
		link(x, nl, nr, l, mid, ls[pos]);
	}
	if(mid < nr) {
		link(x, nl, nr, mid + 1, r, rs[pos]);
	}
}
auto cmp = [](const node &x, const node &y) {
	return x.val < y.val;
};
int main() {
	freopen("minimizing.in", "r", stdin);
	freopen("minimizing.out", "w", stdout);
	scanf("%lld %lld", &n, &k);
	for(ll i = 1; i <= n; i ++) {
		scanf("%lld", &h[i]);
		a[i].val = h[i];
		a[i].Id = i;
	}
	tot = n;
	sort(a + 1, a + 1 + n, cmp);
	build(1, n, rt);
	for(ll i = 1; i <= n; i ++) {
		h2a[a[i].Id] = i;
	}
	for(ll i = 1; i <= n; i ++) {
		update(h2a[i], 1, n, rt);
		ll L = lower_bound(a + 1, a + 1 + n, node(h[i] - k, 0), cmp) - a - 1,
		   R = lower_bound(a + 1, a + 1 + n, node(h[i] + k + 1, 0), cmp) - a;
		if(1 <= L) link(i, 1, L, 1, n, rt);
		if(R <= n) link(i, R, n, 1, n, rt);
		L = lower_bound(a + 1, a + 1 + n, node(h[i], 0), cmp) - a,
		R = upper_bound(a + 1, a + 1 + n, node(h[i], 0), cmp) - a - 1;
		link(i, L, R, 1, n, rt);
	}
	
	priority_queue<pair<ll, ll> > q;
	
	for(ll i = 1; i <= tot; i ++) {
		if(in[i] == 0) {
			if(i <= n) q.push(make_pair(- h[i], i));
			else q.push(make_pair(1e9, i));
		}
	}
	
	while(!q.empty()) {
		ll u = q.top().second;
//		printf("now: %lld\n", u);
		q.pop();
		if(u <= n) printf("%lld\n", h[u]);
		for(ll i = head[u]; i; i = nxt[i]) {
			ll v = to[i];
			in[v] --;
			if(in[v] == 0) {
				if(v <= n) q.push(make_pair(- h[v], v));
				else q.push(make_pair(1e9, v));
			}
		}
	}
}
```
