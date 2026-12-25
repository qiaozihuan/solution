我喜欢 Treap，所以我用 Treap 维护 Spaly。

$fa,ls,rs,dep,val$ 分别表示一个节点的父亲，左儿子，右儿子，深度，权值。

以 $2$ 操作为例，具体细节请自行模拟，这里只说结果。设最小值对应节点为 $x$，则 $2$ 操作的实质为：

- $fa(rs(x))\leftarrow fa(x)$，$ls(fa(x))\leftarrow rs(x)$；
- $rs(x)\leftarrow root$，$fa(root)\leftarrow x$；
- $fa(x)\leftarrow \varnothing$；
- 除去 $x$ 子树以外的所有 $dep$ 加一；
- $dep(x)\leftarrow 1$。

所以说 spaly 的形态可以 $O(1)$ 维护，需要一个区间加的数据结构维护 $dep$。

用一个按权值为 $val(x)$ 排序的 Treap 维护前序遍历序列的 $dep$。

用 $[l,r]$ 表示权值在此区间内的点，不难发现每个子树用这样的区间表示，记作 $l_i,r_i$。

以 $x$ 是 $fa(x)$ 的右儿子为例，容易求出 $l_i=val(fa(x))+1$。在 Treap 上记录每个节点对应（Treap 上）子树的 $dep$ 最小值，即可二分出 $r_i$。

对于插入 $val$ （节点编号 $x$）操作，在 Treap 上找到其的前驱后继 $p,q$。

若 $p$ 存在且 $rs(p)=\varnothing$，则要修改 $fa(x)\leftarrow p,rs(p)\leftarrow x$。

否则将一定有 $q$ 存在且 $ls(q)=\varnothing$，修改 $fa(x)\leftarrow q,ls(q)\leftarrow x$。

复杂度 $O(n\log^2n)$，二分应该可以规避掉（？）。

代码是答辩，`Findroot` 应该可以 $O(1)$ 的。

