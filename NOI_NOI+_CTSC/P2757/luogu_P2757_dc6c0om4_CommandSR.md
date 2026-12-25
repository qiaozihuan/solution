## 题意

[link](https://www.luogu.com.cn/problem/P2757)

## 题解

首先问是否存在长度大于等于 $3$ 的等差子序列相当于问是否存在长度等于 $3$ 的等差子序列。

设三个数为 $a-d$，$a$，$a+d$。从左到右枚举每一个 $a_i$ 作为 $a$。建一颗权值线段树，$a$ 能作为答案当且仅当 $a-d$ 和 $a+d$ 在它两侧分别出现过。

因为给定的是一个排列，所以一个数在 $[1,i]$ 没有出现，就在 $[i+1, n]$ 一定出现，所以边枚举 $a_i$ 边更新权值线段树，如果存在 $d$ 满足 $a_i-d$ 和 $a_i+d$ 在权值线段树上的出现状态不同，就是有解。这是一个存在性问题，只要判断最大的 $d$ 即可。

问题转化为求两个区间是否相同，线段树维护区间哈希值即可。

还剩一些边界性问题，可以看代码。

## Code
```cpp
#include <bits/stdc++.h>
#define int long long
#define ll long long
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') {if (ch == '-') f = 0; ch = getchar();}
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 5e5 + 5;
const int base = 31, mod = 1e9 + 7;
int pw[N], n, a[N];
namespace SGT {
#define lc(x) (x<<1)
#define rc(x) (x<<1|1)
	struct Node {
		int zh, fh, len;
	} seg[N<<2];
	void Pushup(int rt) {
		seg[rt].zh = (seg[lc(rt)].zh * pw[seg[rc(rt)].len] % mod + seg[rc(rt)].zh) % mod;
		seg[rt].fh = (seg[rc(rt)].fh * pw[seg[lc(rt)].len] % mod + seg[lc(rt)].fh) % mod;
	}
	void Build(int rt, int l, int r) {
		seg[rt].len = r - l + 1, seg[rt].zh = seg[rt].fh = 0;
		if (l == r) return;
		int mid = (l + r) >> 1;
		Build(lc(rt), l, mid), Build(rc(rt), mid + 1, r);
	}
	void Modify(int p, int rt, int l, int r) {
		if (l == r) {seg[rt].zh = seg[rt].fh = 1; return;}
		int mid = (l + r) >> 1;
		if (p <= mid) Modify(p, lc(rt), l, mid);
		else Modify(p, rc(rt), mid + 1, r);
		Pushup(rt);
	}
	int Qz(int L, int R, int rt, int l, int r) {
		if (l >= L && r <= R) return seg[rt].zh;
		int mid = (l + r) >> 1;
		if (L <= mid && R > mid) return (Qz(L, R, lc(rt), l, mid) * pw[min(R, r) - mid] % mod + Qz(L, R, rc(rt), mid + 1, r)) % mod;
		if (L <= mid) return Qz(L, R, lc(rt), l, mid);
		return Qz(L, R, rc(rt), mid + 1, r);
	}
	int Qf(int L, int R, int rt, int l, int r) {
		if (l >= L && r <= R) return seg[rt].fh;
		int mid = (l + r) >> 1;
		if (L <= mid && R > mid) return (Qf(L, R, rc(rt), mid + 1, r) * pw[mid - max(L, l) + 1] % mod + Qf(L, R, lc(rt), l, mid)) % mod;
		if (L <= mid) return Qf(L, R, lc(rt), l, mid);
		return Qf(L, R, rc(rt), mid + 1, r);
	}
}
using namespace SGT;
void RUF() {
	n = rd();
	Build(1, 1, n);
	F(i, 1, n) a[i] = rd();
	bool flag = 0;
	F(i, 2, n-1) { // 前后要有东西
		Modify(a[i-1], 1, 1, n);
		if (a[i] == 1 || a[i] == n) continue; // 一定无解
		int cln = min(a[i]-1, n-a[i]); // 最长长度，最大 d
		if (Qz(a[i]-cln, a[i]-1, 1, 1, n) != Qf(a[i]+1, a[i]+cln, 1, 1, n)) {
			flag = 1;
			break;
		}
	}
	cout << (flag ? "Y\n" : "N\n");
}
signed main() {
	pw[0] = 1; F(i, 1, N-5) pw[i] = pw[i-1] * base % mod;
	int T = rd(); while (T--) RUF();
	return 0;
}
```
