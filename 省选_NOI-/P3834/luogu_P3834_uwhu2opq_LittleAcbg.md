这个题除了主席树（可持久化线段树），还可以使用**整体二分**。下面我将在这篇文章中介绍整体二分。

请注意，整体二分是离线算法，不能处理强制在线的问题。

## 二分答案

**这一章节并不是讲二分答案算法的，所以即使你会二分答案也请看完。**

整体二分的基础是二分答案。考虑如下问题：

> 给定整数序列 $a_1,a_2,\dots,a_n$，求其中第 $k$ 小的元素。

尽管这是一个十分简单的问题，但我们依然可以对其进行大炮打蚊子。抛开简单的 `sort` 和 `nth_element` 方法不谈，我们考虑对这个问题进行二分答案。

众所周知，想进行二分答案，我们必须将这个问题转化为一个最优化问题。于是我们把题意写成这样：

> 求一个最小的整数 $x$，使得序列中 $\le x$ 的数的数量 $\ge k$。

可以证明求出的 $x$ 就是序列的第 $k$ 小元素。

然后，就有了一份简单的二分答案代码：

```cpp
bool OK(int x) // 判断是否满足 <=x 的数的数量 >=k 
{
	int cnt = 0;
	for (int i = 1; i <= n; ++i)
		if (a[i] <= x) ++cnt; // 统计数量 
	return cnt >= k; // 判断合法性 
}
void binarySearch(int low, int high) // high,low 为上下界 
{
	while (low < high)
	{
		int mid = (low + high) >> 1; // 取出 mid
		if (OK(mid)) high = mid; // 保留合法解 
		else low = mid + 1; // 去除不合法 x 
	}
	return low; // 此时 low == high，输出即可 
}
```

对二分答案算法就不做过多解释了，大家可以自行上网查询，相关资料还是很多的。

我们考虑将这份代码写成递归形式：

```cpp
void binarySearch(int low, int high)
{
	if (low == high) // 递归一定要记得判终止条件 
	{
		ans = low;
		return;
	}
	
	int mid = (low + high) >> 1; // 取出 mid 
	
	// 将合法性判断直接放在 binarySearch 函数里 
	int cnt = 0;
	for (int i = 1; i <= n; ++i)
		if (a[i] <= mid) ++cnt;
	
	if (cnt >= k) binarySearch(low, mid); // 递归调用 
	else binarySearch(mid + 1, high);
}
```

这份代码还是比较简单的，只是把原先的 `while` 循环改成了递归调用处理。

我们发现这份代码还可以优化。在合法性判断中，代码枚举了整个序列，但实际上这个序列上有一部分元素在之前的二分排除的过程中可以被排除，无需重复计算。

上面那段话可能比较抽象，我们来看一个实际的例子：

> $n=6$，$\{a_n\}=1,1,4,5,1,4$，$k=3$。

初始时 $low=1,high=5$，取出 $mid=3$。计算得序列中 $\le3$ 的元素数量为 $3\ge k$，因此往较小的一半递归，即新的 $[low,high]=[1,3]$。

此时值为 $4,5$ 的元素已经被排除了，不会再参与 $cnt$（$\le mid$ 元素数量）的统计，因此我们可以将它们剔除，此后不再参与 $cnt$ 的计算。

第二个例子：

> $n=6$，$\{a_n\}=1,1,4,5,1,4$，$k=4$。

类似地，取出 $mid=3$ 后，发现序列中 $\le3$ 的元素数量为 $3<k$，要往大的一半递归。此时我们发现，在新的 $[low,high]=[4,5]$ 中，无论是哪个数 $x$，$\le3$ 的元素（$1$）都会计入 $\le x$ 的数的数量，因此我们可以仿照线段树上二分，令 $k\leftarrow k-cnt$，以此来省略这些元素的统计。

剔除元素的方法也很多，我的做法是改变元素在数组中存储的位置，将值 $\le mid$ 的元素存储在数组靠前的位置，$>mid$ 的元素存储在数组靠后的位置，然后递归时只保留一段区间的元素即可。

参考代码：

