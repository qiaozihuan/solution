大常数选手前来报道。

### 题意

给定长度为 $n$ 值域为 $[1,3]$ 的颜色序列 $a$。求出最长的区间长度 $[l,r]$，满足区间内同种颜色出现次数的**最大值**减去**最小值** $\le$ 给定 $k$。

### 思路

不妨记颜色 $i$ 出现次数为 $c_i$。$\max c_i - \min c_i\le k$ 的限制可以被转化为：

- $|c_1-c_2|\le k$

- $|c_1-c_3|\le k$

- $|c_2-c_3|\le k$

考虑使用前缀和来快速计算区间和。记 $s_{i,j}$ 表示 $a_{1\sim i}$ 中出现颜色 $j$ 的个数，则有：

- $|(s_{r,1}-s_{l-1,1})-(s_{r,2}-s_{l-1,2})|\le k$

- $|(s_{r,1}-s_{l-1,1})-(s_{r,3}-s_{l-1,3})|\le k$

- $|(s_{r,2}-s_{l-1,2})-(s_{r,3}-s_{l-1,3})|\le k$

独立两端点并去掉绝对值。记 $A_i=s_{i,1}-s_{i,2},B_i=s_{i,1}-s_{i,3},C_i=s_{i,2}-s_{i,3}$，则有：

- $A_{l-1}\in [A_r-k,A_r+k]$

- $B_{l-1}\in [B_r-k,B_r+k]$

- $C_{l-1}\in [C_r-k,C_r+k]$

枚举 $r$，求所有满足条件的 $l-1$ 的最小值。这是三维数点，对 $A_r$ 扫描线，需要支持单点插入 $/$ 删除，矩阵查询，使用树套树实现即可。

由于我不会单点删，所以这里提供一种不用支持单点删除的方法：每 $2k$ 个位置分一块，每个 $A_r$ 对应的区间 $[A_r-k,A_r+k]$ 区间长度为 $2k+1$，所以必然恰好对应相邻两个块的前缀和后缀。所以按照 $A$ 从小到大和从大到小两种顺序各扫一遍，每到块端点就清空即可。

当然，$k=0$ 的时候你要用 $0$ 作为块长分块哦，高不高兴。对此我们直接写特殊性质即可。此时 $(A_r,B_r,C_r)=(A_{l-1},B_{l-1},C_{l-1})$，开个哈希表即可。~~这里我偷懒使用了 `map`，诶管你这那的。~~

实际树套树实现可以使用线段树套线段树，由于值域是 $O(n)$，所以对于一个长度为 $len$ 的区间开一个大小 $O(len)$ 的线段树是没问题的，总空间是 $O(n\log n)$ 的，但是常数好像比较大就是了。

我使用了线段树套 FHQ Treap，好写但是常数大大哦。

总时间复杂度 $O(n\log^2 n)$ 或者 $O(n)\color{white}{\log n?}$，常数大大哦，最慢点 1.99s。

注意：

- 负数的右移有概率爆炸，请统一 $+n$ 将值域搞到非负数后再进行右移操作。我试过了是真的。

- 空间不要开小，不然会随机 WA 点，都给你超大空间了还不用。我试过了是真的。

- 清空需要上点手法，只清空操作过的位置。具体地。若一个区间的平衡树是空的说明子树肯定也是空的，不要再递归下去了。不然总时间复杂度变成 $O(\dfrac{n^2}{k})$ 了哦耶。我没试过但是是真的。

- 同一棵平衡树中若有多个下标一样的值，把值大的删掉取最小的。我试过了是真的。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef int ll;
const ll inf = INT_MAX;
ll n, k, c[200002], ans, idx, rt[2000002];
map<pair<ll, ll>, ll> mp;
ll rd() { return rand() << 16 | rand(); }
struct node2 {
	ll v0, v1, v2, p;
	bool operator < (const node2 y) const {
		return v0 < y.v0;
	}
} a[200002];

