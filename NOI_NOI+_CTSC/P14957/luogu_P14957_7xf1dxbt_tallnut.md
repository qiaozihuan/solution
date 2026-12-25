关于高维偏序/数点，以下是一些常见的疑惑：
- 偏序和数点有何区别？
- **有人说 CDQ 分治作用是“降维”。这东西很玄学啊，怎么解释**？
- 一定要树状数组吗？类似地，一定要 CDQ 分治吗？

本题解尝试解答这些问题。参考了许多网上优秀资料，以及获得了一些大佬的帮助，一并表示感谢！

### Part 0. 前置知识

树状数组：一种支持对序列进行单点加、区间查的数据结构。由于这个较为基础，并且不是此知识点重点，大家可以自行阅读[模板题题解](https://www.luogu.com.cn/problem/solution/P3374)以及 [OI-Wiki 对应页面](https://oi-wiki.org/ds/fenwick/)。

---

CDQ 分治：是一种思想而非算法。在偏序问题中，应用的显然是它统计点对问题的版本。

按照正常的分治三部曲，设当前统计 $[l,r]$ 中的点对，令 $\mathrm{mid}=\frac{l+r}{2}$，则：
- 先递归处理 $[l,\mathrm{mid}]$ 和 $(\mathrm{mid},r]$。于是所有在同一半边的点对都被统计到了。
- 再统计跨越两个区间的点对数即可。

不难发现这样计数可以不重不漏。

在多维偏序问题中，“统计跨越两个区间的点对数”这个操作可以快速解决。下文将会详细说明。

### Part 1. 偏序/数点的简单介绍

$n$ 维偏序**通常**指以下问题：

> 给你 $m$ 件物品，每件物品有 $n$ 个属性（分别称为 $a_i,b_i,\dots$）。求有多少个 $1\le i,j\le m,i\neq j$ 满足 $i$ 的每个属性均不大于 $j$，即 $a_i\le a_j,b_i\le b_j,\dots$

而 $n$ 维数点的含义更清晰：

> 给你 $m$ 件固定物品，每件物品有 $n$ 个属性（分别称为 $a_i,b_i,\dots$）。此外给你 $q$ 个查询物品，对每个查询物品求出有多少个固定物品满足每一属性都不大于查询物品。

当然这里的小于等于换成大于、大于等于之类也是一样的，是偏序关系即可。

回到开头的问题：

> 偏序和数点有何区别？

通过以上对比不难看出：**在通常的偏序中每个物品同时有固定点和查询点的功能，而在数点中固定点和查询点严格分离。两者本质上没有区别**。

对于数点问题，只需要将 $m$ 个固定物品和 $q$ 个查询物品合起来视为 $m+q$ 件物品，最后输出答案只输出那些查询的答案，就将其转化为了偏序问题。下文将两者统称为偏序。

我们不妨认为 $a_i,b_i,\dots$ 的值域也是 $\Theta(n)$ 的，因为显然可以离散化。

### Part 2. 解决二/三/四维偏序

### 二维偏序

对每个物品以 $a$ 为关键字排序。然后直接从前往后扫，扫过的数天然地满足它们的 $a$ 小于等于当前扫到的 $a$。那只需要再解决 $b$ 这一维，相当于维护一个可重集，每次向里面加入元素，以及查询集合内有多少个数 $\le v$。值域树状数组即可满足要求。

### 三维偏序

先对 $a$ 排序。应用 CDQ 分治，显然重点在于处理跨越中点的点对。然而由于跨越了中点，并且已经按照 $a$ 排序过，所以左边的点 $i$ 和右边的点 $j$ 一定天然满足 $a_j\ge a_{\mathrm{mid}}\ge a_i$。于是我们可以直接不管这一维了。

剩下的就是一个二维偏序。具体地，因为点对 $(i,j)$ 要满足 $b_i\le b_j$ 且 $c_i\le c_j$，可以直接对两半分别按照 $b$ 排序，在双指针移动维护在左半边的 $i$ 和右半边的 $j$，在移动过程中把 $c$ 值插入树状数组中即可。

### 四维偏序

CDQ 分治是可以嵌套的。

前面三维偏序里提过做完第一次 CDQ 分治就变成二维偏序了。四维偏序也一样，用排序 + CDQ 分治消除第一维的影响，并对每个元素打上标记表示它属于左半边还是右半边，变为三维偏序，内层再套一个 CDQ 分治解决三维偏序即可。

在本题中需要注意一点细节，在 $x_2,y_2$ 这维要取相反数，因为根据题面中的定义，这两维需要满足的偏序关系是与 Part 1 相反的。

---

我们已经有了此题的解法，但这还没看到问题本质。

### Part 3. 关于“降维”的解释

本文重点。

首先对下文“动态”“静态”做一个说明：动态就是需要支持动态维护（修改）的偏序，静态就是普通的偏序。显然洛谷上各个模板题都是静态的偏序。

**动态 $n$ 维偏序问题相当于静态 $n+1$ 维偏序问题**。因为把时间维考虑进去，发现在动态偏序中，不仅需要本来的 $n$ 维有偏序关系，还得满足时间的偏序关系，即需要一件物品比另一件更早出现（序列中顺序更靠前）。

> 排序、树状数组、CDQ 分治的作用分别是什么？

**树状数组解决动态一维问题**。

这个最容易理解，每次在当前位置 $+1$，并且查询有多少个数 $\le v$，这就是单点修、区间查，树状数组的经典应用之一。

---

**对某一维排序是将静态的 $n$ 维问题转化为动态的 $n-1$ 维问题**。可以发现这并没有真正意义上降维，只是将一个信息维度转化为时间维（即物品的先后顺序），方便后续处理。

例如二维偏序中：对所有物品按照第一维 $a$ 排序，我们从前往后扫时，当前点的 $a$ 这一维的限制条件天然满足了。但是还需要处理 $b$ 这一维，我们需要支持每次把当前 $b$ 打进去，以及查询此前有多少个数小于等于当前的 $b$。这就是一个动态的一维问题，用树状数组解决。

---

**CDQ 分治是将动态的 $n$ 维问题转化为静态的 $n$ 维问题**。这是真正的降维，准确地讲是降了时间维。

这是 [OI-Wiki](https://oi-wiki.org/misc/cdq-divide/#%E5%B0%86%E5%8A%A8%E6%80%81%E9%97%AE%E9%A2%98%E8%BD%AC%E5%8C%96%E4%B8%BA%E9%9D%99%E6%80%81%E9%97%AE%E9%A2%98) 的解释：

> 它适用于一些「需要支持做 xxx 修改然后做 xxx 询问」的数据结构题。该类题目有两个特点：
> - 如果把询问离线，所有操作会按照时间自然地排成一个序列。
> - 每一个修改均与之后的询问操作息息相关。而这样的「修改 - 询问」关系一共会有 $O(n^2)$ 对。
>  
> 我们可以使用 CDQ 分治对于这个操作序列进行分治，处理修改和询问之间的关系。
> 
> 与处理点对关系的 CDQ 分治类似，假设正在分治的序列是 $(l,r)$，我们先递归地处理 $(l,mid)$ 和 $(mid,r)$ 之间的修改 - 询问关系，再处理所有 $l \leq i \leq mid$，$mid+1 \leq j \leq r$ 的修改 - 询问关系，其中 $i$ 是一个修改，$j$ 是一个询问。

但是这个解释有点抽象，下面我会具体到这道题做一个更容易理解的说明。

以三维偏序为例。开头的排序操作已经将其转为了动态的二维偏序，可是这还不够，我们需要静态的二维偏序才方便做。

CDQ 分治的核心点在于只处理跨过中点的点对，其余的都会在递归中处理。由于点对跨过中点，直接就满足了时间先后关系，于是时间这一维被消灭了，双指针即可。不断递归的过程中，每次都可以通过同样的方式减掉时间维。

---

这些讨论也便解答了开头第二问。

### Part 4. 能否不用树状数组/CDQ 分治？

可以。

树状数组的功能是解决动态一维问题，而这个功能也可用 CDQ 分治实现。因此，你的确可以不用树状数组，无论多少维只用 CDQ 分治。

而我们也可以不用 CDQ 分治，直接上树套树、KDT 之类数据结构强行维护多维的修改与查询，虽然码量较大并且复杂度较劣。

那么为什么三维偏序的最广为人知、标准的解法是 BIT + CDQ 分治呢？因为这种做法码量不大，并且跑的很快，因为树状数组跑不满，常数小于 CDQ 分治。

### Part 5. 时间复杂度分析

在二维偏序中，排序、离散化、树状数组的复杂度均为 $\Theta(m\log m)$，总复杂度就是 $\Theta(m\log m)$。

那么对于 $n$ 维偏序，每次用排序 + CDQ 分治一共带来一个 $\log$ 的时间复杂度，消去一维，转化为 $n-1$ 维偏序。所以复杂度为 $\Theta(m\log^{n-1}m)$。

### Part 6. 代码

下面给出一个~~结构清晰、码风良好~~、有详细注释的实现。总用时 11.16s，最大点 6.73s，可以看出跑得有点慢。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define rep1(i,a,b) for (int i = a;i <= b;i++)
using namespace std;
const int N = 8e5 + 10;
int n,m;
struct item
{
	int a;
	int b;
	int c;
	int d;
	//在原序列中编号 
	int id;
	//是否是查询点，type=1表示查询点 
	bool type;
	//CDQ 过程中记录属于左半边还是右半边，flag=1表示右半边 
	bool flag;
} a[N];
int tmp[N],ans[N];
//树状数组
struct fenwick
{
	int c[N];
	fenwick() { memset(c,0,sizeof c); }
	void modify(int k,int v)
	{
		for (;k <= n + m;k += (k & (-k)))
			c[k] += v;
	}
	int query(int k)
	{
		int ans = 0;
		for (;k > 0;k &= (k - 1))
			ans += c[k];
		return ans;
	}
} bit;
//三维偏序
bool cmp3d(const item& x,const item& y)
{
	if (x.c == y.c)
		return x.d < y.d;
	return x.c < y.c;
}
//CDQ 分治，闭区间 [l,r] 
void cdq3d(int l,int r)
{
	//若只有一个数则不可能形成点对 
	if (l >= r)
		return;
	int mid = (l + r) >> 1;
	cdq3d(l,mid);
	cdq3d(mid + 1,r);
	stable_sort(a + l,a + mid + 1,cmp3d);
	stable_sort(a + mid + 1,a + r + 1,cmp3d);
	int i = l;
	rep1(j,mid + 1,r)
	{
		for (;i <= mid && a[i].c <= a[j].c;i++)
			//左边的非查询点才能产生贡献 
			if (!a[i].flag && !a[i].type)
				bit.modify(a[i].d,1);
		if (a[j].flag && a[j].type)
			ans[a[j].id] += bit.query(a[j].d);
	}
	//撤销之前的操作，清空树状数组
	rep1(j,l,i - 1)
		if (!a[j].flag && !a[j].type)
			bit.modify(a[j].d,-1);
}
//四维偏序
bool cmp4d(const item& x,const item& y)
{
	if (x.b == y.b)
	{
		if (x.c == y.c)
			return x.d < y.d;
		return x.c < y.c;
	}
	return x.b < y.b;
}
void cdq4d(int l,int r)
{
	if (l >= r)
		return;
	int mid = (l + r) >> 1;
	cdq4d(l,mid);
	cdq4d(mid + 1,r);
	rep1(i,l,mid)
		a[i].flag = false;
	rep1(i,mid + 1,r)
		a[i].flag = true;
	stable_sort(a + l,a + r + 1,cmp4d);
	cdq3d(l,r); 
}
bool cmp(const item& x,const item& y)
{
	if (x.a == y.a)
	{
		if (x.b == y.b)
		{
			if (x.c == y.c)
				return x.d < y.d;
			return x.c < y.c;
		}
		return x.b < y.b;
	}
	return x.a < y.a;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin >> n >> m;
	//x2，y2 需要取反
	rep1(i,1,n)
	{
		cin >> a[i].a >> a[i].b >> a[i].c >> a[i].d;
		a[i].c *= -1;
		a[i].d *= -1;
		tmp[i] = a[i].d;
		a[i].type = 0;
	}
	rep1(i,n + 1,n + m)
	{
		cin >> a[i].a >> a[i].b >> a[i].c >> a[i].d;
		a[i].c *= -1;
		a[i].d *= -1;
		tmp[i] = a[i].d;
		a[i].type = 1;
		a[i].id = i - n;
	}
	//y2 离散化 
	sort(tmp + 1,tmp + n + m + 1);
	int len = unique(tmp + 1,tmp + n + m + 1) - tmp - 1;
	rep1(i,1,n + m)
		a[i].d = lower_bound(tmp + 1,tmp + len + 1,a[i].d) - tmp;
	stable_sort(a + 1,a + n + m + 1,cmp);
	cdq4d(1,n + m);
	rep1(i,1,m)
		cout << ans[i] << '\n';
}
```
:::

另外还有一份经过略微卡常的代码，总用时 4.66s，最大点 2.83s。

:::warning[提醒]{open}
如果是初学者的话你没必要知道这个，阅读上面的代码就够了。
:::
:::info[主要卡常点]
- 上面的代码中在 `cdq3d` 里面再用了 `stable_sort`，没必要，因为两半已经有序了，直接归并即可。
- `cdq4d` 中我们可以直接把有用的部分拉出来，存在临时数组中处理。可以剪去不少无用内容。
:::
:::success[卡常过的代码]
```cpp
#include <bits/stdc++.h>
#define rep1(i,a,b) for (int i = a;i <= b;i++)
using namespace std;
const int N = 8e5 + 10;
uint8_t buf[1<<23], *p1, *p2;
#define gc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,1<<23,stdin)),*p1++)
int read() {
	int k = 0, f = 1, c = gc();
	for (; !isdigit(c); c = gc()) if (c == '-') f = -1;
	for (; isdigit(c); c = gc()) k = k * 10 + (c ^ 48);
	return k * f;
}
int n,m,cnt;
struct item
{
	int a;
	int b;
	int c;
	int d;
	int id;
	bool type;
} a[N],tmp[N];
int lsh[N],ans[N],c[N];
void modify(int k,int v)
{
	for (;k <= n + m;k += (k & (-k)))
		c[k] += v;
}
int query(int k)
{
	int ans = 0;
	for (;k > 0;k &= (k - 1))
		ans += c[k];
	return ans;
}
bool cmp3d(const item& x,const item& y)
{
	if (x.c == y.c)
		return x.d < y.d;
	return x.c < y.c;
}
void cdq3d(int l,int r)
{
	if (l >= r)
		return;
	int mid = (l + r) >> 1;
	cdq3d(l,mid);
	cdq3d(mid + 1,r);
	int i = l;
	rep1(j,mid + 1,r)
	{
		for (;i <= mid && tmp[i].c <= tmp[j].c;i++)
			if (!tmp[i].type)
				modify(tmp[i].d,1);
		if (tmp[j].type)
			ans[tmp[j].id] += query(tmp[j].d);
	}
	rep1(j,l,i - 1)
		if (!tmp[j].type)
			modify(tmp[j].d,-1);
	inplace_merge(tmp + l,tmp + mid + 1,tmp + r + 1,cmp3d);
}
bool cmp4d(const item& x,const item& y)
{
	if (x.b == y.b)
	{
		if (x.c == y.c)
			return x.d < y.d;
		return x.c < y.c;
	}
	return x.b < y.b;
}
void cdq4d(int l,int r)
{
	if (l >= r)
		return;
	int mid = (l + r) >> 1;
	cdq4d(l,mid);
	cdq4d(mid + 1,r);
	cnt = 0;
	rep1(i,l,mid)
		if (!a[i].type)
			tmp[++cnt] = a[i];
	rep1(i,mid + 1,r)
		if (a[i].type)
			tmp[++cnt] = a[i];
	stable_sort(tmp + 1,tmp + cnt + 1,cmp4d);
	cdq3d(1,cnt);
}
bool cmp(const item& x,const item& y)
{
	if (x.a == y.a)
	{
		if (x.b == y.b)
		{
			if (x.c == y.c)
				return x.d < y.d;
			return x.c < y.c;
		}
		return x.b < y.b;
	}
	return x.a < y.a;
}
int main()
{
	n = read();
	m = read();
	rep1(i,1,n)
	{
		a[i].a = read();
		a[i].b = read();
		a[i].c = read() * -1;
		lsh[i] = a[i].d = read() * -1;
		a[i].type = 0;
	}
	rep1(i,n + 1,n + m)
	{
		a[i].a = read();
		a[i].b = read();
		a[i].c = read() * -1;
		lsh[i] = a[i].d = read() * -1;
		a[i].type = 1;
		a[i].id = i - n;
	}
	sort(lsh + 1,lsh + n + m + 1);
	int len = unique(lsh + 1,lsh + n + m + 1) - lsh - 1;
	rep1(i,1,n + m)
		a[i].d = lower_bound(lsh + 1,lsh + len + 1,a[i].d) - lsh;
	stable_sort(a + 1,a + n + m + 1,cmp);
	cdq4d(1,n + m);
	rep1(i,1,m)
		printf("%d\n",ans[i]);
}
```
:::
