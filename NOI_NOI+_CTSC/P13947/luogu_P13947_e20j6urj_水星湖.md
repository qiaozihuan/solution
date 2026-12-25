注意到最小值 $1$ 左侧的数永远不可能到它的右侧，右侧的数也永远不可能到它的左侧，这显然是可以递归的。考虑分治。递归过程中显然需要记录左右两端可以任意重排的点有多少个。设 $f(l,r,L,R)$ 表示 $p_{l\sim r}$ 的左侧 $L$ 个可以重排，右侧 $R$ 个可以重排，$p_{l\sim r}$ 能形成多少种不同的排列。

如果 $L+R$ 大于 $r-l+1$，那么可以直接返回阶乘。否则考虑这个区间的最小值所在的位置，有两种情况。

- 如果这个最小值不属于左侧或右侧可以重排的范围。那么又得到了两个子问题，可以递归下去。由于重排要求长度要达到 $c$，特判不足 $c$ 个的情况。

- 否则显然最小值只能属于一侧。不妨设最小值属于左侧，那么左侧 $L+c$ 个数都基本上可以任意重排，唯一限制是最小值必须在左侧 $L$ 个数内，所以可以看成先把最小值放到 $l$，然后左侧有 $L+c-1$ 个数可以任意重排，并在最后再将最小值放到前 $L$ 个位置之一，方案数就是 $L\times f(l+1,r,L+c-1,R)$。我们需要支持把最小值放到 $l$ 位置并把 $l$ 上的拿出来放到最小值的位置上这个操作。用线段树维护区间最小值和位置，单点修改即可。

感觉挺好的题。

::::info[code]

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 5e5 + 5, mod = 998244353;
int n, c, a[N], fac[N];
struct SGT {
	#define lc (p << 1)
	#define rc (p << 1 | 1)
	#define mid ((l+r)>>1)
	int mn[N << 2], pos[N << 2];
	void clear(int n) {
		for(int i = 0; i <= (n << 2) + 10; i++) pos[i] = 0, mn[i] = 1e9;
	}
	void upd(int p, int l, int r, int x, int v) {
		if(l == r) {
			mn[p] = v;
			pos[p] = l;
			return;
		}
		if(x <= mid) upd(lc, l, mid, x, v);
		else upd(rc, mid + 1, r, x, v);
		mn[p] = min(mn[lc], mn[rc]);
		pos[p] = mn[p] == mn[lc] ? pos[lc] : pos[rc];
	}
	pair<int, int> qry(int p, int l, int r, int L, int R) {
		if (L > R) return { (int)1e9, 0 }; 
		if(L <= l && r <= R) return {mn[p], pos[p]};
		pair<int, int> res = {1e9, 0};
		if(L <= mid) res = min(res, qry(lc, l, mid, L, R));
		if(R > mid)  res = min(res, qry(rc, mid + 1, r, L, R));
		return res;
	}
} sgt;
int solve(int l, int r, int cl, int cr) {
	if(l > r) return 1;
	if(r - l + 1 < cl + cr) return fac[r - l + 1];
	int pos = sgt.qry(1, 1, n, l, r).second;
	int okl = pos - l + 1 <= cl;
	int okr = r - pos + 1 <= cr;
	if(!okl && !okr) {
		int L = pos - l < c ? fac[cl] : solve(l, pos - 1, cl, c);
		int R = r - pos < c ? fac[cr] : solve(pos + 1, r, c, cr);
		return L * R % mod;
	} else if(okl) {
		sgt.upd(1, 1, n, pos, sgt.qry(1, 1, n, l, l).first);
		return cl * solve(l + 1, r, cl + c - 1, cr) % mod;
	} else if(okr) {
		sgt.upd(1, 1, n, pos, sgt.qry(1, 1, n, r, r).first);
		return cr * solve(l, r - 1, cl, cr + c - 1) % mod;
	}
}
void solve() {
	cin >> n >> c;
	sgt.clear(n);
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 1; i <= n; i++) sgt.upd(1, 1, n, i, a[i]);
	cout << solve(1, n, 0, 0) << '\n';
}
void main() {

	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	fac[0] = 1;
	for(int i = 1; i <= 5e5; i++) fac[i] = fac[i - 1] * i % mod;
	int T; cin >> T;
	while(T--) solve();

}

#undef int

}


int main()
{
	z::main();
	return 0;
}
```

::::
