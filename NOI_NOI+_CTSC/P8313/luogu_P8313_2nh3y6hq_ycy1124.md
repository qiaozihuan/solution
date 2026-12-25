好想但是很垃圾的做法。
### 思路
这个东西看起来非常困难，考虑先把限制转一下。注意到对于存在区间众数的条件我们还需要考虑区间众数是什么，那么不如我们直接考虑每个值在哪些区间内是区间众数。考虑需要快速求出一个区间内某种数字的出现次数，容易想到前缀和。此时令前缀和数组为 $s$，不难将区间 $[l+1,r]$ 满足条件的限制改写为 $2(s_r-s_l)>r-l$，移项得到 $2s_r-r>2s_l-l$，不妨设 $b_i=2s_i-i$，此时就是要求这个东西的二维偏序。注意到此时我们的 $b_i$ 可以产生贡献的值域是 $[1,b_i)$，因此可以用值域线段树维护。但此时发现一个问题，如果我们每次枚举每个值的时候都遍历每个位置做一次询问，复杂度肯定爆炸。注意到枚举到值 $x$ 时，我们将整个序列按 $a_i=x$ 的位置分成很多段，那么此时我们每一段的 $b$ 都是连续递减的。此时，我们考虑在线段树上维护一个 $f_i=\sum [b_j\le i]$，那么我们每一段的贡献相当于在线段树上做了一次区间询问。直接维护区间加等差数列，区间查询和即可。

细节，注意到每一次处理完一个值之后线段树要回退到初始状态。如果你直接用栈支持撤销空间可能会炸，但是注意到每个点只需要撤销一次即可。因此打个标记就行。
### 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 5e5 + 5;
int n, a[N], st[N * 12], idx, tot, op;
bool vis[N * 12];
ll ans;
map <int, int> mp;
vector <int> v[N];
struct node {
	int l, r;
	ll b;
	int k;
	ll v;
} tr[N * 12];
struct Node {
	ll b;
	int k;
	ll v;
} St[N * 12];
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define mid (tr[p].l + tr[p].r >> 1)
void build(int p, int l, int r) {
	tr[p].l = l, tr[p].r = r;
	if(l == r) {
		return;
	}
	build(ls(p), l, mid);
	build(rs(p), mid + 1, r);
}
void addtg(int p, ll b, ll k) {
	if(!vis[p]) {
		vis[p] = 1;
		St[++ tot] = {tr[p].b, tr[p].k, tr[p].v};
		st[tot] = p;
	}
	tr[p].b += b;
	tr[p].k += k;
	tr[p].v += 1ll * (2 * b + (tr[p].r - tr[p].l) * k) * (tr[p].r - tr[p].l + 1) / 2;
}
void push_up(int p) {
	if(!vis[p]) {
		vis[p] = 1;
		St[++ tot] = {tr[p].b, tr[p].k, tr[p].v};
		st[tot] = p;
	}
	tr[p].v = tr[ls(p)].v + tr[rs(p)].v;
}
void push_down(int p) {
	if(tr[p].b == 0 && tr[p].k == 0) {
		return;
	}
	if(!vis[p]) {
		vis[p] = 1;
		St[++ tot] = {tr[p].b, tr[p].k, tr[p].v};
		st[tot] = p;
	}
	addtg(ls(p), tr[p].b, tr[p].k);
	addtg(rs(p), tr[p].b + 1ll * (tr[ls(p)].r - tr[ls(p)].l + 1) * tr[p].k, tr[p].k);
	tr[p].k = tr[p].b = 0;
}
void push_date(int p, int l, int r, ll b, ll k) {
	if(l > r) {
		return;
	}
	if(tr[p].l >= l && tr[p].r <= r) {
		addtg(p, b, k);
		return;
	}
	push_down(p);
	if(l > mid) {
		push_date(rs(p), l, r, b, k);
	}
	else if(r <= mid) {
		push_date(ls(p), l, r, b, k);
	}
	else {
		push_date(ls(p), l, mid, b, k);
		push_date(rs(p), mid + 1, r, b + 1ll * (mid - l + 1) * k, k);
	}
	push_up(p);
}
int query(int p, int l, int r) {
	if(l > r) {
		return 0;
	}
	if(tr[p].l >= l && tr[p].r <= r) {
		return tr[p].v;
	}
	push_down(p);
	if(l > mid) {
		return query(rs(p), l, r);
	}
	else if(r <= mid) {
		return query(ls(p), l, r);
	}
	else {
		return query(ls(p), l, r) + query(rs(p), l, r);
	}
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i ++) {
		cin >> a[i];
		if(!mp[a[i]]) {
			mp[a[i]] = ++ idx;
		}
		a[i] = mp[a[i]];
		// cout << a[i] << '\n';
		v[a[i]].push_back(i);
	}
	build(1, 0, 3 * n);
	// cout << v[1].size() << '\n';
	for(int i = 1; i <= idx; i ++) {
		// cout << v[i].size() << '\n';
		push_date(1, n + 1 - v[i][0], n, 1, 1);
    	push_date(1, n + 1, 3 * n, v[i][0], 0);
		// cout << v[i].size() << '\n';
		for(int j = 0; j < v[i].size(); j ++) {
			if(j + 1 < v[i].size()) {
				ans += query(1, 2 * (j + 1) + n - v[i][j + 1], 2 * (j + 1) + n - v[i][j] - 1);
				// cout << 2 * (j + 1) + n - v[i][j + 1] + 2 << ' ' << 2 * (j + 1) + n - v[i][j] + 1 << '\n';
			}
			else {
				ans += query(1, 2 * (j + 1) + n - n - 1, 2 * (j + 1) + n - v[i][j] - 1);
			}
			// cout << i << ' ' << j << ' ' << ans << '\n';
			if(j + 1 < v[i].size()) {
				push_date(1, 2 * (j + 1) + n - (v[i][j + 1] - 1), 2 * (j + 1) + n - v[i][j], 1, 1);
				push_date(1, 2 * (j + 1) + n - v[i][j] + 1, 3 * n, v[i][j + 1] - v[i][j], 0);
			}
		}
		while(tot) {
			vis[st[tot]] = 0;
			tr[st[tot]] = {tr[st[tot]].l, tr[st[tot]].r, St[tot].b, St[tot].k, St[tot].v};
			tot --;
		}
	}
	cout << ans << '\n';
	return 0;
}
/*
2si - i > 2sj - j
*/
```