struct node { ll v1, v2, mn, ls, rs, pr; } tr[8000002];
void pu(ll x) {
	tr[x].mn = min(tr[x].v2, min(tr[tr[x].ls].mn, tr[tr[x].rs].mn));
}
void split(ll x, ll v, ll &lrt, ll &rrt) {
	if (!x) return lrt = rrt = 0, void();
	if (tr[x].v1 <= v) lrt = x, split(tr[x].rs, v, tr[x].rs, rrt);
	if (tr[x].v1 >  v) rrt = x, split(tr[x].ls, v, lrt, tr[x].ls);
	pu(x);
}
ll merge(ll lrt, ll rrt) {
	if (!lrt || !rrt) return lrt | rrt;
	if (tr[lrt].pr >= tr[rrt].pr) return tr[lrt].rs = merge(tr[lrt].rs, rrt), pu(lrt), lrt;
	if (tr[lrt].pr <  tr[rrt].pr) return tr[rrt].ls = merge(lrt, tr[rrt].ls), pu(rrt), rrt;
}
void update(ll x, ll l, ll r, ll p, ll v1, ll v2) {
	ll lrt = 0, rrt = 0, trt = 0;
	split(rt[x], v1, lrt, rrt);
	split(lrt, v1 - 1, lrt, trt);
	if (!trt) tr[++ idx] = {v1, v2, v2, 0, 0, rd()}, trt = idx;
	else if (tr[trt].v2 > v2) tr[trt].v2 = tr[trt].mn = v2;
	rt[x] = merge(merge(lrt, trt), rrt);
	if (l == r) return ;
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1;
	if (mid >= p) update(ls, l, mid, p, v1, v2);
	if (mid <  p) update(rs,mid+1,r, p, v1, v2);
}
ll query(ll x, ll l, ll r, ll ansl, ll ansr, ll ansl1, ll ansr1) {
	if (ansl <= l && ansr >= r) {
		ll lrt, rrt, trt;
		split(rt[x], ansr1, lrt, rrt);
		split(lrt, ansl1 - 1, lrt, trt);
		ll res = tr[trt].mn;
		rt[x] = merge(merge(lrt, trt), rrt);
		return res;
	}
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1, res = inf;
	if (mid >= ansl) res = min(res, query(ls, l, mid, ansl, ansr, ansl1, ansr1));
	if (mid <  ansr) res = min(res, query(rs,mid+1,r, ansl, ansr, ansl1, ansr1));
	return res;
}
void clear(ll x, ll l, ll r) {
	if(!rt[x]) return ;
	rt[x] = 0;
	if (l == r) return ;
	ll mid = l + r >> 1, ls = x << 1, rs = x << 1 | 1;
	clear(ls, l, mid);
	clear(rs,mid+1,r);
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	srand(time(0));
	tr[0] = {0, inf, inf, 0, 0, rd()};
	cin >> n >> k; if (k >= n) return cout << n, 0;
	for (ll i = 1; i <= n; i ++ ) cin >> c[i];
	if (k == 0) {
		mp[{0, 0}] = 0;
		for (ll i = 1, x = 0, y = 0; i <= n; i ++ ) {
			if (c[i] == 1) x ++;
			if (c[i] == 2) y ++;
			if (c[i] == 3) x --, y --;
			if (mp.count({x, y})) ans = max(ans, i - mp[{x, y}]);
			else mp[{x, y}] = i;
		}
		cout << ans << "\n";
	}
	else {
		for (ll i = 1; i <= n; i ++ ) {
			a[i] = a[i - 1]; a[i].p = i;
			if (c[i] == 1) a[i].v0 ++, a[i].v2 ++;
			if (c[i] == 2) a[i].v1 ++, a[i].v2 --;
			if (c[i] == 3) a[i].v0 --, a[i].v1 --;
		}
		sort(a, a + n + 1);
		for (ll i = -n, p0 = 0, p1 = 0; i <= n; i += 2 * k) {
			tr[0] = {0, inf, inf, 0, 0, rd()};
			for (; p0 <= n && a[p0].v0 <= i + 2 * k - 1; p0 ++ ) {
				
				for (; p1 <= n && a[p1].v0 < a[p0].v0 - k; p1 ++ ) 
					ans = max(ans, a[p1].p - query(1, 0, 2 * n, a[p1].v1 - k + n, a[p1].v1 + k + n, a[p1].v2 - k, a[p1].v2 + k));
				update(1, 0, 2 * n, a[p0].v1 + n, a[p0].v2, a[p0].p);
			}
			for (; p1 <= n && a[p1].v0 + k < i + 2 * k; p1 ++ ) 
				ans = max(ans, a[p1].p - query(1, 0, 2 * n, a[p1].v1 - k + n, a[p1].v1 + k + n, a[p1].v2 - k, a[p1].v2 + k));
			clear(1, -n, n); idx = 0;
		}
		for (ll i = -n + (2 * n - 1) / (2 * k) * (2 * k) - 1, p0 = n, p1 = n; i > -n; i -= 2 * k) {
			tr[0] = {0, inf, inf, 0, 0, rd()};
			for (; p0 >= 0 && a[p0].v0 >= i - 2 * k + 1; p0 -- ) {
				for (; p1 >= 0 && a[p1].v0 > a[p0].v0 + k; p1 -- ) 
					ans = max(ans, a[p1].p - query(1, 0, 2 * n, a[p1].v1 - k + n, a[p1].v1 + k + n, a[p1].v2 - k, a[p1].v2 + k));
				update(1, 0, 2 * n, a[p0].v1 + n, a[p0].v2, a[p0].p);
			}
			for (; p1 >= 0 && a[p1].v0 - k > i - 2 * k; p1 -- ) 
				ans = max(ans, a[p1].p - query(1, 0, 2 * n, a[p1].v1 - k + n, a[p1].v1 + k + n, a[p1].v2 - k, a[p1].v2 + k));
			clear(1, -n, n); idx = 0;
		}
		cout << ans << "\n";
	}
}
```
