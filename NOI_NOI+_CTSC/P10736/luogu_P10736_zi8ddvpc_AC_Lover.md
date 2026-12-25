考虑将原问题转化为区间覆盖问题。

我们将挖格子看作用若干个区间去覆盖这些格子。

下面定义的区间是没有与其他区间相接的，即不会同时有 $[l,k]$ 和 $[k+1,r]$ 存在，这两个区间会合并成 $[l,r]$。

我们将第 $i$ 个格子下挖的深度看成这个格子被多少个区间覆盖，于是我们考虑要满足什么条件下挖的深度才能满足要求。

我们发现，每个点只会作为区间的左端点至多 $1$ 次，作为区间的右端点至多 $1$ 次。

> 反证法：
> ![HH.png](https://s2.loli.net/2025/02/07/ornN1qUk8YS5Qzl.png)
> 假设一个点被作为左端点或右端点大于 $1$ 次，那么覆盖的次数的差就会大于 $1$。根据区间的定义，此时区间无法调平覆盖次数的差，于是就不满足条件，命题得证。

所以我们完成了转化，相当于要选出若干个区间，使得每个格子只会作为区间的左端点或右端点至多一次。

假设一个覆盖区间为 $[l,r]$，那么其贡献就是 $\sum_{i=l}^{r}p_i$。

相当于要使得选出的区间和最大化。

记 $sum$ 为 $p$ 的前缀和数组，那么一段区间的和就可以用 $sum_r-sum_l$ 的形式表示，考虑反悔贪心，每次将选为区间左端点的 $sum$ 值放入小根堆中，对于 $sum_i$，从小根堆中找出最小的 $sum$，判断与之匹配是否更优，反悔贪心即可。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <queue>

using namespace std;

const int N=250010;
typedef long long ll;
int n;
int w[N];
ll sum[N];
priority_queue<ll,vector<ll>,greater<ll> > q;

int main()
{
	cin >> n;
	for (int i=1;i<=n;i++)
	{
		cin >> w[i];
		sum[i]=sum[i-1]+w[i];
	}
	
	ll res=0;
	q.push(0); //记得加入sum[0]
	for (int i=1;i<=n;i++)
	{
		if (!q.empty() && sum[i]-q.top()>0)
		{
			res+=sum[i]-q.top();
			q.pop();
			q.push(sum[i]); //反悔 
		}
		q.push(sum[i]);
	}
	cout << res << "\n";
		
	return 0;
}
```
