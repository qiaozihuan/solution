### 题意

维护一个不可重集合的序列 $a$，长度为 $n$。支持以下两种操作：
1. 给定 $l,r,x$，对于每个 $l\le i\le r$，将 $x$ 并入 $a_i$。
2. 给定 $l,r$，设 $S$ 把每个 $l\le i\le r$ 的 $a_i$ 并在一起的集合，输出 $S$ 中所有元素的和。

### 做法

#### 如何转化问题

发现任意两个值是独立的，考虑把每个值贡献到答案上。

设当前该值 $v$ 的连续区间为 $[L_0=0,R_0=0],[L_1,R_1],[L_2,R_2],\cdots,[L_x,R_x]$，其中 $[0,0]$ 是为方便计算用的。如果一个区间 $[L,R]$ 包含 $v$，把贡献摊到最左边的区间 $a$，即当且仅当 $\exist a\in[1,x],L\in [R_{x-1}+1,R_x]\And R\in [L_x,n]\And L\le R$。发现这是个二维数点问题，矩形加的时候不用管 $L\le R$，因为加了不会有任何影响。问题变成矩形加，单点查。差分变成[单点加，矩形查](https://www.luogu.com.cn/problem/P4390)，CDQ 分治即可。 

#### 维护连续区间

使用 $100000$ 个 `set` 存每个值连续段。插入一个区间时，先删除被这个区间包含的所有区间。如果和其它区间有交集，必然是往左边或者右边延申的，删除那个区间同时修改插入区间的左右端点。最后插入该区间。

注意插入、删除时还有考虑右边区间对应的“矩形”的变化。

讲的不是很好，细节很多，见 `ins` 函数吧。还有注意题目没有保证 $x\le n$，在这里调了好久。

### code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
using pii = pair<int,int>;
#define x first
#define y second
#define mkp make_pair
const int N = 1e5 + 10;
struct qq{int q, a, x, y;}qu[N*20];int cur;
set<pii>r[N];
int n, ans[N], is[N], c[N];
void ad(int x1, int x2, int y1, int y2, int d)
{
	qu[++cur] = {0,d,x2+1,y2+1}, qu[++cur] = {0,d,x1,y1};
	qu[++cur] = {0,-d,x2+1,y1}, qu[++cur] = {0,-d,x1,y2+1};
}
void upd(pii x, set<pii>&r, int d)
{
	auto it = prev(r.lower_bound(x));
	ad(1+it->y,x.y,x.x,n,d);
}
void del(pii x, set<pii>&r, int d)
{
	auto it = r.upper_bound(x);
	if(it!=r.end()) upd(*it,r,-d);
	upd(x,r,-d), r.erase(x), it = r.upper_bound(x);
	if(it!=r.end()) upd(*it,r,d);
}
void ins(pii x, set<pii>&r, int d)
{
	pii z = mkp(x.x,0);
	for(;;)
	{
		auto it = r.upper_bound(z);
		if(it==r.end()||it->y>x.y) break;
		del(*it,r,d);
	}
	auto it = r.upper_bound(z);
	if(it!=r.end()&&x.x>=it->x&&x.y<=it->y) return;
	it = prev(r.upper_bound(z));
	if(it->y>=x.y) return;//被完全包含
	if(it->y>=x.x) x.x = it -> x, del(*it,r,d);
	it = r.upper_bound(z);
	if(it!=r.end()&&it->x<=x.y) x.y = it -> y, del(*it,r,d);
	it = r.upper_bound(z);
	if(it!=r.end()) upd(*it,r,-d);
	r.insert(x), upd(x,r,d);
	it = r.upper_bound(x);
	if(it!=r.end()) upd(*it,r,d);
}

inline void add(int a, int x){for(;a<=n;a+=(a&-a))c[a]+=x;}
inline int ask(int a){int b=0;for(;a;a-=(a&-a))b+=c[a];return b;}
void cdq(int l, int r)
{
	if(l==r) return;
	int mid = l + r >> 1, i, j;
	cdq(l,mid), cdq(mid+1,r);
	sort(&qu[l],&qu[mid]+1,[](qq a,qq b){return a.x<b.x;});
	sort(&qu[mid+1],&qu[r]+1,[](qq a,qq b){return a.x<b.x;});
	for(i=l,j=mid+1;j<=r;j++)
	{
		while(i<=mid&&qu[i].x<=qu[j].x)
		{
			if(qu[i].q==0) add(qu[i].y,qu[i].a);
			i++;
		}
		if(qu[j].q) ans[qu[j].q] += ask(qu[j].y);
	}
	for(j=l;j<i;j++) if(qu[j].q==0) add(qu[j].y,-qu[j].a);
}

signed main()
{
	int m, i;
	scanf("%*s%lld%lld", &n, &m);
	for(i=1;i<=100000;i++) r[i].insert(mkp(0,0));
	for(i=1;i<=m;i++)
	{
		int op, l, r, x;
		scanf("%lld%lld%lld", &op, &l, &r);
		if(op==1) scanf("%lld", &x), ins(mkp(l,r),::r[x],x);
		else is[i] = 1, qu[++cur] = {i,0,l,r};
	}
	cdq(1,cur);
	for(i=1;i<=m;i++) if(is[i]) printf("%lld\n", ans[i]);
	return 0;
}
```
