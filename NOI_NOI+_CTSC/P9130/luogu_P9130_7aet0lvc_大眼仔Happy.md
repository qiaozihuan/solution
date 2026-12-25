[题目传送门](https://www.luogu.com.cn/problem/P9130)

不会 DS 的我被教育了。

---

对于两个区间合并，前面的区间溢出的干草显然会影响后面，而后面不会影响前面。

所以我们设 $f([l,r],x)$ 表示前面溢出了 $x$ 份干草给 $[l,r]$ 这个区间所得到的答案。分讨一下：

- $x$ 份干草给 $[l,mid]$ 用完了，递归左区间。注意这里加右区间的贡献的时候不是 `t[rc].ans` 而是 `t[k].ans-t[lc].ans`，因为 `ans` 中算的是 $x=0$ 的情况。
- $x$ 份干草有些用到了右区间，说明左区间每天都能吃，这个部分可以 $O(1)$ 计算，然后递归右区间。

上述说明求解 $f$ 每次只会往单侧递归，故一个 pushup 的时间复杂度是 $O(\log n)$ 的。

综上所述，对于每个区间，我们需要维护以下几个东西：

1. 区间的答案。
2. 有多少天可以吃到。
3. 溢出了多少份干草。

所以总时间复杂度是 $O(n\log^2 n)$，自带一个动态开点的大常数。

注意等差数列那里多取模。

~~还别说格式化了代码之后是好看了一点。~~

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
#define ll long long
const ll mod = 1e9 + 7, inv2 = 5e8 + 4;
ll inline read() {
	ll num = 0, f = 1;
	char ch = getchar();
	while(ch < '0' || ch > '9') {
		if(ch == '-')f = -1;
		ch = getchar();
	}
	while(ch >= '0' && ch <= '9') {
		num = (num << 3) + (num << 1) + (ch ^ 48);
		ch = getchar();
	}
	return num * f;
}
int q, rt, tot;
struct node {
	int ls, rs;
	ll cnt, out, ans;
} t[N * 46];
#define lc t[k].ls
#define rc t[k].rs
#define mid (l + r >> 1ll)
ll sum(ll L, ll R) {
	return (L + R) % mod * ((R - L + 1) % mod) % mod * inv2 % mod;
}
ll f(int k, ll l, ll r, ll x) {
	if(!x)return t[k].ans;
	if(l == r)return l % mod;
	if(x + t[lc].cnt <= mid - l + 1)return (f(lc, l, mid, x) + t[k].ans - t[lc].ans + mod) % mod;
	else return (sum(l, mid) + f(rc, mid + 1, r, x - (mid - l + 1 - t[lc].cnt) + t[lc].out)) % mod;
}
void pushup(int k, ll l, ll r) {
	t[k].cnt = t[lc].cnt + min(t[lc].out + t[rc].cnt, r - mid);
	t[k].out = t[rc].out + max(t[lc].out + t[rc].cnt - (r - mid), 0ll);
	t[k].ans = (t[lc].ans + f(rc, mid + 1, r, t[lc].out)) % mod;
}
void upd(int &k, ll l, ll r, ll q, ll v) {
	if(!k)k = ++tot;
	if(l == r) {
		if(!v)t[k].cnt = t[k].out = t[k].ans = 0;
		else t[k].cnt = 1, t[k].out = v - 1, t[k].ans = l % mod;
		return;
	}
	if(q <= mid)upd(lc, l, mid, q, v);
	else upd(rc, mid + 1, r, q, v);
	pushup(k, l, r);
}
int main() {
#ifdef file
	freopen("P9130.in", "r", stdin);
	freopen("P9130.out", "w", stdout);
#endif
	q = read();
	while(q--) {
		ll x = read(), y = read();
		upd(rt, 1, 2e14, x, y);
		printf("%lld\n", t[rt].ans);
	}
	return 0;
}
```
