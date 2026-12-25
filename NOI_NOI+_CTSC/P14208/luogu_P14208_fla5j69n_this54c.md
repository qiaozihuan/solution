好题。

本篇题解会附带思考历程和卡常方法。

## Sub 1 & 2

发现数据都很小，于是直接暴力模拟。时间复杂度因判断方法不等。

现在发现后面的点都不是特别支持直接暴力模拟了，思考一下有什么好的判断方法。

## Sub 3

想想对于一个塔顶去考虑点的合法可不可行。发现，如果将折线上所有点都与塔顶连线，可以直观的看出合法区间一定是一段**以塔顶建立极坐标系极角单调且包括塔底**的连续点集合。这里可以对着样例画图理解，题目给图了。于是，我们可以得到几个推论。

- 对于一条折线和一个点，这条折线要么完全合法，要么完全不合法（除了端点），不可能有一半合法一半不合法，因此可以以线段位单位枚举。

- 我们可以直接使用 $atan2$ 函数计算极角，常数复杂度内判断一条线段是否合法。

于是，我们得到了一个 $O(nm)$ 的做法，可以通过此点。

## 正解

发现 $atan2$ 函数根本没法量化，果断放弃。考虑转换主题，我们对于一条线段去考虑哪些塔顶使得这条线段合法。

豁然开朗了！我们将一条线段较上（有点不严谨）的一面定义为正面，那么我们的塔顶与线段上任意一点的连线一定要在正面。于是我们得到，一个塔顶使得线段合法，当且仅当塔顶在线段所在直线的正面方向。