```cpp
void binarySearch(int low, int high, int st, int ed) // st,ed 表示经剔除之后需要考虑的元素下标区间
{
	if (low == high)
	{
		ans = low;
		return;
	}
	int mid = (low + high) >> 1;
	int cnt = 0,n1 = 0,n2 = 0; // n1,n2 表示 <=mid >mid 的元素数量 
	for (int i = st; i <= ed; ++i)
		if (a[i] <= mid) ++cnt,v1[++n1] = a[i]; // 存储在 v1 中
		else v2[++n2] = a[i]; // 存储在 v2 中
	
	// 还原回原序列，改变位置
	for (int i = 1; i <= n1; ++i) a[st + i - 1] = v1[i];
	for (int i = 1; i <= n2; ++i) a[ed - n2 + i] = v2[i];
	
	// 递归调用 
	if (cnt >= k) binarySearch(low, mid);
	else k -= cnt,binarySearch(mid + 1, high);
	//   ^ 易错点：k -= cnt 容易漏掉
}
```

这个优化其实并没有太大的效果，因为其最坏情况下复杂度仍为 $O(n\log V)$（$V$ 为值域），一种最坏情况的构造就是所有元素都相等的序列。但是，优化后的二分答案框架对我们的整体二分算法有非常大的启发作用。

## 整体二分

接下来开始就是整体二分算法的解释了。回到原问题：

> $m$ 次问询，每次给定区间 $[l,r]$，求序列 $a_l,a_{l+1},\dots,a_r$ 中第 $k$ 小的元素。

根据上面的分析，我们可以对每个问询进行一次二分，时间复杂度 $O(mn\log V)$。

于是我们开始思考这个算法慢在哪儿。发现每次二分我们都对所有 $n$ 个元素进行了 $O(\log V)$ 次分区。分区指将元素分为低区（$x\le mid$）和高区（$x>mid$）。

大量分区会导致算法的效率较低，但我们注意到每次二分，分区的情况总是固定的，因为元素的值是固定的。所以我们考虑对所有问询做一次二分，这样就能大大降低分区所消耗的时间了。

于是就有了**整体二分**。注意到不仅点需要分区，问询也会分区。一个问询在二分答案时向低区递归，就称它属于低区，否则称它属于高区。

考虑将点和问询储存在同一数组里，同时进行分区，可以写出如下代码：

```cpp
struct Operation {int iQ,x,y,k;} op[N * 2],o1[N * 2],o2[N * 2];
/* 定义操作（加点或问询）
加点操作只使用 x（数组位置）、y（数值），iQ == 0
问询操作使用 [x,y] 表示区间 [l,r]，iQ 为问询编号，k 为问询中 k
*/

// 二分框架大致与之前的相同
void binarySearch(int low, int high, int st, int ed)
{
	if (st > ed) return; // 排除没有任何操作的区间，稍后会分析时间复杂度
	if (low == high) return;
	int mid = (low + high) >> 1,n1 = 0,n2 = 0;
	for (int i = st; i <= ed; ++i)
		if (!op[i].iQ)
			if (op[i].y <= mid) o1[++n1] = op[i];
			else o2[++n2] = op[i];
		else
		{
			int cnt = /**/;
			if (cnt >= op[i].k) o1[++n1] = op[i];
			else op[i].k -= cnt,o2[++n2] = op[i];
		}
	for (int i = 1; i <= n1; ++i) op[st + i - 1] = o1[i]; // 分区还原到原数组中
	for (int i = 1; i <= n2; ++i) op[ed - n2 + i] = o2[i];
	binarySearch(low, mid, st, ed - n2); // 两边都要递归
	binarySearch(mid + 1, high, st + n1, ed);
}
```

其中并未加入统计答案的部分，只实现了分区。对代码略作解释：分区和原来基本相同，使用两个临时数组记录，高区和低区都可能有问询，都需要递归处理。

