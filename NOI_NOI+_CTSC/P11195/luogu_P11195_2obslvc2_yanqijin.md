简单贪心题。这里给出一个较为好理解的证明。

## 简化题意
给你 $n$ 个权值 $a_i$，和一棵以 $1$ 为根的树。

你每次可以修改一个点的权值，修改成 $inf$ 或 $0$，令 $f(x)$ 表示修改后使 $1$ 到 $x$ 路径上的点的权值均大于祖先的兄弟节点的最小操作次数。

你要对 $1$ 到 $n$ 求解 $f(x)$。
## 思路
你考虑这道题的本质。

你从 $1$ 到 $x$ 上的一个点 $i$ 向其祖先的兄弟中权值大于 $a_i$ 的点连一条边。

这样就变成了一个二分图。答案就是最小点覆盖。

根据 König 定理，二分图最小点覆盖等于最大匹配，于是就变为求最大匹配。

对于这种二分图匹配，考虑贪心。

你将一个点匹配上剩余的权值大于等于它的点中，权值最小的那个。这显然是对的，因为匹配其他更大的点不会优于这个。

于是随便拿个支持加点，删点，和查询第一个大于等于某个值的数的数据结构维护即可。

时间复杂度 $O(n\log n)$。
## code
```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,a[100005],f[100005];
vector<long long>edge[100005];
multiset<long long>s;
void dfs(long long o,long long fa)
{
	for(int v:edge[o])
	{
		if(v==fa) continue;
		s.insert(a[v]);
	}
	for(int v:edge[o])
	{
		if(v==fa) continue;
		s.erase(s.find(a[v]));
		f[v]=f[o];
		long long id=0;
		if(s.lower_bound(a[v])!=s.end()) f[v]++,id=*s.lower_bound(a[v]),s.erase(s.find(id));
		dfs(v,o);
		if(id) s.insert(id);
		s.insert(a[v]);
	}
	for(int v:edge[o])
	{
		if(v==fa) continue;
		s.erase(s.find(a[v]));
	}
}
int main()
{
	read(n);
	for(int i=1;i<=n;i++) read(a[i]);
	long long u,v;
	for(int i=1;i<n;i++)
	{
		read(u);read(v);
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	dfs(1,0);
	long long q,x;
	read(q);
	while(q--)
	{
		read(x);
		write(f[x]);
	}
	return 0;
}
```
