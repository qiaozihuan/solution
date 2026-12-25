### 思路

非常好的贪心题。

首先，我们可以发现，有一些优惠券是 $b_j\ge c_j$，买出来的价格比你用它优惠的价格还多，那你为什么要买它？所以我们对于此类优惠券直接不管。

然后我们把所有优惠券按照其能带来的优惠价格降序排序。同时，我们也不难发现，对于一张优惠券，显然是给价格越高的纪念品越好的。如果价格太低了，你的优惠券还没抵扣完就已经降到 $0$ 去了，显然优惠的钱是更少，整体上是更劣的。

考虑完优惠券优惠纪念品，我们再考虑优惠券优惠优惠券。我们可以将用一张优惠券给拆分成两个部分：$b_j$ 和 $\max(a_i-c_j,0)$。我们的优惠券是可以优惠第一部分的。

因此，对于每次成功使用优惠券，我们也把这张优惠券的价格看做一件商品，因为你一定会选这张优惠券的。同时将这个价格一起维护即可。

最后，我们用一个大顶堆去维护纪念品价格和选中的优惠券价格即可。时间复杂度 $O((n+m)\log n)$。

### Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int t,n,m,a[500005];
struct node
{
	int x,y;
}c[500005];
bool cmp(node a,node b)
{
	return a.y>b.y;
}
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>t;
	while(t--)
	{
		int ans=0;
		priority_queue<int> q;
		cin>>n>>m;
		for(int i=1;i<=n;i++) cin>>a[i],q.push(a[i]);
		for(int i=1;i<=m;i++) cin>>c[i].x;
		for(int i=1;i<=m;i++) cin>>c[i].y;
		sort(c+1,c+m+1,cmp);
		for(int i=1;i<=m;i++)
		{
			int now=q.top();
			if(c[i].x+max(now-c[i].y,0ll)<now) 
			{
				ans+=max(now-c[i].y,0ll);
				q.pop();
				q.push(c[i].x); 
			}
		}
		while(!q.empty())
		{
			ans+=q.top();
			q.pop();
		}
		cout<<ans<<'\n';
	}
	return 0;	
} 
```