上面那段代码里，$cnt$ 的计算还未写出，考虑如何计算。对问询 $[l,r,k]$，$cnt$ 的含义是 $[l,r]$ 区间内低区点的个数。所以我们可以先进行所有加点操作，维护一个区间和，然后处理问询时直接进行区间和查询即可。这可以使用树状数组（BIT）维护，不会的可以去[这里](https://www.luogu.com.cn/problem/P3374)。

然后我们添加 BIT，新的代码：（`add` 表示点增加，`psq` 表示前缀查询）

```cpp
struct Operation {int iQ,x,y,k;} op[N * 2],o1[N * 2],o2[N * 2];
void binarySearch(int low, int high, int st, int ed)
{
	if (st > ed) return;
	if (low == high) return;
	int mid = (low + high) >> 1,n1 = 0,n2 = 0;
	for (int i = st; i <= ed; ++i)
		if (!op[i].iQ)
			if (op[i].y <= mid) add(op[i].x, 1),o1[++n1] = op[i];
			else o2[++n2] = op[i];
		else
		{
			int cnt = psq(op[i].y) - psq(op[i].x - 1);
			if (cnt >= op[i].k) o1[++n1] = op[i];
			else op[i].k -= cnt,o2[++n2] = op[i];
		}
	for (int i = 1; i <= n1; ++i) if (!o1[i].iQ) add(o1[i].x, -1); // 注意清空 BIT
	for (int i = 1; i <= n1; ++i) op[st + i - 1] = o1[i];
	for (int i = 1; i <= n2; ++i) op[ed - n2 + i] = o2[i];
	binarySearch(low, mid, st, ed - n2);
	binarySearch(mid + 1, high, st + n1, ed);
}
```

使用完 BIT 之后需要清空。

接着，我们还需要考虑如何统计答案。如果一个区间满足 `low == high`，那么区间内问询的答案就唯一确定了，直接记录即可。

直接放代码：

```cpp
if (low == high)
{
	for (int i = st; i <= ed; ++i) ans[op[i].iQ] = low;
	return;
}
```

理论上应当有一个 `if (op[i].iQ)`，不过修改 $ans[0]$ 的值也不会对程序运行结果造成影响。

于是我们就完成了这道题目。完整代码：（时间复杂度分析在代码之后）

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5+9;
int nPos,nQ,nOp,ans[N],bit[N];
struct Operation {int iQ,x,y,k;} op[N * 2],o1[N * 2],o2[N * 2];

// 树状数组（BIT）
int LSB(int x) {return x & -x;}
void add(int x, int z)
{
	while (x <= nPos)
	{
		bit[x] += z;
		x += LSB(x);
	}
}
int psq(int x)
{
	int ret = 0;
	while (x)
	{
		ret += bit[x];
		x -= LSB(x);
	}
	return ret;
}

void binarySearch(int low, int high, int st, int ed) // 整体二分模板
{
	if (st > ed) return;
	if (low == high)
	{
		for (int i = st; i <= ed; ++i) ans[op[i].iQ] = low;
		return;
	}
	int mid = (low + high) >> 1,n1 = 0,n2 = 0;
	for (int i = st; i <= ed; ++i)
		if (!op[i].iQ)
			if (op[i].y <= mid) add(op[i].x, 1),o1[++n1] = op[i];
			else o2[++n2] = op[i];
		else
		{
			int cnt = psq(op[i].y) - psq(op[i].x - 1);
			if (cnt >= op[i].k) o1[++n1] = op[i];
			else op[i].k -= cnt,o2[++n2] = op[i];
		}
	for (int i = 1; i <= n1; ++i) if (!o1[i].iQ) add(o1[i].x, -1);
	for (int i = 1; i <= n1; ++i) op[st + i - 1] = o1[i];
	for (int i = 1; i <= n2; ++i) op[ed - n2 + i] = o2[i];
	binarySearch(low, mid, st, ed - n2);
	binarySearch(mid + 1, high, st + n1, ed);
}

int main()
{
	scanf("%d%d", &nPos, &nQ);
	for (int i = 1; i <= nPos; ++i) // 处理每一个位置
	{
		int h;
		scanf("%d", &h);
		op[i] = (Operation){0, i, h, 0};
	}
	for (int iQ = 1; iQ <= nQ; ++iQ) // 处理每一个询问
	{
		int l,r,k;
		scanf("%d%d%d", &l, &r, &k);
		op[nPos + iQ] = (Operation){iQ, l, r, k};
	}
	binarySearch(0, 1e9, 1, nOp = nPos + nQ); // 整体二分
	for (int iQ = 1; iQ <= nQ; ++iQ) printf("%d\n", ans[iQ]); // 输出答案
	return 0;
}
```

## 时间复杂度分析

实际上，这道题还没有做完，我们还没有证明其时间复杂度正确性。容易发现整体二分外都是 $O(n)$ 的，所以着重看整体二分。

整体二分总共会进行 $\log V$ 层。每一个点或询问都只属于低区、高区之一，而没有操作的区间会进行排除，故总共运行 `binarySearch()` 函数的次数不会超过 $O((m+n)\log V)$。再乘上 BIT 的 $O(\log n)$ 复杂度，总时间复杂度为：

$O\Large(\normalsize(m+n)\log n\log V\Large)$

完结撒花。