```cpp
#include <cstdio>
#include <cstring>
#include <ctype.h>
#include <algorithm>
#include <cmath>
#include <set>

char ST;
//#define int long long
#define ll long long
//#define inf 0x3f3f3f3f3f3f3f3f
#define inf 0x3f3f3f3f 
#define pii std::pair <int, int>
#define mkp std::make_pair
#define fi first
#define se second
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define gline debug("now is #%d\n", __LINE__)

int read()
{
	int x = 0, f = 1;
	char c = getchar();
	for(; !isdigit(c); c = getchar()) if(c == '-') f = -1;
	for(;  isdigit(c); c = getchar()) x = (x << 3) + (x << 1) + (c ^ 48);
	return x * f; 
}

void ckmax(int &x, int y) { x = x > y ? x : y; }
void ckmin(int &x, int y) { x = x < y ? x : y; }
#define mod 998244353
//#define mod 1000000007
void plus_(int &x, int y) { x = x + y >= mod ? x + y - mod : x + y; }
void mul_(int &x, int y) { x = 1ll * x * y % mod; }
int ksm(int a, int b)
{
	int res = 1;
	for(; b; b >>= 1, mul_(a, a)) if(b & 1) mul_(res, a);
	return res;
}

unsigned int sd = 114514;
unsigned int rnd()
{
	sd ^= sd << 13;
	sd ^= sd >> 7;
	sd ^= sd << 11;
	return sd;
}

#define N 100010
int n, m;
int fa[N], ls[N], rs[N];
std::set <int> s;

struct Tree
{
	int dep, sz, val, ls, rs, mn;
	int lazy;
	unsigned int key;
	void push(int z) { mn += z, dep += z, lazy += z; }
}tr[N];

#define lson(k) tr[k].ls
#define rson(k) tr[k].rs

int root, idx;
int fid[N];

int newnode(int val, int dep)
{
	tr[++idx].sz = 1;
	tr[idx].val = val;
	fid[val] = idx;
	tr[idx].key = rnd();
	tr[idx].dep = tr[idx].mn = dep;
	return idx;
}

void pushup(int k) 
{ 
	tr[k].mn = std::min({tr[k].dep, tr[lson(k)].mn, tr[rson(k)].mn});
	tr[k].sz = tr[lson(k)].sz + tr[rson(k)].sz + 1; }

void pushdown(int k)
{
	if(tr[k].lazy)
	{
		tr[lson(k)].push(tr[k].lazy);
		tr[rson(k)].push(tr[k].lazy);
		tr[k].lazy = 0;
	}
}

void split(int k, int val, int &x, int &y)
{
	if(!k) { x = y = 0; return; }
	pushdown(k);
	if(tr[k].val <= val)
	{
		x = k;
		split(rson(x), val, rson(x), y);
	}
	else
	{
		y = k;
		split(lson(y), val, x, lson(y));
	}
	pushup(k);
}

int merge(int x, int y)
{
	if(!x || !y)
		return x | y;
	if(tr[x].key <= tr[y].key)
	{
		pushdown(x);
		rson(x) = merge(rson(x), y);
		pushup(x);
		return x;
	}
	else
	{
		pushdown(y);
		lson(y) = merge(x, lson(y));
		pushup(y);
		return y;
	}
}

int t1, t2, t3;

int get_pre(int x)
{
	split(root, x - 1, t1, t2);
	int p = t1;
	while(rson(p))
	{
		pushdown(p);
		p = rson(p);
	}
	root = merge(t1, t2);
	return p;
}

int get_suc(int x)
{
	split(root, x, t1, t2);
	int p = t2;
	while(lson(p))
	{
		pushdown(p);
		p = lson(p);
	}
	root = merge(t1, t2);
	return p;
}

void ins(int x, int t)
{
	split(root, x - 1, t1, t2);
	root = merge(merge(t1, t), t2);
}

int Ins(int val)
{
	s.insert(val);
	if(!root)
	{
		root = newnode(val, 1);
		return 1;
	}
	int p = get_pre(val), q = get_suc(val);
	if(p && !rs[p])
	{
		int x = newnode(val, tr[p].dep + 1);
		rs[p] = x;
		fa[x] = p;
		ins(val, x);
		return tr[x].dep;
	}
	else
	{
		int x = newnode(val, tr[q].dep + 1);
		ls[q] = x;
		fa[x] = q;
		ins(val, x);
		return tr[x].dep;
	}
}

int query(int l, int r)
{
	split(root, r, t1, t3);
	split(t1, l - 1, t1, t2);
	int res = tr[t2].mn;
	root = merge(merge(t1, t2), t3);
	return res;
}

void change(int l, int r, int z)
{
	if(l > r) return;
	split(root, r, t1, t3);
	split(t1, l - 1, t1, t2);
	tr[t2].push(z);
	root = merge(merge(t1, t2), t3);
}

int Findroot()
{
	int l = 1, r = m, res = 1;
	while(l <= r)
	{
		int mid = (l + r) >> 1;
		if(query(1, mid) == 1)
			res = mid, r = mid - 1;
		else
			l = mid + 1;
	}
	return fid[res];
}

int sta[N], top;

void Subchange(int x, int z)
{
	if(!x)
		return;
	if(z == 2)
	{
		tr[root].push(-1);
		return;
	}
	int deep = query(tr[x].val, tr[x].val);
	int L, R;
	if(x == rs[fa[x]])
	{
		int L = tr[fa[x]].val + 1;
		int l = L, r = n;
		R = n;
		while(l <= r)
		{
			int mid = (l + r) >> 1;
			if(query(L, mid) <= deep)
				R = mid, l = mid + 1;
			else
				r = mid - 1;
		}
		change(L, R, z);
	}
	else if(x == ls[fa[x]])
	{
		int R = tr[fa[x]].val - 1;
		int l = 1, r = R;
		L = 1;
		while(l <= r)
		{
			int mid = (l + r) >> 1;
			if(query(mid, R) <= deep)
				L = mid, r = mid - 1;
			else
				l = mid + 1;
		}
		change(L, R, z);
	}
}

int SpalyMin()
{
	int val = *s.begin();
	int x = fid[val];
	int res = query(val, val);
	int rt = Findroot();
	if(rt == x)
		return res;
	int rsx = rs[x];
	ls[fa[x]] = rs[x];
	fa[rs[x]] = fa[x];
	Subchange(rsx, -1);
	split(root, val, t1, t2);
	tr[t1].dep = tr[t1].mn = 1;
	root = merge(t1, t2);
	fa[rt] = x;
	rs[x] = rt;
	fa[x] = 0;
	Subchange(rt, 1);
	return res;
}

int SpalyMax()
{
	int val = *(--s.end());
	int x = fid[val];
	int res = query(val, val);
	int rt = Findroot();
	if(rt == x)
		return res;
	int lsx = ls[x];
	rs[fa[x]] = ls[x];
	fa[ls[x]] = fa[x];
	Subchange(lsx, -1);
	split(root, val - 1, t1, t2);
	tr[t2].dep = tr[t2].mn = 1;
	root = merge(t1, t2);
	fa[rt] = x;
	ls[x] = rt;
	fa[x] = 0;
	Subchange(rt, 1);
	return res;
}

int DelMin()
{
	int val = *s.begin();
	s.erase(val);
	int x = fid[val];
	int res = query(val, val);
	int rt = Findroot();
	int rsx = rs[x];
	if(fa[x])
		ls[fa[x]] = rs[x];
	fa[rs[x]] = fa[x];
	split(root, val, t1, t2);
	root = t2;
	if(x == rt)
		Subchange(rsx, 2); 
	else
		Subchange(rsx, -1);
	return res;
}

int DelMax()
{
	int val = *(--s.end());
	s.erase(val);
	int x = fid[val];
	int res = query(val, val);
	int rt = Findroot();
	int lsx = ls[x];
	if(fa[x])
		rs[fa[x]] = ls[x];
	fa[ls[x]] = fa[x];
	split(root, val - 1, t1, t2);
	root = t1;
	if(x == rt)
		Subchange(lsx, 2);
	else
		Subchange(lsx, -1);
	return res;
}

struct Lish
{
	int sta[N], top;
	void ins(int x) { sta[++top] = x; }
	void build()
	{
		std::sort(sta + 1, sta + 1 + top);
//		top = std::unique(sta + 1, sta + 1 + top) - sta - 1;
	}
	int query(int x) { return std::lower_bound(sta + 1, sta + 1 + top, x) - sta; }
}X;

int op_[N], x_[N];

char ED;
signed main()
{
	tr[0].mn = 0x3f3f3f3f;
	n = read();
	for(int i = 1; i <= n; i++)
	{
		op_[i] = read();
		if(op_[i] == 1)
			X.ins(x_[i] = read());
	}
	X.build();
	m = X.top; 
	for(int _ = 1, op, t = -114514; _ <= n; _++)
	{
		op = op_[_];
		if(op == 1)
			t = Ins(X.query(x_[_]));
		else if(op == 2)
			t = SpalyMin();
		else if(op == 3)
			t = SpalyMax();
		else if(op == 4)
			t = DelMin();
		else if(op == 5)
			t = DelMax();
		printf("%d\n", t);
	}
	return 0;
}
```
