我们可以证明最多两步可以完成。

::::info[证明]

考虑从图中任意取一个点 $x$。

![图挂了](https://cdn.luogu.com.cn/upload/image_hosting/bzcuyn2x.png)

图中蓝点为由 $x$ 连向的点，绿点为连向 $x$ 的点。

此时我们如果已经有一个所有绿色点的激活次数为 $cnt$ 的方案，则我们整体可以做到 $\max(cnt, 2)$ 次，因为初始选择绿点，从绿点可以先激活 $x$ 再激活蓝点。这样递归下去直到选择的 $x$ 指向其余所有点，可以发现最多只需要 $2$ 次。

::::

直接做并不好做，考虑随机化。

::::info[随机化]

我们每次随机选择点 $x$，然后枚举找到所有绿点递归下去，因为每次绿点大概率是原来的一半，所以大概次数为 $n + \frac{n}{2} + \frac{n}{4} + \cdots + 1 = 2n$，感性理解期望不会太大，又由于是所有测试数据询问次数去平均值，所以可以通过。

::::

::::info[代码]
```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>

using namespace std;

int altar(int n);
bool sense(int u, int v);

int solve(vector<int> p)
{
	if (p.size() == 1) return p[0];
	int x = rand() % p.size();
	vector<int> ne;
	for (int i = 0; i < p.size(); i ++ )
		if (i != x)
			if (!sense(p[x], p[i])) ne.push_back(p[i]);
	if (!ne.size()) return p[x];
	return solve(ne);
}

int altar(int n)
{
	vector<int> p;
	for (int i = 1; i <= n; i ++ ) p.push_back(i);
	return solve(p);
}
```
::::
