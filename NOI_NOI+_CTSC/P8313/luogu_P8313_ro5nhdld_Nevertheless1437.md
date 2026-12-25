模拟赛 T3。

显然绝对众数只有一个。

那么你就考虑对于一个数 $x$ 数有多少个区间是以 $x$ 产生贡献的。考虑记 $x$ 的前缀出现次数：

$$
s_r - s_{l - 1} > \frac{r - l + 1}{2}
$$

$$
2s_r - r > 2s_l - (l - 1)
$$

怎么去维护？感觉会巨大复杂！


## Hint：

考虑每次加这些数与前面产生的贡献。

考虑一个出现位置 $i$ 以及其后面的 $(i, nxt_i)$ 这一段。端内显然是按照定义，没有顺序对的。

于是考虑维护值域上的桶 $t$。每次查询 $[l, r]$ 与前面形成的顺序对，然后 $[l, r]$ 加 $1$。

你考虑顺序对分两种：

- $i < l - 1$ 的 贡献是对 $[l, r]$ 都成立的，那么贡献就是：

$$
\sum_{i < l - 1} (r - l + 1) t_i
$$

- $i \in [l - 1, r - 1]$ 手玩可以知道其实就是：

$$
\sum_{i \in [l - 1, r - 1]} (r - i + 1) t_i
$$

你通过模拟可以知道，这个是一个二维前缀和的形式，反而手玩出来的式子不那么显然。

那么就是线段树维护区间加，区间二维前缀和。

后者可以通过维护 $ia_i$ 以及 $a_i$ 的和来计算出来，感觉我写复杂了。

时间复杂度线性对数。

```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; i ++)
#define per(i, r, l) for (int i = r; i >= l; i --)
#define lc x << 1
#define rc x << 1 | 1
using namespace std;
typedef long long ll;

const int _ = 2e5 + 5;

// 枚举 i。
// +1 -1 转化为 sr - sl > 0
// 区间加等差数列，全局顺序对是吧。
// 我只会根号，乐。
// 考虑究竟是怎么做 polylog 的？？
// 维护 iai 就好了，等下再维护区间和。区间加平移量。
ll si[_ << 3], s[_ << 3], tag[_ << 3];
ll su (int l, int r) { return 1ll * (r - l + 1) * (l + r) / 2; }
inline void apply (int x, int l, int r, int k) {
	s[x] += 1ll * (r - l + 1) * k, 
	si[x] += su(l, r) * k, tag[x] += k;
}
inline void pushup (int x) { s[x] = s[lc] + s[rc], si[x] = si[lc] + si[rc]; }
inline void pushdown (int x, int l, int mid, int r) {
	if (tag[x]) {
		apply(lc, l, mid, tag[x]), apply(rc, mid + 1, r, tag[x]);
		tag[x] = 0;
	}
}
void modify (int x, int l, int r, int ql, int qr, int k) {
	if (ql <= l && r <= qr) return apply(x, l, r, k);
	int mid = (l + r) >> 1; pushdown(x, l, mid, r);
	if (ql <= mid) modify(lc, l, mid, ql, qr, k);
	if (qr > mid) modify(rc, mid + 1, r, ql, qr, k);
	return pushup(x);
}
ll query (int x, int l, int r, int ql, int qr, int op) {
	if (ql <= l && r <= qr) return op == 1 ? s[x] : si[x];
	int mid = (l + r) >> 1;
	ll ret = 0; pushdown(x, l, mid, r);
	if (ql <= mid) ret += query(lc, l, mid, ql, qr, op);
	if (qr > mid) ret += query(rc, mid + 1, r, ql, qr, op);
	return ret;
}

int sz, type, n, cnt, a[_];
map <int, int> tmp;
vector <int> v[_];
ll ans;

int main() {
	/*黛拉可玛莉·岗德森布莱德，一亿年一遇美少女。*/
	cin >> n;
	sz = n * 2;
	rep(i, 1, n) {
		scanf("%d", & a[i]);
		if (!tmp[a[i]]) tmp[a[i]] = ++ cnt;
		a[i] = tmp[a[i]], v[a[i]].push_back(i);
	}
	rep(x, 1, cnt) {
		int len = v[x].size();
		ll res = 0;
		modify(1, 0, sz, n - v[x][0] + 1, n, 1);
		rep(i, 0, len - 1) {
			int val = (i * 2 + 2 - v[x][i]), nxt;
			if (i == len - 1) nxt = n;
			else nxt = v[x][i + 1] - 1;
			nxt = i * 2 + 2 - nxt;
			ll s1 = query(1, 0, sz, 0, nxt + n - 2, 1),
			   s2 = query(1, 0, sz, nxt + n - 1, val + n - 1, 1),
			   s3 = query(1, 0, sz, nxt + n - 1, val + n - 1, 2);
			res += s1 * (val - nxt + 1) + s2 * (val + n) - s3;
			modify(1, 0, sz, nxt + n, val + n, 1);  
		}// x -> si = 2 * ocr_x - i, sr > sl
		ans += res;
		rep(i, 0, len - 1) {
			int val = (i * 2 + 2 - v[x][i]), nxt;
			if (i == len - 1) nxt = n;
			else nxt = v[x][i + 1] - 1;
			nxt = i * 2 + 2 - nxt;
			modify(1, 0, sz, nxt + n, val + n, -1);  
		}
		modify(1, 0, sz, n - v[x][0] + 1, n, -1);
	}
	cout << ans;
	return 0;
}
/*3
43 24 37*/
```