![](https://cdn.luogu.com.cn/upload/image_hosting/xupwl5aq.png)

如图，有两点构成的线段中，只有塔顶在红色区域线段才是合法的（根据题目定义和样例解释，塔顶恰好在直线上也合法）。

那么会发现直线这个东西特别好量化，因为随便拿一个数据结构都能维护。我使用的方法是先将直线转化为 $f(x)=kx+b$ 的表达式，然后合法就等价于 $v>f(u)$。不等式有传递性，因此一段区间的线段都合法等价于 $v>\max f(u)$。于是我们要插入若干直线，求某一点函数最大值，这个东西就是李超树基本操作了。

然后我们发现我们要二分最大可达区间，因此我们要访问某一段区间的李超树，直接上线段树套李超树二分是 $O(n\log ^3 n)$ 的，类似树状数组倍增精细实现可以做到 $O(n\log ^2 n)$，但是既不好写空间也爆了。

对于一堆东西同时二分，又没有强制在线，想一下能不能整体二分。发现整体二分是简单的，空间还是线性，果断开写。

交一发，最后一个点全超时了。阅读官解后发现本意允许双对数时间复杂度通过，需要卡常。

快读快写这些不用多说，本题最重要的一个卡常，把你的递归李超树换成迭代李超树，这样大约能省下一半多的常数，轻松通过。

```cpp
#include <bits/stdc++.h>
#define N 400010
#define M N << 2
#define int long long
#define ls nw << 1
#define rs nw << 1 | 1
#define IOSIZE 100000
#define gc (p1==p2&&(p2=(p1=buf)+fread(buf,1,IOSIZE,stdin),p1==p2)?EOF:*p1++)
#define calc(x, p) k[p] * pos[x] + b[p]
using namespace std;
char buf[IOSIZE], * p1 = buf, * p2 = buf;
inline int rd()
{
	static int x; static unsigned char c; static bool f; x = f = 0;
a:  c = gc, f |= (c == '-'); if (c < '0' || c > '9') goto a;
b:  x = (x << 1) + (x << 3) + (c & 0xf), c = gc; if (c >= '0' && c <= '9') goto b;
	return f ? -x : x;
}
pair<int, int> seg[M];
int k[N], b[N], d[N], Y;
int n, m;
int pos[N << 1], ct;
int u[N], v[N];
int t;
void mdf(int p)
{
	static int nw, l, r; nw = 1, l = 1, r = ct;
lop:
	int mid = (l + r) >> 1;
	if (seg[nw].second != t) { seg[nw] = { p,t }; return; }
	else if (calc(mid, seg[nw].first) < calc(mid, p)) swap(p, seg[nw].first);
	if (l == r) return;
	if (calc(l, seg[nw].first) < calc(l, p)) nw = ls, r = mid;
	else if (calc(r, seg[nw].first) < calc(r, p)) nw = rs, l = mid + 1;
	else return;
	goto lop;
}
int qry(int p)
{
	static int res, nw; res = -1000000000000000000;
	nw = p + ct - 1;
	while (nw)
	{
		if (seg[nw].second == t) res = max(res, calc(p, seg[nw].first));
		nw >>= 1;
	}
	return res;
}
int ansl[N], ansr[N];
int q[N], q1[N], q2[N];
void bs1(int l, int r, int ql, int qr)
{
	if (ql > qr) return;
	if (l == r) { for (int i = ql; i <= qr; i++) ansl[q[i]] = d[l - 1]; return; }
	int cnt1 = 0, cnt2 = 0, p = ql, mid = (l + r) >> 1;
	while (p <= qr && pos[u[q[p]]] <= d[mid]) q1[cnt1++] = q[p++];
	t++;
	mdf(mid);
	for (int i = mid + 1; i <= r; i++)
	{
		mdf(i);
		while (p <= qr && pos[u[q[p]]] <= d[i])
			if (qry(u[q[p]]) <= v[q[p]]) q1[cnt1++] = q[p++];
			else q2[cnt2++] = q[p++];
	}
	while (p <= qr)
		if (qry(u[q[p]]) <= v[q[p]]) q1[cnt1++] = q[p++];
		else q2[cnt2++] = q[p++];
	for (int i = 0; i < cnt1; i++) q[ql + i] = q1[i];
	for (int i = 0; i < cnt2; i++) q[ql + cnt1 + i] = q2[i];
	bs1(l, mid, ql, ql + cnt1 - 1);
	bs1(mid + 1, r, ql + cnt1, qr);
}
void bs2(int l, int r, int ql, int qr)
{
	if (ql > qr) return;
	if (l == r) { for (int i = ql; i <= qr; i++) ansr[q[i]] = d[l]; return; }
	int cnt1 = 0, cnt2 = 0, p = ql, mid = (l + r) >> 1;
	while (p <= qr && pos[u[q[p]]] >= d[mid]) q1[cnt1++] = q[p++];
	t++;
	mdf(mid + 1);
	for (int i = mid; i >= l; i--)
	{
		mdf(i);
		while (p <= qr && pos[u[q[p]]] >= d[i - 1])
			if (qry(u[q[p]]) <= v[q[p]]) q1[cnt1++] = q[p++];
			else q2[cnt2++] = q[p++];
	}
	while (p <= qr)
		if (qry(u[q[p]]) <= v[q[p]]) q1[cnt1++] = q[p++];
		else q2[cnt2++] = q[p++];
	for (int i = 0; i < cnt1; i++) q[ql + i] = q1[i];
	for (int i = 0; i < cnt2; i++) q[ql + cnt1 + i] = q2[i];
	bs2(mid + 1, r, ql, ql + cnt1 - 1);
	bs2(l, mid, ql + cnt1, qr);
}
inline int cmp1(int x, int y) { return u[x] < u[y]; }
inline int cmp2(int x, int y) { return u[x] > u[y]; }
signed main()
{
	n = rd(), m = rd();
	for (int i = 1; i <= n; i++) d[i] = rd(), k[i] = rd(), b[i] = Y - k[i] * d[i - 1], Y += d[i] * k[i], d[i] += d[i - 1];
	for (int i = 1; i <= m; i++) u[i] = rd(), v[i] = rd(), pos[i] = u[i];
	sort(pos + 1, pos + 1 + m), ct = unique(pos + 1, pos + 1 + m) - pos - 1;
	for (int i = 1; i <= m; i++) u[i] = lower_bound(pos + 1, pos + 1 + ct, u[i]) - pos, q[i] = i;
	int p = ct;
	ct = 1;
	while (ct < p) ct <<= 1;
	for (int i = p + 1; i <= ct; i++) pos[i] = pos[i - 1] + 1;
	sort(q + 1, q + 1 + m, cmp1);
	bs1(1, n, 1, m);
	sort(q + 1, q + 1 + m, cmp2);
	bs2(1, n, 1, m);
	for (int i = 1; i <= m; i++) fprintf(stdout, "%d %d\n", ansl[i], ansr[i]);
	return 0;
}
```
