## 题意简述
已知序列 $\{a_n\}$，求使 $\sum_{i=1}^nb_i(b_i-a_i)$ 最小的单调不减序列 $\{b\}$，输出 $\sum_{i=1}^nb_i(b_i-a_i)$ 的值。

## 题目分析
首先考虑：已知 $a$，求使 $b(b-a)$ 最小的 $b$。

将 $\sum_{i=1}^nb_i(b_i-a_i)$ 变形：

$$
\begin{aligned}
    \sum_{i=1}^nb_i(b_i-a_i) &= \sum_{i=1}^nb^2_i-a_ib_i \\
    &= \sum_{i=1}^n(\dfrac {a_i}2-b_i)^2-\dfrac {a_i^2}4 \\
    &= \sum_{i=1}^n(\dfrac {a_i}2-b_i)^2-\sum_{i=1}^n\dfrac {a_i^2}4
\end{aligned}
$$
因为 $\sum_{i=1}^n\dfrac {a_i^2}4$ 是个定值，所以只需要 $\sum_{i=1}^n(\dfrac {a_i}2-b_i)^2$ 最小。可以发现，当 $b_i=\dfrac {a_i}2$ 时，$\sum_{i=1}^n(\dfrac {a_i}2-b_i)^2$ 最小。

但是，题目要求 $\{b\}$ 是一个单调不减的序列，所以接下来我们考虑 $n=2$ 的情况。

当 $n=2$ 时，如果 $a_1\le a_2$，因为 $b_1=\dfrac {a_1}2,b_2=\dfrac {a_2}2$，所以 $b_1\le b_2$，满足单调不减。但是如果 $a_1>a_2$，就不能使 $b_1=\dfrac {a_1}2,b_2=\dfrac {a_2}2$，需要如下操作：

当 $n=2$ 时，$\sum_{i=1}^n(\dfrac {a_i}2-b_i)^2=(\dfrac {a_1}2-b_1)^2+(\dfrac {a_2}2-b_2)^2$。我们发现，$(\dfrac {a_1}2-b_1)^2+(\dfrac {a_2}2-b_2)^2$ 就是点 $(\dfrac {a_1}2,\dfrac {a_2}2)$ 到点 $(b_1,b_2)$ 的距离的平方，所以我们要让点 $(\dfrac {a_1}2,\dfrac {a_2}2)$ 到点 $(b_1,b_2)$ 的距离最小。

![](https://pic.imgdb.cn/item/67131d66d29ded1a8ce524c3.png)

建立一个平面直角坐标系。

因为 $a_1>a_2$，所以点 $(\dfrac {a_1}2,\dfrac {a_2}2)$ 一定在直线 $y=x$ 的下方；因为 $b_1\le b_2$，所以点 $(b_1,b_2)$ 一定在直线 $y=x$ 的上方（包括直线）。

所以点 $(\dfrac {a_1}2,\dfrac {a_2}2)$ 到点 $(b_1,b_2)$ 的最小距离是点 $(\dfrac {a_1}2,\dfrac {a_2}2)$ 到直线 $y=x$ 的垂线段（垂线段最短）。

因为点 $(\dfrac {a_1}2,\dfrac {a_2}2)$ 到点 $(\dfrac {a_1}2,\dfrac {a_1}2)$ 的距离和点 $(\dfrac {a_1}2,\dfrac {a_2}2)$ 到点 $(\dfrac {a_2}2,\dfrac {a_2}2)$ 的距离都等于 $a_1-a_2$，根据三线合一，可得 $(b_1,b_2)$ 是 $(\dfrac {a_1}2,\dfrac {a_1}2)$ 和 $(\dfrac {a_2}2,\dfrac {a_2}2)$ 的中点。

所以 $b_1=b_2=\dfrac {\dfrac {a_1}{2}+\dfrac{a_2}{2}}{2}$，也就是 $\dfrac {a_1}{2}$ 和 $\dfrac {a_2}{2}$ 的平均值。

我们用单调栈来维护 $\{b\}$ 的单调性。单调栈中的每一项为 $(size,b)$，$size$ 指的是当前这一段的长度，$b$ 指的是这一段 $b$ 的值。每次将 $(1,\dfrac {a_i}2)$ 入栈，如果 $\dfrac {a_i}2$ 小于前一项的 $b$，那么将这一项取出和要入栈的 $(1,\dfrac {a_i}2)$ 进行合并操作（取平均值），将合并后的项入栈并重复上述操作。

在所有的 $a_i$ 都入栈后，单调栈每一项的 $\sum_{i=l}^rb_i(b_i-a_i)$ 和就是答案。

## 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
struct Node{int s;double b;};
int n,top,cnt;
double a[1000005],ans;
Node st[1000005];
int main()
{
	cin >> n;
	for (int i=1;i<=n;i++)
	{
		cin >> a[i];
		st[top++]=(Node){1,a[i]/2};
		while (top>1 && st[top-1].b<st[top-2].b)
			st[(--top)-1]=(Node){st[top-1].s+st[top].s,(st[top-1].s*st[top-1].b+st[top].s*st[top].b)/(st[top-1].s+st[top].s)}; 
	}
	for (int i=0;i<top;i++)
		for (int j=1;j<=st[i].s;j++)
			ans+=st[i].b*(st[i].b-a[++cnt]);
	cout << fixed << setprecision(7) << ans;
	
	return 0;
}
```
