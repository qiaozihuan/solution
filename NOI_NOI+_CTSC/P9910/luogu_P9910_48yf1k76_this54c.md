~~被同学骗来写这题，简单是简单，结果因为数据过水调吐了。~~

拿到这题第一件事先解决不带修的情况。一个很显然的贪心是，一个人出电梯后，前面出去的人按照出电梯顺序回来，即回来的人在现在的序列满足出电梯时间升序。感性证明一下为什么这个是对的。

首先，序列前面的人无论如何改变都没法改变后面的人出电梯时需要让他的人。所以我们让回来的人改变顺序的影响是单向的，即我们不用考虑回来的人顺序会不会对后面的人产生贡献。既然不会对后面的人产生贡献，那只有他们之间能产生贡献了，所以直接贪心排一遍序，这样回来的人出去的时候一定会直接在序列首位，不需要任何人让他，一定最优。

然后不难发现我们这样搞了以后可以把人分为两类，即出去时自身就在首位和不在首位的人。然后你就会发现了，如果我们求出题目给的逆排列，这些人就是逆排列的作为其前缀最大值的位置，我们暂且将这些人形成的子序列其称为 $L$。并且这个东西他非常好算贡献，不在 $L$ 上的人会在**在他前面出去**且**在 $L$ 上**且**编号比他大**的人出去时，前者会为了让后者出去一次。而在 $L$ 上的人会在他出去时让**在他后面出去**且**不在 $L$ 上**且**编号比他小**的人让一下他而出去。

因为我们能把每个人对于这个序列的贡献表示出来了，那么我们直接维护这个东西就能做了。考虑是否在 $L$ 这个东西很显然分两部分做就行了，而另外两个条件结合都是二维偏序，上树套树，于是你会得到一个简洁的五十行代码。

```cpp
#include <bits/stdc++.h>
#define N 100010
#define int long long
#define M N << 9
using namespace std;
int a[N], b[N];
int n, ans, x, q;
bool f[N];
int nxt[N];
stack<int> stk;
int sum[M], ls[M], rs[M], cnt, rot1[N], rot2[N];
void modify(int& nw, const int& l, const int& r, const int& p, const int& v)
{
	if (!nw) nw = ++cnt;
	sum[nw] += v;
	if (l == r) return;
	int mid = (l + r) >> 1;
	if (p <= mid) modify(ls[nw], l, mid, p, v);
	else modify(rs[nw], mid + 1, r, p, v);
}
int query(const int& nw, const int& l, const int& r, const int& pl, const int& pr)
{
	if (pl <= l && r <= pr) return sum[nw];
	int mid = (l + r) >> 1, res = 0;
	if (pl <= mid) res += query(ls[nw], l, mid, pl, pr);
	if (mid < pr) res += query(rs[nw], mid + 1, r, pl, pr);
	return res;
}
signed main()
{
	cin >> n >> q, ans = n;
	for (int i = 1; i <= n; i++) cin >> a[i], b[a[i]] = i;
	int val = 0;
	for (int i = 1; i <= n; i++)
		if (b[i] > val)
			val = b[i], f[i] = 1;
	for (int i = 1; i <= n; i++)
		if (f[i]) for (int p = i; p <= n; p += p & -p) modify(rot1[p], 1, n, b[i], 1);
		else for (int p = i; p; p -= p & -p) ans += query(rot1[p], 1, n, b[i], n), modify(rot2[p], 1, n, b[i], 1);
	cout << ans << ' ';
	while (q--)
	{
		cin >> x, x = a[x], ans--;
		if (f[x]) for (int p = x; p <= n; p += p & -p) modify(rot1[p], 1, n, b[x], -1), ans -= query(rot2[p], 1, n, 1, b[x]);
		else for (int p = x; p; p -= p & -p) ans -= query(rot1[p], 1, n, b[x], n), modify(rot2[p], 1, n, b[x], -1);
		cout << ans << ' ';
	}
	return 0;
}
```

唉先别急着走，这个代码会错两个点。这就是我说这题数据水的原因，这么明显的错误竟然只会错两个点。我们删点是可能会影响 $L$ 形态的，但如果删了一个 $L$ 的点直接旋转把他在 $L$ 上的前驱后继连起来就会发生一个尴尬的事情。如果删掉的这个数后面还存在一个数比它小但是比它在 $L$ 上的前驱大，那么这个数在删掉后是可以存在于 $L$ 上的。

这个东西怎么看都不像是能维护的，但是树套树本身的时间复杂度给予了我们巨大的时间复杂度容错。我们不难发现 $L$ 的形成过程就是每次找比当前数大的最早下一个位置，所以我们删除一个点后直接用它的前驱暴力这样模拟向后走把路上的点全部加入到 $L$ 中直到我们跳到了删掉数的后继。然后你就会发现每个点最多被加入 $L$ 一次，然后最多被删掉一次，所以如果我们暴力找的次数是均摊线性的。

现在思考一下如何向后找。将一个一直向后的过程换成二分是不错的选择，于是我们想想如何把这个东西弄得具有单调性。然后你就会发现我们直接求当前点到目标点中的最大值是否大于目标点的值，而区间最值单点修可以用线段树维护，于是二分套一个线段树，时间复杂度与树套树同阶（我太懒了所以没写在线段树上二分，如果您是神犇那您可以试试）。

