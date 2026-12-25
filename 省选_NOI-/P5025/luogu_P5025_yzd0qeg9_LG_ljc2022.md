## 题目大意

一条直线上给定 $n$ 个点，每个点的影响范围是 $r_i$，激
发一个点后，影响范围内的点也会被激发，求 $\sum_{i = 1}^{n} i \times num$ 对 $10 ^ 9 + 7$ 取模的值，其中 $num$ 表示激发 $i$ 能激发的点的数量。

## Solution

题解区里的大佬们都在用 Tarjan 加线段树优化建图，机房的同志们也是这么做的。

虽然标签是这么写的，但不用高级数据结构不行吗？

于是这里提供一种不用图论和高级数据结构的解法。

看到这道题，笔者立马想到了另外一道很相似的题目：[CF65E - Domino Principle](https://www.luogu.com.cn/problem/CF56E)。

多米诺骨牌倾倒后也会发生连锁反应，也有可能会出现小骨牌压到超级骨牌的情况，唯一和本题不一样的地方是骨牌只能向右倾倒，即只会对右边产生影响，而本题无论左右都会对答案产生贡献。

尽管如此，我们依然可以借鉴那道题的思路进行迁移运用。我们对于每一个炸弹 $i$，设定 $left_i$ 和 $right_i$ 表示当前炸弹最远能引爆的炸弹的编号，则引爆数量为 $right_i - left_i + 1$。首先判断炸弹 $i$ 向右能否影响到当前它右边能影响的最远的炸弹的右边第一个炸弹，如果不能则终止判断，否则右侧最远更新为最远的炸弹的右边第一个炸弹最远能影响的范围，并更新 $i$ 号节点的爆炸范围 $r_i$。可以借助下图进行理解。

![](https://cdn.luogu.com.cn/upload/image_hosting/2sxv3tzs.png?x-oss-process=image/resize,m_lfit,h_777,w_999)

同理，我们可以用类似的方式更新炸弹向左最远能影响到的距离。此时炸弹 $i$ 向左能影响的最大距离之前向右算的时候就已经更新过，已经达到最大，因此不必继续更新。注意不排除左侧也会有超级炸弹的可能，所以向右最远同样需要更新。

此时左右最远都已经更新完毕，计算答案即可，注意需要取模。

## Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const long long mod = 1e9 + 7;
const int N = 5e5 + 10;
struct node
{
	long long x, r, left, right;
}a[N];
long long n, ans; 
int main()
{
	
	scanf("%lld", &n);
	for (int i = 1; i <= n; i++) scanf("%lld%lld", &a[i].x, &a[i].r);
	for (int i = 1; i <= n; i++) a[i].left = a[i].right = i;
	for (int i = n - 1; i >= 1; i--)
		while (a[i].right < n && a[a[i].right + 1].x - a[i].x <= a[i].r)
		{
			a[i].r = max(a[i].r, max(a[a[i].right].r - (a[a[i].right].x - a[i].x), a[a[i].right + 1].r - (a[a[i].right + 1].x - a[i].x)));
			a[i].right = a[a[i].right + 1].right;
		}
	for (int i = 2; i <= n; i++)
		while (a[i].left > 1 && a[i].x - a[a[i].left - 1].x <= a[i].r)
		{
			a[i].right = max(a[i].right, a[a[i].left - 1].right);
			a[i].left = a[a[i].left - 1].left;
		}
	for (int i = 1; i <= n; i++) ans += i * (a[i].right - a[i].left + 1) % mod, ans %= mod;
	printf("%lld", ans);
	
	return 0;
}
``````
