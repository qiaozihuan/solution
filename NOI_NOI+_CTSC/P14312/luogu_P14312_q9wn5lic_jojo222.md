## 0. 简介
K-D Tree 也就是 K 维树，可以处理 $K$ 维空间的信息。

同样用来处理 $K$ 维空间的算法还有 cdq 分治和树套树，不过 K-D Tree 能做到在线和较小的空间。这也是模版题强制在线和 32.00MB 的原因。

K-D Tree 和线段树有些类似。它建树时总是把点集分成尽可能均匀的两半，但没法动态维护平衡；修改和查询时也采用分治的做法。

可惜的是，线段树只能维护一维数据。

下面的代码都以 [P14312](https://www.luogu.com.cn/problem/P14312) 为例。
## 1. 建树
从 OI Wiki 上偷一张图：

![](https://oi-wiki.org/ds/images/kdt1.jpg)

约定“坐标”表示一个点在某一维上的坐标。

每次分出一维，选择一个点当做子树根节点（设坐标为 $x$），其余点坐标小于 $x$ 的放左子树，大于 $x$ 的放右子树。图中红线分 x 坐标，蓝线分 y 坐标，线上的点是子树根节点，线的两边是左右子树。

为了让树平衡，选的 $x$ 是坐标的中位数。

为什么要轮流选择维度？其实是让一个空间能拆成更少的子空间。考虑一种极端的情况，比如说二维空间，只分 x 坐标。由于大空间中有些 y 坐标不符合要求，因此会一直递归，子区间数会直接退化到 $O(n)$。
### 实现
传进去一个数组 $a$ 和区间 $[l,r]$，代表要把下标是 $a_l,\cdots,a_r$ 的节点建成一棵 K-D Tree。

有个函数叫做 `nth_element(first, kth, last, [less])`，用来求出第 $k$ 大，时间复杂度 $O(n)$。  
具体来说，调用它后的数组满足：
- `*kth` 和调用 `sort(first, last, [less])` 后的 `*kth` 一致。
- 在 `kth` 左边的值比 `*kth` 小。
- 在 `kth` 右边的值比 `*kth` 大。

可以在求中位数时使用它，还能把左右子树分成连续的区间。
### node
```cpp
struct node
{
	int l, r, sz;
	ll p[3], mn[3], mx[3], v, s, lz;
	// l、r：左右儿子 sz：子树大小
	// p：坐标 mn、mx：空间左右端点 v：权值 s：权值和 lz：懒标记
} t[150005];
```
### pushup
```cpp
void pushup(int p)
{
	t[p].s = t[t[p].l].s + t[t[p].r].s + t[p].v;
	t[p].sz = t[t[p].l].sz + t[t[p].r].sz + 1;
	for(int i = 0; i < 3; i++)
		t[p].mn[i] = min(t[p].p[i], min(t[t[p].l].mn[i], t[t[p].r].mn[i])),
		t[p].mx[i] = max(t[p].p[i], max(t[t[p].l].mx[i], t[t[p].r].mx[i]));
}
```
### build
```cpp
int build(int l, int r, int K) // 建 a_[l,r] 的 K-D Tree，返回根节点
{
	int m = (l + r) >> 1;
	nth_element(a + l, a + m, a + r + 1, [K](int x, int y) { return t[x].p[K] < t[y].p[K]; });
	K = (K + 1) % k;
	if(l < m) t[a[m]].l = build(l, m-1, K);
	if(r > m) t[a[m]].r = build(m+1, r, K);
	pushup(a[m]);
	return a[m];
}
```
### 时间复杂度
一共 $O(\log n)$ 层，找中位数每层 $O(n)$，因此建树时间复杂度是 $O(n\log n)$。
## 2. 插入
如果直接插入，那么树可能会不平衡。
### 二进制分组
听上去很高级，其实也很简单，就是把整个 K-D Tree 拆成几个大小为 $2^i$ 的 K-D Tree 来存储。插一个点可以看成模拟进位的过程：$i$ 从 $0$ 开始扫，如果这个位置满了，那么回收子树并放到 $a$ 里面，直到一个空位置，这时候就可以将 $a$ 里面的所有节点合并成一个大 K-D Tree 了。

注意访问时需要操作每个小 K-D Tree。
### append
```cpp
void append(int& p) // 回收子树，并放到 a 的末尾
{
	if(!p) return;
	pushdown(p);
	a[++cnt] = p;
	append(t[p].l);
	append(t[p].r);
	p = 0;
}
```
### ins
```cpp
void ins()
{
	memcpy(t[++n].p, x, sizeof x);
	t[n].v = v, cnt = 1, a[1] = n;
	for(int i = 0; ; i++) // rt[i] 代表大小为 2^i 的 K-D Tree 的根节点
		if(rt[i]) append(rt[i]);
		else { rt[i] = build(1, cnt, 0); break; }
}
```
### 正确性
二进制分组只是将点分散到了多个 K-D Tree 中，没有丢失数据。
### 时间复杂度
重构一个前缀的时间相当于给前缀的每个 K-D Tree 建树的总时间。假设一共插入了 $n$ 个点，那么大小为 $i$ 的子树一共被“建树”了 $O(\frac n{2^i})$ 次，时间复杂度是 $O(\frac n{2^i}\times2^i\log2^i)=O(ni)$，加起来就是 $O(n\log^2n)$。
## 3. 访问
我们先看看线段树是怎么做的。
```cpp
void upd(int p, int l, int r, int tl, int tr, int v)
{
	if(tl <= l && r <= tr)
	{
		t[p] += 1ll * v * (r-l+1), lz[p] += v;
		return;
	}
	pushdown(p, l, r);
	int m = (l + r) >> 1;
	if(tl <= m) upd(ls, l, m, tl, tr, v);
	if(tr > m) upd(rs, m+1, r, tl, tr, v);
	pushup(p);
}
```
这三个 `if` 的含义分别是：
- $[l,r]\in[tl,tr]$；
- $[l,m]\cap[tl,tr]\ne\varnothing$；
- $(m,r]\cap[tl,tr]\ne\varnothing$。

再看 K-D Tree，访问一个空间时：
- 如果完全被包含，则在子树上直接操作；
- 如果没有完全被包含：
  - 子树根节点也存储了单点信息，需要单点操作；
  - 如果儿子的管辖空间和访问空间相交，则继续递归。

可以发现，K-D Tree 和线段树的访问逻辑几乎一样。
### cmp
```cpp
bool cmp(ll* mn, ll* mx) // [mn,mx]∈[x,y]
{
	for(int i = 0; i < 3; i++)
		if(mn[i] < x[i] || mx[i] > y[i])
			return 0;
	return 1;
}
```
### cmp2
```cpp
bool cmp2(ll* mn, ll* mx) // [mn,mx]∩[x,y]≠∅
{
	for(int i = 0; i < 3; i++)
		if(mx[i] < x[i] || mn[i] > y[i])
			return 0;
	return 1;
}
```
### pushdown
```cpp
void pushdown(int p)
{
	if(!t[p].lz) return;
	t[t[p].l].s += t[p].lz * t[t[p].l].sz;
	t[t[p].r].s += t[p].lz * t[t[p].r].sz;
	t[t[p].l].v += t[p].lz, t[t[p].l].lz += t[p].lz;
	t[t[p].r].v += t[p].lz, t[t[p].r].lz += t[p].lz;
	t[p].lz = 0;
}
```
### upd
```cpp
void upd(int p, int v)
{
	if(cmp(t[p].mn, t[p].mx))
	{
		t[p].s += 1ll * v * t[p].sz;
		t[p].v += v, t[p].lz += v;
		return;
	}
	pushdown(p);
	if(cmp(t[p].p, t[p].p)) t[p].v += v;
	if(cmp2(t[t[p].l].mn, t[t[p].l].mx)) upd(t[p].l, v);
	if(cmp2(t[t[p].r].mn, t[t[p].r].mx)) upd(t[p].r, v);
	pushup(p);
}
```
### query
查询同理。
```cpp
ll query(int p)
{
	if(cmp(t[p].mn, t[p].mx)) return t[p].s;
	pushdown(p);
	ll s = 0;
	if(cmp(t[p].p, t[p].p)) s = t[p].v;
	if(cmp2(t[t[p].l].mn, t[t[p].l].mx)) s += query(t[p].l);
	if(cmp2(t[t[p].r].mn, t[t[p].r].mx)) s += query(t[p].r);
	return s;
}
```
### 正确性
显然，不会遗漏任何一个子空间。
### 时间复杂度
我不会证，总之是 $O(n^{1-\frac1k})$ 的。证明可以去看 [OI Wiki](https://oi.wiki/ds/kdt/#%E5%A4%8D%E6%9D%82%E5%BA%A6%E5%88%86%E6%9E%90)。
## 4. 代码
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
int k, m, n, op, cnt, a[150005], rt[20];
ll v, lst, x[3], y[3];
struct node
{
	int l, r, sz;
	ll p[3], mn[3], mx[3], v, s, lz;
	// l、r：左右儿子 sz：子树大小
	// p：坐标 mn、mx：空间左右端点 v：权值 s：权值和 lz：懒标记
} t[150005];
void pushdown(int p)
{
	if(!t[p].lz) return;
	t[t[p].l].s += t[p].lz * t[t[p].l].sz;
	t[t[p].r].s += t[p].lz * t[t[p].r].sz;
	t[t[p].l].v += t[p].lz, t[t[p].l].lz += t[p].lz;
	t[t[p].r].v += t[p].lz, t[t[p].r].lz += t[p].lz;
	t[p].lz = 0;
}
void pushup(int p)
{
	t[p].s = t[t[p].l].s + t[t[p].r].s + t[p].v;
	t[p].sz = t[t[p].l].sz + t[t[p].r].sz + 1;
	for(int i = 0; i < 3; i++)
		t[p].mn[i] = min(t[p].p[i], min(t[t[p].l].mn[i], t[t[p].r].mn[i])),
		t[p].mx[i] = max(t[p].p[i], max(t[t[p].l].mx[i], t[t[p].r].mx[i]));
}
int build(int l, int r, int K) // 建 a_[l,r] 的 K-D Tree，返回根节点
{
	int m = (l + r) >> 1;
	nth_element(a + l, a + m, a + r + 1, [K](int x, int y) { return t[x].p[K] < t[y].p[K]; });
	K = (K + 1) % k;
	if(l < m) t[a[m]].l = build(l, m-1, K);
	if(r > m) t[a[m]].r = build(m+1, r, K);
	pushup(a[m]);
	return a[m];
}
void append(int& p) // 回收子树，并放到 a 的末尾
{
	if(!p) return;
	pushdown(p);
	a[++cnt] = p;
	append(t[p].l);
	append(t[p].r);
	p = 0;
}
void ins()
{
	memcpy(t[++n].p, x, sizeof x);
	t[n].v = v, cnt = 1, a[1] = n;
	for(int i = 0; ; i++) // rt[i] 代表大小为 2^i 的 K-D Tree 的根节点
		if(rt[i]) append(rt[i]);
		else { rt[i] = build(1, cnt, 0); break; }
}
bool cmp(ll* mn, ll* mx) // [mn,mx]∈[x,y]
{
	for(int i = 0; i < 3; i++)
		if(mn[i] < x[i] || mx[i] > y[i])
			return 0;
	return 1;
}
bool cmp2(ll* mn, ll* mx) // [mn,mx]∩[x,y]≠∅
{
	for(int i = 0; i < 3; i++)
		if(mx[i] < x[i] || mn[i] > y[i])
			return 0;
	return 1;
}
void upd(int p, int v)
{
	if(cmp(t[p].mn, t[p].mx))
	{
		t[p].s += 1ll * v * t[p].sz;
		t[p].v += v, t[p].lz += v;
		return;
	}
	pushdown(p);
	if(cmp(t[p].p, t[p].p)) t[p].v += v;
	if(cmp2(t[t[p].l].mn, t[t[p].l].mx)) upd(t[p].l, v);
	if(cmp2(t[t[p].r].mn, t[t[p].r].mx)) upd(t[p].r, v);
	pushup(p);
}
ll query(int p)
{
	if(cmp(t[p].mn, t[p].mx)) return t[p].s;
	pushdown(p);
	ll s = 0;
	if(cmp(t[p].p, t[p].p)) s = t[p].v;
	if(cmp2(t[t[p].l].mn, t[t[p].l].mx)) s += query(t[p].l);
	if(cmp2(t[t[p].r].mn, t[t[p].r].mx)) s += query(t[p].r);
	return s;
}
int main()
{
	memset(t[0].mn, 63, sizeof t[0].mn);
	cin >> k >> m;
	while(m--)
	{
		scanf("%d", &op);
		for(int i = 0; i < k; i++)
			scanf("%lld", &x[i]), x[i] ^= lst;
		if(op == 1) scanf("%lld", &v), v ^= lst, ins();
		else if(op == 2)
		{
			for(int i = 0; i < k; i++)
				scanf("%lld", &y[i]), y[i] ^= lst;
			scanf("%lld", &v), v ^= lst;
			for(int i = 0; i < 20; i++)
				if(rt[i]) upd(rt[i], v);
		}
		else
		{
			for(int i = 0; i < k; i++)
				scanf("%lld", &y[i]), y[i] ^= lst;
			ll s = 0;
			for(int i = 0; i < 20; i++)
				if(rt[i]) s += query(rt[i]);
			printf("%lld\n", lst = s);
		}
	}
	return 0;
}
```
