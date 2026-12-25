题外话：本题应该是 Ynoi 中最小清新的题之一，思维难度和代码实现难度都较低，并且几乎不卡常（但仍可能需要快读），只需要基础数据结构。

本题的核心思想是描述操作 3 查询的结果。

操作 3 查到的就是最近一次覆盖到该点的操作 2 的值，当然这个可能受到操作 1 影响。而查询中数组原本所有元素都为 $0$，因此若查询 $[l,r]$ 这些操作，$i$ 位置上一次被覆盖的时间 $<l$，就会加上 $0$，不影响答案。

形式化地，设 $x_i$ 表示第 $i$ 次操作 3 查询到的结果来自哪一次操作 2，$w_i$ 表示第 $i$ 次操作（必须是操作 2）所赋的值，则查询 $[l,r]$ 区间的答案可以表示为 $\sum\limits_{i=l}^r[\mathrm{op}_i=3][x_i\ge l]w_{x_i}$。又因为显然 $i>x_i$，而这个式子中已经限制了 $x_i\ge l$，所以即使没有 $\sum\limits_{\color{Blue}i=l}$ 的限制条件，也能自动满足 $i>l$。式子可以改写为 $\sum\limits_{i=\color{Red}1}^r[\mathrm{op}_i=3][x_i\ge l]w_{x_i}$。

至此已经可以看出，这是一道二合一的题目。做法分为两部分：
- 先用一颗区间赋值、单点查询的线段树（操作 1 对应单点查询 + 单点赋值，操作 2 对应区间赋值，操作 3 对应单点查询）处理所有操作，求出所有操作 3 的 $x_i$。
- 然后做 $l\le x_i\land i\le r$ 且每个点 $i$ 带权 $w_{x_i}$ 的二维数点。具体地，忽略操作 1 和 2，将询问离线，按照 $r$ 从小到大做扫描线，用单点加、区间查的树状数组在所有操作 3 的 $x_i$ 位置加上 $w_{x_i}$，查询 $[l,r]$ 的和即可。

如果视 $n,m,q$ 同阶，总时间复杂度为 $O(n\log n)$。

下面给出码风良好、封装明确的实现。