至于 $L$ 上找前驱后继直接上双向链表就行了，很简单。

于是所有问题都转化为了我们可以直接用数据结构维护的模型，然后你就得到这题一百多行的石（为什么叫做石呢，因为一定要记住这题数据很水，千万不要写错小细节只错一个点然后条崩溃了）。

```cpp
#include <bits/stdc++.h>
#define N 100010
#define int long long
#define M N << 9
using namespace std;
int a[N], b[N];
int n, ans, x, q;
bool f[N], del[N];
int sum[M], ls[M], rs[M], cnt, rot1[N], rot2[N];
void modify(int& nw, const int& l, const int& r, const int& p, const int& v)
{
	if (!nw) nw = ++cnt;
	sum[nw] += v;
	if (l == r) return;
	int mid = (l + r) >> 1;
	if (p <= mid) modify(ls[nw], l, mid, p, v);
	else modify(rs[nw], mid + 1, r, p, v);
}
int query(const int& nw, const int& l, const int& r, const int& pl, const int& pr)
{
	if (pl <= l && r <= pr) return sum[nw];
	int mid = (l + r) >> 1, res = 0;
	if (pl <= mid) res += query(ls[nw], l, mid, pl, pr);
	if (mid < pr) res += query(rs[nw], mid + 1, r, pl, pr);
	return res;
}
int mx[N << 2];
inline void upda(const int& nw) { mx[nw] = max(mx[nw << 1], mx[nw << 1 | 1]); }
void build(int nw, const int& l, const int& r)
{
	if (l == r) return (void)(mx[nw] = b[l]);
	int mid = (l + r) >> 1;
	build(nw << 1, l, mid);
	build(nw << 1 | 1, mid + 1, r);
	upda(nw);
}
void mdf(int nw, const int& l, const int& r, const int& p)
{
	if (l == r) return (void)(mx[nw] = 0);
	int mid = (l + r) >> 1;
	if (p <= mid) mdf(nw << 1, l, mid, p);
	else mdf(nw << 1 | 1, mid + 1, r, p);
	upda(nw);
}
int qry(int nw, const int& l, const int& r, const int& pl, const int& pr)
{
	if (pl <= l && r <= pr) return mx[nw];
	int mid = (l + r) >> 1, res = 0;
	if (pl <= mid) res = max(res, qry(nw << 1, l, mid, pl, pr));
	if (mid < pr) res = max(res, qry(nw << 1 | 1, mid + 1, r, pl, pr));
	return res;
}
int qnxt(const int& p)
{
	if (qry(1, 1, n, p, n) <= b[p]) return n + 1;
	int l = p + 1, r = n, ans = -1;
	while (l <= r)
	{
		int mid = (l + r) >> 1;
		if (qry(1, 1, n, p, mid) > b[p]) ans = mid, r = mid - 1;
		else l = mid + 1;
	}
	assert(ans != -1);
	return ans;
}
int pre[N], nxt[N];
signed main()
{
	cin >> n >> q, ans = n;
	for (int i = 1; i <= n; i++) cin >> a[i], b[a[i]] = i;
	int val = 0, nw = 0, nt;
	for (int i = 1; i <= n; i++)
		if (b[i] > val)
			val = b[i], f[i] = 1, pre[i] = nw, nxt[nw] = i, nw = i;
	nxt[nw] = n + 1, pre[n + 1] = nw;
	for (int i = 1; i <= n; i++)
		if (f[i]) for (int p = i; p <= n; p += p & -p) modify(rot1[p], 1, n, b[i], 1);
		else for (int p = i; p; p -= p & -p) ans += query(rot1[p], 1, n, b[i], n), modify(rot2[p], 1, n, b[i], 1);
	cout << ans << ' ';
	build(1, 1, n);
	while (q--)
	{
		cin >> x, x = a[x], ans--;
		mdf(1, 1, n, x);
		if (f[x])
		{
			for (int p = x; p <= n; p += p & -p) modify(rot1[p], 1, n, b[x], -1), ans -= query(rot2[p], 1, n, 1, b[x]);
			nw = pre[x];
			nxt[nw] = nxt[x];
			pre[nxt[x]] = nw;
			while ((nt = qnxt(nw)) != nxt[x])
			{
				assert(!del[nt]);
				for (int p = nt; p; p -= p & -p) ans -= query(rot1[p], 1, n, b[nt], n), modify(rot2[p], 1, n, b[nt], -1);
				for (int p = nt; p <= n; p += p & -p) ans += query(rot2[p], 1, n, 1, b[nt]), modify(rot1[p], 1, n, b[nt], 1);
				pre[nt] = nw, nxt[nt] = nxt[x];
				nxt[nw] = nt, pre[nxt[x]] = nt;
				f[nt] = 1;
				nw = nt;
			}
		}
		else for (int p = x; p; p -= p & -p) ans -= query(rot1[p], 1, n, b[x], n), modify(rot2[p], 1, n, b[x], -1);
		cout << ans << ' ', del[x] = 1;
	}
	return 0;
}
```
