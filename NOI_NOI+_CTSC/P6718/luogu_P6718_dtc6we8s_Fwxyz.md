### 解题思路
我们会发现对于同一个区间操作两次没有影响，所以操作是**可逆**的。那么如果我们可以使排列 $a$ 变成排列 $b$，也就可以倒着操作使排列 $b$ 变成排列 $a$，那么我们想到将两个序列**分别排序**，再将最终序列排序的步骤倒过来即可。

我们考虑怎么实现。有一个类似于归并排序的想法：对于当前区间，首先按中点将两边分别排序，然后考虑**合并两个有序的序列**。因为要使得最终序列有序，故想到按值域分治，**把前 $mid$ 小交换到左边**分治下去（$mid$ 为区间长度的一半）。这个时候我们回顾题目中给出的操作，发现可以支持有序区间的翻转。

于是我们首先找出对于右边的区间前几个属于当前区间的前 $mid$ 小，左边区间前几个属于前 $mid$ 小，然后考虑怎么做把右边的较小值换过去。又发现左边后面的区间所有值都属于前 $mid$ 大，而右边前面的所有值都属于前 $mid$ 小，所以**值域上不交**。

那么将左边后面和右边前面的区间分别翻转，中间拼起来也是单调的，那么再翻转拼成的序列就实现了把前 $mid$ 小交换到一起，那么就可以对左右两个值域不交的区间进行分别分治。

**温馨提示**：你需要精细实现一下，如果区间已经有序就不继续分治下去了。

那么序列上分治有 $\log n$ 层，值域上分治有 $\log n$ 层，而值域分治每层需要 $n$ 的时间来进行交换的实现，所以总时间复杂度为 $\mathcal{O}(n\log^2n)$ 的。

下面给出代码。

### 代码部分
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5000;
int n, a[N], b[N], k, p[N];
struct ans{int l, r;}c[300005];
void rev (int l, int r)// 区间翻转的实现。
{
    while (l < r)
        c[++ k] = {l, r},
        swap (p[l], p[r]),
        ++ l,
        -- r;
}
void merge (int l, int r)
{
	if (l == r)
		return;
    int mid = l + r >> 1, pl = l - 1, pr, pos = l;
    while (p[pos] < p[pos + 1] && pos < r)// 找到值域分界点。
        ++ pos;
    if (pos == r)
        return;
    pr = pos;
    for (int i = l; i <= mid; ++ i)
    {
        if ((pl < pos && p[pl + 1] < p[pr + 1]) || pr >= r)
            ++ pl;
        else
            ++ pr;
    }
    rev (pl + 1, pos);
    rev (pos + 1, pr);
    rev (pl + 1, pr);
    merge (l, mid);
    merge (mid + 1, r);
}
void Merge (int l, int r)
{
    if (l == r)
        return;
    int mid = l + r >> 1;
    Merge (l, mid);
    Merge (mid + 1, r);
    merge (l, r);
}
signed main ()
{
	int t = 1;
	while (t --)
	{
		k = 0;
		scanf ("%d", &n);
	    for (int i = 1; i <= n; ++ i)
	        scanf ("%d", &a[i]),
	        p[i] = a[i];
	    for (int i = 1; i <= n; ++ i)
	        scanf ("%d", &b[i]);
	    Merge (1, n);
	    int pre = k;
	    for (int i = 1; i <= n; ++ i)
	        p[i] = b[i];
	    Merge (1, n);
	    reverse (c + pre + 1, c + k + 1);
	    printf ("%d\n", k);
	    for (int i = 1; i <= k; ++ i)
	    	printf ("%d %d\n", c[i].l, c[i].r);
	}
    return 0;
}
```

码丑勿喷。
