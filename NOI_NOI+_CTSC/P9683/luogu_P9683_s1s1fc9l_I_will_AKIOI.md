提供另一种覆盖方法。

首先题目没有告诉我们可以询问几次，因此要先分析一下找到一个大致方向。发现一次询问最多覆盖两个叶子，因此询问次数不会少于 $2^{k-1}$。

暴力做法是问每个区间，共花费 $2^{k+1}-1$ 次操作。

考虑 $k=2$ 怎么做，观察到有以下方法：

![](https://cdn.luogu.com.cn/upload/image_hosting/styjhx74.png)

相同颜色的一起问，如果相同颜色内有答案，那么就在里面询问，否则如果有颜色的区间都不是答案，那么答案就是白色的区间。

因此我们发现，合并区间可以获得更优的答案。

然后考虑 $k=3$，通过合并区间，容易构造出如下方法：

![](https://cdn.luogu.com.cn/upload/image_hosting/wul5wf9d.png)

发现叶子节点总是可以和上面的某个区间匹配，具体的，我们枚举每个节点 $[l,r]$，若该节点在同深度的节点中是第奇数个，那么就和 $[r+1,r+1]$ 匹配，否则和 $[l-1,l-1]$ 匹配。对于剩下的 $[1,1],[2^k,2^k]$ 两个区间，我们暴力询问。

这样我们把两个区间放到一起，然后多花了一次，因此操作数是 $\frac{2^{k+1}-2}{2}+1=2^k$ 次。

交上去发现没过，提示我们 $k=3$ 有更优做法。观察到，把上图中橙色和黄色的区间一起问可以节约一步操作。因此我们得到了更优的策略：把同深度的，相邻的区间合并，而在边界的两个区间我们就不合并。

这样我们暴力询问了两个区间，将 $4(k-1)$ 个区间合并成了 $2(k-1)$ 次询问，剩下的区间，四个区间一次询问，那么花费 $\frac{2^{k+1}-1-3-4(k-1)}{4}=2^{k-1}-k$ 次操作，合计 $2^{k-1}+k+1$ 次操作，时间复杂度线性，空间常数。

```cpp
#include<bits/stdc++.h>
using namespace std;
int query(int, int);
pair<int,int> solve(int k)
{
	for(int i=1;i<k;i++)
	{
		for(int l=1;l<=(1<<k);l+=(1<<i))
		{
			int r=l+(1<<i)-1;
			if((l>>i)&1)
			{
				if(r==(1<<k))
				{
					if(query(l-1,r))
					{
						if(query(l-1,l-1)) return {l-1,l-1};
						return {l,r};
					}
				}
				else
				{
					if(query(l-1,r+(1<<i)+1))
					{
						if(query(l-1,l-1)) return {l-1,l-1};
						else if(query(l,r)) return {l,r};
						else if(query(r+1,r+(1<<i))) return {r+1,r+(1<<i)};
						return {r+(1<<i)+1,r+(1<<i)+1};
					}
				}
			}
			else
			{
				if(l==1)
				{
					if(query(l,r+1))
					{
						if(query(r+1,r+1)) return {r+1,r+1};
						return {l,r};
					}
				}
			}
		}
	}
	if(query(1,1)) return {1,1};
	if(query((1<<k),(1<<k))) return {(1<<k),(1<<k)};
	return {1,(1<<k)};
}
/*
g++ grader.cpp P9683.cpp -o P9683 -O2
*/
```
