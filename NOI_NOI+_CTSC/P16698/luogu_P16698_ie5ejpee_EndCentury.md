### 题意转化

对左端点进行扫描线，左端点降序。

维护一个 $l_i$ 数组表示如果以 $(l_i,i]$ 范围内的数为起点，可以使得区间右端点为 $i$。

插入一个区间，相当于把 $l_i\le R,i\ge R$ 的 $l_i$ 设为 $L-1$。然后注意到查询和修改是一样的东西，所以可以写在一起，减小接下来优化的代码量。

对于有多个相同左端点的情况，为了避免算重复，只统计下一个无法统计到的点，也就是 $l_i\le R,R\le i<\text{nxt R}$。

就能得到以下暴力，由于常数小，能有 70 pts。

:::info[Code 70pts]
```
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N=2e5+2;
int n,m,l[N];
struct Seg{int l,r;}a[N];
int main()
{
	cin.tie()->sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++)l[i]=i;
	for(int i=1;i<=m;i++)cin>>a[i].l>>a[i].r;
	sort(a+1,a+m+1,[](Seg x,Seg y){return x.l!=y.l?x.l>y.l:x.r>y.r;});
	ll ans=0;
	for(int i=1;i<=m;i++)
	{
		int nx=(a[i-1].l!=a[i].l)?n:a[i-1].r-1;
		for(int j=a[i].r;j<=nx;j++)
			if(l[j]<=a[i].r)ans++,l[j]=a[i].l-1;
	}
	cout<<ans<<'\n';
	return 0;
}
```
:::
### SegmentTree Beats

修改是形如将区间 $\le x$ 的数改成 $y$，而且就这道题而言 $l_i$ 是不会上升的。那么我们发现这样的操作是可以用 Beats 做的，即花费代价的修改一定使势能下降，每次递归下去必然使得区间不同数个数减小。那么我们在区间内维护 `mn, smn, cnt, mx, set_tag, min_tag` 就足够了。

- 当 $x< \text{mn}$：结束递归。
- 当 $\text{mn}\le x< \text{smn}$：只修改最小值，结束递归。
- 当 $\text{smn}\le x\le \text{mx}$：继续递归但是必然使势能减小。
- 当 $\text{mx}< x$：打上赋值标记，结束递归。

:::info[Code]
```
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 2e5 + 2;
const int INF = 1e9;

int n, m, l[N];
struct Seg
{
	int l, r;
} a[N];

struct Node
{
	int mn, smn, cnt, mx;
	int set_tag;
	int min_tag;
} tr[N << 2];

void pushup(int p)
{
	Node &L = tr[p << 1], &R = tr[p << 1 | 1];
	tr[p].mn = min(L.mn, R.mn);
	tr[p].mx = max(L.mx, R.mx);
	if (L.mn == R.mn)
	{
		tr[p].cnt = L.cnt + R.cnt;
		tr[p].smn = min(L.smn, R.smn);
	}
	else if (L.mn < R.mn)
	{
		tr[p].cnt = L.cnt;
		tr[p].smn = min(L.smn, R.mn);
	}
	else
	{
		tr[p].cnt = R.cnt;
		tr[p].smn = min(L.mn, R.smn);
	}
}

void apply_set(int p, int val, int len)
{
	tr[p].mn = tr[p].mx = val,tr[p].smn = INF,tr[p].cnt = len,tr[p].set_tag = val,tr[p].min_tag = -1;
}

void pushdown(int p, int l, int r)
{
	int mid = (l + r) >> 1;
	int lenL = mid - l + 1, lenR = r - mid;
	if (tr[p].set_tag != -1)
	{
		apply_set(p << 1, tr[p].set_tag, lenL);
		apply_set(p << 1 | 1, tr[p].set_tag, lenR);
		tr[p].set_tag = -1;
	}
	if (tr[p].min_tag != -1)
	{
		int newVal = tr[p].mn;
		int smn = tr[p].smn;
		if (tr[p << 1].mn < smn)
		{
			tr[p << 1].mn = newVal;
			if (tr[p << 1].smn == INF) tr[p << 1].mx = newVal;
			tr[p << 1].min_tag = newVal;
		}
		if (tr[p << 1 | 1].mn < smn)
		{
			tr[p << 1 | 1].mn = newVal;
			if (tr[p << 1 | 1].smn == INF) tr[p << 1 | 1].mx = newVal;
			tr[p << 1 | 1].min_tag = newVal;
		}
		tr[p].min_tag = -1;
	}
}

void build(int p, int l, int r)
{
	tr[p].set_tag = -1;
	tr[p].min_tag = -1;
	if (l == r)
	{
		tr[p].mn = l,tr[p].smn = INF,tr[p].cnt = 1,tr[p].mx = l;
		return;
	}
	int mid = (l + r) >> 1;
	build(p << 1, l, mid);
	build(p << 1 | 1, mid + 1, r);
	pushup(p);
}

int update(int p, int l, int r, int ql, int qr, int R, int newVal)
{
	if (ql > r || qr < l || tr[p].mn > R) return 0;
	if (ql <= l && r <= qr)
	{
		if (tr[p].mx <= R)
		{
			int cnt = r - l + 1;
			apply_set(p, newVal, cnt);
			return cnt;
		}
		if (tr[p].smn > R)
		{
			int cnt = tr[p].cnt;
			tr[p].mn = newVal;
			if (tr[p].smn == INF) tr[p].mx = newVal;
			tr[p].min_tag = newVal;
			return cnt;
		}
	}
	pushdown(p, l, r);
	int mid = (l + r) >> 1;
	int res = 0;
	if (ql <= mid) res += update(p << 1, l, mid, ql, qr, R, newVal);
	if (qr > mid) res += update(p << 1 | 1, mid + 1, r, ql, qr, R, newVal);
	pushup(p);
	return res;
}

int main()
{
	cin.tie()->sync_with_stdio(false);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) l[i] = i;
	for (int i = 1; i <= m; i++) cin >> a[i].l >> a[i].r;
	sort(a + 1, a + m + 1, [](Seg x, Seg y)
	{
		return x.l != y.l ? x.l > y.l : x.r > y.r;
	});

	build(1, 1, n);
	ll ans = 0;
	for (int i = 1; i <= m; i++)
	{
		int nx = (a[i - 1].l != a[i].l) ? n : a[i - 1].r - 1;
		if (a[i].r <= nx)ans += update(1, 1, n, a[i].r, nx, a[i].r, a[i].l - 1);
	}
	cout << ans << '\n';
	return 0;
}
```
:::
