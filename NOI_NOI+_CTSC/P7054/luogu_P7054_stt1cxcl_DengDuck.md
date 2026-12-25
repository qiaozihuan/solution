其实这题的想法特别简单，也许大家有点讲复杂了？

简单来说，我们的想法是贪心地使第一位最大，然后在这个前提下保证第二位最大，如此类推。

所以对于当前入度为 $0$ 的点，假如有多个，那么我肯定希望给比较小的点加一个连向它的边，这样就只能选大一点的点了。

问题是谁来连呢？我们发现连向我们的点甚至可以不是当前入度为 $0$ 的点，所以考虑起来是很复杂的事情。

所以这里有个很聪明的做法是摆烂先不考虑，我们直接用个大根堆来存这些要连边的点，等什么时候我要去到这些点的时候，我让已经拓扑的上一个点向它连边就行。

于是我们直接做拓扑，同时跑贪心就可以了。

```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int N=1e5+5;
int n,m,k,D[N];
vector<int>E[N];
priority_queue<int,vector<int>,greater<int> >Q;
priority_queue<int>P;
struct Edge{int u,v;};
vector<Edge>Ans;
int main()
{
	scanf("%d%d%d",&n,&m,&k);
	for(int i=1,u,v;i<=m;i++)
	{
		scanf("%d%d",&u,&v);
		E[u].pb(v),D[v]++;
	}
	for(int i=1;i<=n;i++)
	{
		if(!D[i])Q.push(i);
	}
	int Lst=0;
	while(!P.empty()||!Q.empty())
	{
		while(!Q.empty()&&k)
		{
			int x=Q.top(),y=0;
			if(!P.empty())y=P.top();
			if(x>y&&Q.size()==1)break;
			Q.pop(),P.push(x),k--;
		}
		int x;
		if(!Q.empty())x=Q.top(),Q.pop();
		else
		{
			x=P.top(),P.pop();
			if(Lst)Ans.pb({Lst,x});
		}
		printf("%d ",x);
		for(int i:E[x])
		{
			D[i]--;
			if(!D[i])Q.push(i);
		}
		Lst=x;
	}
	putchar('\n');
	printf("%d\n",Ans.size());
	for(Edge i:Ans)
	{
		cout<<i.u<<' '<<i.v<<endl;
	}
}
```
