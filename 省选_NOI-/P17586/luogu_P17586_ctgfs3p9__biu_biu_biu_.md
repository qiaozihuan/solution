考虑先从 $l=1,r=n$ 入手。

很好发现你一次 $f(i,1,n)$ 完成的任务一定是一个连续的区间，假设你退出游戏一定是因为左端点 $<1$，则你一定恰好向左走 $i$ 次，即左端点扩大了 $i$ 次，则会经过了 $i$ 个 $a=0$ 的点。

假设第 $i$ 个 $a=0$ 的点为 $x$，这是你完成任务的右端点，你这次完成的范围是 $[1,x]$，则你这次一共完成了 $ans_x=x-1+1=x$ 个任务。

注意到你会从 $[l,r]$ 内每个点作为端点都走一次，那么你每个点 $x$ 的位置显然是不同的，具体而言，每一个 $a=0$ 的点 $i$ 会贡献一次，即 $i$ 的代价。

然后从右端点退出同理，一共完成了 $ans_x=n-x+1$，则 $\sum\limits_{1\le i\le n}f(i,1,n)=\sum\limits_{1\le i\le n} ans_i=\sum\limits_{a_i=0} i+\sum\limits_{a_i=1} n-i+1$。

考虑推到区间 $[l,r]$ 的情况，区间 $[l,r]$ 中 $a=0$ 的点从 $<1$ 退出变成了从 $<l$ 退出，贡献减少了 $l-1$，$a=1$ 从 $>n$ 退出变成了 $>r$ 退出，贡献减少了 $n-r$，则贡献为 $\sum\limits_{l\le i\le r} ans_i-(l-1)\sum\limits_{l\le i\le r}[a_i=0]-(n-r)\sum\limits_{l\le i\le r}[a_i=1]$。

然后修改就简单了，使用线段树记录区间内 $0$ 的下标和以及区间 $0$ 的个数，相当于把原本 $ans_x=x$ 的贡献改为 $ans_x=n-x+1$，贡献拆开成 $n+1$ 和 $x$ 即可。

出题人比较良心，不加 IOS 和卡常可过。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ls p<<1
#define rs p<<1|1
#define mid (l+r>>1)
const int N = 1e6 + 5;
typedef long long ll;
int n, q, a[N], cnt[N << 2], tag[N << 2];
ll sum[N << 2];
struct node {
	ll first, second;
};
inline void pushup(int p) {
	sum[p] = 1ll * sum[ls] + 1ll * sum[rs];
	cnt[p] = 1ll * cnt[ls] + 1ll * cnt[rs];
}
inline void build(int p, int l, int r) {
	if (l == r) {
		if (a[l] == 0) sum[p] = 1ll * l, cnt[p] = 1ll;
		else sum[p] = 1ll * n - 1ll * l + 1ll;
		return ;
	}
	build(ls, l, mid);
	build(rs, mid + 1, r);
	pushup(p);
}
inline void upd(int p, int l, int r) {
	sum[p] = 1ll * (1ll * r - 1ll * l + 1ll) * (1ll * n + 1ll) - 1ll * sum[p];
	cnt[p] = 1ll * r - 1ll * l + 1ll * 1 - 1ll * cnt[p];
	tag[p] ^= 1;
}
inline void pushdown(int p, int l, int r) {
	if(tag[p]) {
		tag[p] = 0;
		upd(ls, l, mid);
		upd(rs, mid + 1, r);
	}
}
inline void update(int p, int l, int r, int ql, int qr) {
	if (ql <= l && r <= qr) {
		upd(p, l, r);
		return ;
	}
	pushdown(p, l, r);
	if (ql <= mid) update(ls, l, mid, ql, qr);
	if (mid < qr) update(rs, mid + 1, r, ql, qr);
	pushup(p);
}
inline node query(int p, int l, int r, int ql, int qr) {
	if(ql <= l && r <= qr) {
		return {sum[p], cnt[p]};
	}
	pushdown(p, l, r);
	node ans = {0, 0}, ans1 = {0, 0};
	if(ql <= mid) ans = query(ls, l, mid, ql, qr);
	if(mid < qr) ans1 = query(rs, mid + 1, r, ql, qr);
	return {ans.first + ans1.first, ans.second + ans1.second};
}
signed main() {
	cin >> n >> q;
	for (int i = 1; i <= n; i++) cin >> a[i];
	build(1, 1, n);
	while (q--) {
		int op, l, r;
		cin >> op >> l >> r;
		if (op == 1) update(1, 1, n, l, r);
		else {
			node ans = query(1, 1, n, l, r);
			cout << ans.first - 1ll * (l - 1) * ans.second - 1ll * (n - r) * (1ll * r - 1ll * l + 1ll * 1 - 1ll * ans.second) << '\n';
		}
	}
}
```
:::