:::success[代码 1]
[提交记录](https://www.luogu.com.cn/record/263243099)，总用时 4.82s，~~似乎接近本题最劣解了~~。

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep1(i,x,y) for (int i = (x);i <= (y);i++)
using namespace std;
uint8_t buf[1<<23], *p1, *p2;
#define gc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,1<<23,stdin)),*p1++)
int read() {
	int k = 0, f = 1, c = gc();
	for (; !isdigit(c); c = gc()) if (c == '-') f = -1;
	for (; isdigit(c); c = gc()) k = k * 10 + (c ^ 48);
	return k * f;
}
const int N = 1e6 + 10;
int n,m,q;
int ans[N];
struct oper
{
	int op;
	int x;
	int y;
	int z;
} a[N];
struct query
{
	int l;
	int r;
} b[N];
vector<int> v[N];
struct fenwick
{
	int c[N];
	fenwick() { memset(c,0,sizeof c); }
	void modify(int k,int v)
	{
		if (k == 0)
			return;
		for (;k < N;k += (k & (-k)))
			c[k] += v;
	}
	int query(int k)
	{
		if (k == 0)
			return 0;
		int ans = 0;
		for (;k > 0;k &= (k - 1))
			ans += c[k];
		return ans;
	}
} bit;
#define ls (p << 1)
#define rs (p << 1 | 1)
#define mid ((l + r) >> 1)
struct segtree
{
	int t[N << 2],lazy[N << 2];
	segtree()
	{
		memset(t,0,sizeof t);
		memset(lazy,0,sizeof lazy);
	}
	void push_down(int p)
	{
		if (lazy[p])
		{
			t[ls] = lazy[ls] = t[rs] = lazy[rs] = lazy[p];
			lazy[p] = 0;
		}
	}
	void modify(int p,int l,int r,int ql,int qr,int v)
	{
		if (ql <= l && r <= qr)
		{
			t[p] = lazy[p] = v;
			return;
		}
		push_down(p);
		if (ql <= mid)
			modify(ls,l,mid,ql,qr,v);
		if (qr > mid)
			modify(rs,mid + 1,r,ql,qr,v);
	}
	int query(int p,int l,int r,int k)
	{
		if (l == r)
			return t[p];
		push_down(p);
		if (k <= mid)
			return query(ls,l,mid,k);
		else
			return query(rs,mid + 1,r,k);
	}
} t;
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    n = read();
    m = read();
    q = read();
    rep1(i,1,m)
    {
    	a[i].op = read();
    	a[i].x = read();
    	if (a[i].op == 1)
    	{
    		a[i].y = read();
    		int tmp = t.query(1,1,n,a[i].x);
			t.modify(1,1,n,a[i].x,a[i].x,t.query(1,1,n,a[i].y));
			t.modify(1,1,n,a[i].y,a[i].y,tmp);
		}
    	else if (a[i].op == 2)
    	{
    		a[i].y = read();
    		a[i].z = read();
    		t.modify(1,1,n,a[i].x,a[i].y,i);
		}
		else
			a[i].y = t.query(1,1,n,a[i].x);
	}
	rep1(i,1,q)
	{
		b[i].l = read();
		b[i].r = read();
		v[b[i].r].push_back(i);
	}
	rep1(i,1,m)
	{
		if (a[i].op == 3)
			bit.modify(a[i].y,a[a[i].y].z);
		for (auto x : v[i])
			ans[x] = bit.query(b[x].r) - bit.query(b[x].l - 1);
	}
	rep1(i,1,q)
		cout << ans[i] << '\n';
}
```
:::

以及一份略微卡常的实现。

:::success[代码 2]
卡常之后可以到 [3.10s](https://www.luogu.com.cn/record/297514834)。

```cpp
#include <bits/stdc++.h>
#define int long long
#define rep1(i,x,y) for (int i = (x);i <= (y);i++)
#define rep2(i,x,y) for (int i = (x);i >= (y);i--)
using namespace std;
uint8_t buf[1<<23], *p1, *p2;
#define gc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,1<<23,stdin)),*p1++)
int read() {
	int k = 0, f = 1, c = gc();
	for (; !isdigit(c); c = gc()) if (c == '-') f = -1;
	for (; isdigit(c); c = gc()) k = k * 10 + (c ^ 48);
	return k * f;
}
int stk[20];
int top;
void print(int x)
{
	if (x == 0)
	{
		putchar('0');
		return;
	}
	top = 0;
	while (x)
	{
		stk[++top] = x % 10;
		x /= 10;
	}
	rep2(i,top,1)
		putchar(stk[i] + '0');
}
const int N = 1e6 + 10;
int n,m,q;
int ans[N];
struct oper
{
	int op;
	int x;
	int y;
	int z;
} a[N];
struct xxx
{
	int l;
	int r;
	int id;
	bool operator<(const xxx& xx) const { return r < xx.r; }
} qu[N];
int c[N];
void modify(int k,int v)
{
	if (k == 0)
		return;
	for (;k < N;k += (k & (-k)))
		c[k] += v;
}
int query(int k)
{
	if (k == 0)
		return 0;
	int ans = 0;
	for (;k > 0;k &= (k - 1))
		ans += c[k];
	return ans;
}
#define ls (p << 1)
#define rs (p << 1 | 1)
int t[N << 2],lazy[N << 2];
int ql,qr,v,k;
void modify2(int p,int l,int r)
{
	if (ql <= l && r <= qr)
	{
		t[p] = lazy[p] = v;
		return;
	}
	if (lazy[p])
	{
		t[ls] = lazy[ls] = t[rs] = lazy[rs] = lazy[p];
		lazy[p] = 0;
	}
	int mid = (l + r) >> 1;
	if (ql <= mid)
		modify2(ls,l,mid);
	if (qr > mid)
		modify2(rs,mid + 1,r);
}
void Modify2(int _ql,int _qr,int _v)
{
	ql = _ql;
	qr = _qr;
	v = _v;
	modify2(1,1,n);
}
int query2(int p,int l,int r)
{
	if (l == r)
		return t[p];
	if (lazy[p])
	{
		t[ls] = lazy[ls] = t[rs] = lazy[rs] = lazy[p];
		lazy[p] = 0;
	}
	int mid = (l + r) >> 1;
	if (k <= mid)
		return query2(ls,l,mid);
	else
		return query2(rs,mid + 1,r);
}
int Query2(int _k)
{
	k = _k;
	return query2(1,1,n);
}
signed main()
{
    n = read();
    m = read();
    q = read();
    rep1(i,1,m)
    {
    	a[i].op = read();
    	a[i].x = read();
    	if (a[i].op == 1)
    	{
    		a[i].y = read();
    		int tmp = Query2(a[i].x);
			Modify2(a[i].x,a[i].x,Query2(a[i].y));
			Modify2(a[i].y,a[i].y,tmp);
		}
    	else if (a[i].op == 2)
    	{
    		a[i].y = read();
    		a[i].z = read();
    		Modify2(a[i].x,a[i].y,i);
		}
		else
			a[i].y = Query2(a[i].x);
	}
	rep1(i,1,q)
	{
		qu[i].l = read();
		qu[i].r = read();
		qu[i].id = i;
	}
	sort(qu + 1,qu + q + 1);
	{
	    int i = 1;
	    int lst = 0;
	    while (i <= q)
	    {
	    	int r = qu[i].r;
	        rep1(k,lst + 1,r)
	            if (a[k].op == 3)
	                modify(a[k].y,a[a[k].y].z);
	        int j = i;
	        for (;j <= q && qu[j].r == r;j++)
	            ans[qu[j].id] = query(r) - query(qu[j].l - 1);
	        lst = r;
	        i = j;
	    }
	}
	rep1(i,1,q)
	{
		print(ans[i]);
		putchar('\n');
	}
}
```
:::
