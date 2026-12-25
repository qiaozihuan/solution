本来以为是 [P5609 [Ynoi2013] 对数据结构的爱
](https://www.luogu.com.cn/problem/P5609) 一样维护分段函数。

注意到这个东西是初始值为 $0$ 的函数，我们使用权值线段树维护之。

观察到我们一个点模拟完左半边的天数会对右半边产生贡献，所以我们可以考虑使用单侧递归线段树。

按照线段树二分的条件，我们需要维护该节点有的吃草的天数 $d$，以及会溢出到右儿子的贡献 $o$，还有按照模板来的左儿子的答案 $v$。

这两段信息的合并是类似线段树维护连续段信息的，只需要判定是否可以连起来就好了。

然后你写一个线段树二分查询左儿子对于右儿子的贡献，如果只能递归左儿子，那么需要知道右儿子从 $0$ 开始的分段函数结果，再结合无法递归的条件容易知道答案是 $v_x - v_{lc}$。递归到右儿子贡献就是一个等差数列。


```cpp
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i = l; i <= r; i ++)
#define per(i, r, l) for (int i = r; i >= l; i --)
#define lc t[x].ls
#define rc t[x].rs
using namespace std;

typedef long long ll;
const int i2 = (1e9 + 8) / 2, mod = 1e9 + 7;

struct seg {
	int ls, rs;
	ll dy, out, ans; 
} t[20000000 + 5]; 
int n, q, cnt;
ll qSum (ll l, ll r) {
	return (r - l + 1) % mod * ((l + r) % mod) % mod * i2 % mod;
}
ll query (int x, ll l, ll r, ll d) {
	if (!d) return t[x].ans;
	if (l == r) return l % mod;
	ll mid = (l + r) >> 1;
	if (d + t[lc].dy <= mid - l + 1)
		return (query(lc, l, mid, d) + (t[x].ans - t[lc].ans + mod) % mod) % mod;
	else return (qSum(l, mid) + query(rc, mid + 1, r, d - (mid - l + 1 - t[lc].dy) + t[lc].out)) % mod;
}
void pushup (int x, ll l, ll mid, ll r) {
	t[x].dy = t[lc].dy + min(t[rc].dy + t[lc].out, r - mid);
	t[x].out = t[rc].out + max(t[lc].out + t[rc].dy - (r - mid), 0ll);
	t[x].ans = (t[lc].ans + query(rc, mid + 1, r, t[lc].out)) % mod;
}
void Insert (int &x, ll l, ll r, ll v, ll k) {
	if (!x) x = ++ cnt;
	if (l == r) {
		if (!k) t[x].dy = t[x].out = t[x].ans = 0;
		else t[x].dy = 1, t[x].ans = l % mod, t[x].out = k - 1;
		return ;
	}
	ll mid = (l + r) >> 1;
	v <= mid ? Insert(lc, l, mid, v, k) : Insert(rc, mid + 1, r, v, k);
	pushup(x, l, mid, r);	
}
int main () {
	int rt = 0;
	cin >> q;
	while (q --) {
		ll x, y;
		scanf("%lld%lld", &x, &y);
		Insert(rt, 1, 2e14, x, y);
		printf("%lld\n", t[rt].ans);	
	}
	return 0;
}
```
