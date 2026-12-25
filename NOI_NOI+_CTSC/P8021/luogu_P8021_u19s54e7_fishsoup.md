## 题意

有 $n$ 个任务，每个任务可以在 $[l_i,r_i]$ 的时间中选一个时间完成，每个耗时 $1$，价值为 $v_i$，问你能完成的最大价值。

## 题解

讲一个不需要前置知识，常数小跑的快的 $O(n^2)$ 做法。

考虑贪心，$v_i$ 从小到大排序，然后可以直接做二分图匹配，如果可以就加，不然不加，复杂度 $O(n^3)$。

证明：假设前面最优的集合是 $S$，如果可以，肯定加；不行的话，肯定也不可能改一个来加。这样讲有点反直觉，为什么不会有两个大于一个？因为每个只耗时一，一个是腾不出两个位的。

所以，我们还需优化。

考虑一个引理：对于一个完美匹配，设用的时间集合是 $S$，匹配的任务是 $T$，那么将 $S$ 从小到大，$T$ 中任务按 $r_i$ 从小到大排，也是一定可以匹配的。

容易证明。排完序后的 $S$ 为左部点，$T$ 为右部点，如果存在交叉，那么一定可以交换。

所以，我们直接从 $S_i$ 开始，向后扫点，当遇到空点，直接占，遇到有的点，就判断 $T_i$ 哪个更大，更大的往后看看能不能找个位置，使其安顿。

::::success[Code]
```
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct AC
{
	int s,t,v;
}a[5005];
bool cmp1(AC a,AC b)
{
	return a.v>b.v;
}
int hv[5005];
int find(int x,int i)
{
	if(x>a[i].t) return 0;
	if(!hv[x])
	{
		hv[x]=i;
		return 1; 
	}
	if(a[i].t>a[hv[x]].t)
	{
		return find(x+1,i);
	}
	else
	{
		if(find(x+1,hv[x]))
		{
			hv[x]=i;
			return 1;
		}
		else return 0;
	}
}
signed main()
{
	int n;
	scanf("%lld",&n);
	for(int i=1;i<=n;i++) scanf("%lld%lld%lld",&a[i].s,&a[i].t,&a[i].v),a[i].s++;
	sort(a+1,a+n+1,cmp1);
	int v=0;
	for(int i=1;i<=n;i++)
	{
		if(find(a[i].s,i)) v+=a[i].v;
	}
	printf("%lld",v);
}
```
::::
拉爆原最优解 $2.7s$。。。
