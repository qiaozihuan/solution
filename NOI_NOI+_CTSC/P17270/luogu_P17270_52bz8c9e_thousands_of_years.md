套路题大合集。
## solution
每个点状态分两种，我们考虑二分图判定。

那么就是向之前 $a_j \ge a_i$ 的连边，然后跑一遍二分图。

发现边数是 $O(n^2)$ 的考虑优化建图。

注意到每次是一个值域后缀形式的连边，那么我们考虑从后往前暴力的从栈里弹出来连边，最后只保留最后的节点放回栈里。

这是因为你已经将后缀点集连成了连通块，可以确定互相的颜色了，只需要其中的一个代表元，而值越大的受到的两边越多，所以保留它即可，于是边数优化成 $O(n)$ 了。

代码脑子抽了写了个堆。

接着我们知道了每个联通的大小，以及各种颜色的出现次数，直接跑背包是 $O(n^2)$ 的，然后是可行性可以使用 `bitset` 优化至 $O( \frac{n^2}{w})$。

我们钦定先选择小的颜色，然后可以选择更换成大的颜色，变成 01 背包。

容易发现，我们可以将个数一样的压在一起，那么一共只有 $\sqrt{n}$ 种大小。

我们再跑一遍多重背包，考虑使用二进制分组做，时间复杂度是 $O( \frac{n \sqrt{n}}{w})$。

顺手解释一下为什么不带这个 $\log n$，考虑构造怎么卡满，一定是所以个超级钢琴 trick 的东西，然后会有个 $limit$ 限定值，使用代价不会超过它。

那么二进制分组第一层是 $[1,limit]$，到了第二层是 $[1,\frac{limit}{2}]$，到了第 $k$ 层是 $[1,\frac{limit}{2^{k-1}}]$，主定理分析总个数是 $limit \times 2$ 的，而你的 $limit$ 最多取到 $\sqrt{n}$。

::::info[code]
```cpp
#include "increasing.h"
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+9,inf=1e9+7;
int n;
int lin[N],tot,cntt[N];
int cnt[N],lk[N];
bitset<500000> dp;
#define pii pair<int,int>
priority_queue<pii> q;
vector<int> vv[N];
bool vis[N],col[N];
bool dfs(int u,int coll)
{
	vis[u]=1;
	col[u]=coll;
	cnt[u]=1;
	lk[u]=coll;
	for(int v:vv[u])
	{
		if(!vis[v])
		{
			if(!dfs(v,coll^1))
				return 0;
			cnt[u]+=cnt[v];
			lk[u]+=lk[v];
		}
		else if(col[v]==col[u])
			return 0;
	}
	return 1;
}
std::vector<bool> increasing_split(std::vector<int> a)
{
	n=a.size();
	for(int i=0;i<a.size();i++)
	{
		int bg=-1;
		while(!q.empty())
		{
			int u=q.top().second;
			if(q.top().first<a[i]) break;
			if(bg==-1)
			bg=u;
			q.pop();
			vv[i].emplace_back(u);
			vv[u].emplace_back(i);
//			cout<<i<<" "<<u<<endl;
		}
		if((bg!=-1))
		q.push({a[bg],bg});
		q.push({a[i],i});
	}
	vector<bool> op;
	dp.reset();
	op.resize(n+1,0);
	
	int bg=0;
	for(int i=0;i<n;i++)
	{
		if(!vis[i])
		{
			if(!dfs(i,0))
				return op;
			lk[i]=min(lk[i],cnt[i]-lk[i]);
			bg+=lk[i];
//			cout<<lk[i]<<" "<<cnt[i]-lk[i]<<"!";
			lin[++tot]=cnt[i]-2*lk[i];
			cntt[cnt[i]-2*lk[i]]++;
		}
	}
//	return op;
	sort(lin+1,lin+1+tot);
	tot=unique(lin+1,lin+1+tot)-lin-1;
	dp[bg]=1;
	for(int i=1;i<=tot;i++)
	{
		int pos=lin[i],sum=cntt[lin[i]],op=1;
		while(sum>=op)
		{
			dp=dp|(dp<<pos);
			sum-=op;
			op*=2;
			pos*=2;
		}
		dp=dp|(dp<<(lin[i]*sum));
	}
	for(int i=0;i<=n;i++)
	{
		op[i]=dp[i];
	}
	return op;
}
/*
*/
```
::::
