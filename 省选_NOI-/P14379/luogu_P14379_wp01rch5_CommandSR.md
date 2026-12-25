## 题意

[link](https://www.luogu.com.cn/problem/P14379)

## 题解

考虑转化原条件，区间 $[l,r]$ 合法当且仅当不存在 $l\le k<r$ 使得 $\operatorname{mex}_{i=l}^{k} a_i \ne \operatorname{mex}_{i=k+1}^{r} a_i$。

考虑求补集，补集相当于满足区间内都没有 $1$ 或区间两端都是 $1$ 且中间没有 $2$。

前者显然。

后者考虑若存在 $2$，可以控制一个 $1$ 和所有的 $2$ 放一边，则一边的 mex 为 $2$ 而另一边大于 $2$。

若端点不是 $1$，可以控制不是 $1$ 的一个前缀或后缀分到一边，则一边 mex 为 $1$ 而另一边大于 $1$。

实现方式采用线段树分别维护两种情况。对于情况一维护前缀极长不是 $1$ 的数量，后缀极长不是 $1$ 的数量，不是 $1$ 的子段个数，是否整个区间都不是 $1$ 即可。对于情况二是类似的。

## Code

```cpp
#include <bits/stdc++.h>
//#define int long long
#define ll long long
#define pc putchar
#define db double
#define sz(x) ((int)x.size())
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
#define TM cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB "<<1.0*clock()/CLOCKS_PER_SEC*1000<<"ms\n";
#define FIO ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') { if (ch == '-') f = 0; ch = getchar(); }
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
inline void wr(ll x) {
	if (x < 0) pc('-'), x = -x;
	if (x > 9) wr(x / 10);
	pc(x % 10 + '0');
}
ll all(int x) {
	return 1ll * x * (x-1) / 2;
}
const int N = 1e6 + 5;
struct Node {
	int cl, cr; ll s; bool cov; // 左边满足条件 A 的极长段长度，右边极长长度，满足条件 A 的子串个数，是否整个区间都满足条件 A
	friend Node operator + (Node A, Node B) {
		return {A.cl+(A.cov?B.cl:0), B.cr+(B.cov?A.cr:0), A.s+B.s-all(A.cr)-all(B.cl)+all(A.cr+B.cl), A.cov&&B.cov};
	}
} t1[N<<2], t2[N<<2];
#define lc(x) (x<<1)
#define rc(x) (x<<1|1)
int n, q, a[N];
void Build(int rt, int l, int r) {
	if (l == r) {
		t1[rt] = {a[l]!=1, a[l]!=1, 0, a[l]!=1};
		t2[rt] = {a[l]==1, a[l]==1, 0, a[l]!=2};
		return;
	}
	int mid = (l + r) >> 1;
	Build(lc(rt), l, mid), Build(rc(rt), mid + 1, r);
	t1[rt] = t1[lc(rt)] + t1[rc(rt)], t2[rt] = t2[lc(rt)] + t2[rc(rt)];
}
void Modify(int rt, int l, int r, int p, int x) {
	if (l == r) {
		t1[rt] = {x!=1, x!=1, 0, x!=1};
		t2[rt] = {x==1, x==1, 0, x!=2};
		return;
	}
	int mid = (l + r) >> 1;
	(p <= mid ? Modify(lc(rt), l, mid, p, x) : Modify(rc(rt), mid + 1, r, p, x));
	t1[rt] = t1[lc(rt)] + t1[rc(rt)], t2[rt] = t2[lc(rt)] + t2[rc(rt)];
}
signed main() {
	n = rd(), q = rd();
	F(i, 1, n) a[i] = rd(); 
	Build(1, 1, n);
	F(_, 1, q) {
		int p = rd(), v = rd();
		Modify(1, 1, n, p, v);
		wr(all(n)-t1[1].s-t2[1].s), pc('\n');
	}
	return 0;
}
```
