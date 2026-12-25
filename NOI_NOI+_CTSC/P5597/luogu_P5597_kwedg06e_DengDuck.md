挺巧妙的，看了尺子姐姐的题解，实现也参考了很多。

显然一套操作的位移是一定的，只要一套操作没有出界，之后的操作都不会出界。

所以我们自然地想到枚举位移，然后求该位移能够覆盖全图的最小步数。

有个比较显然的结论，就是在一套操作中，点不会移动到最后移动到的点的下面，我们可以证明在根节点提前覆盖这个部分肯定不劣。

我们推广一下这个结论，我们发现，位移能够覆盖全图的最小步数，其实就是把每次一套操作下来之后的新的根节点的子树拆出来，拆成无数棵树，然后把他们重叠在一起，如果一个节点在任意一棵树上是宝藏，那么就要在第一套操作中去这个点，这样肯定是最优的。

求出这棵重叠树，然后最小操作显然是 $2(sz-1)-dep$，$sz$ 是节点的数量，$dep$ 是位移之后的点的深度。

直接 $\mathcal O(n)$ 求就行，总的时间复杂度为 $\mathcal O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
using namespace std;
const LL N=2005;
struct node
{
	LL l[N],r[N],tot,rt;
	node()
	{
		memset(l,0,sizeof(l));
		memset(r,0,sizeof(r));
		tot=0,rt=0;
	}
	LL read()
	{
		LL x,Rt=++tot;
		scanf("%1lld",&x);
		if(x&1)l[Rt]=read();
		if(x&2)r[Rt]=read();
		return Rt;
	}
}T,TU;
void Dfs(LL rt1,LL rt2,LL rt)
{
	if(rt1==rt||rt2==rt)
	{
		rt2=TU.rt;
	}
	
	if(T.l[rt1])
	{
		if(!TU.l[rt2])TU.l[rt2]=++TU.tot;
		Dfs(T.l[rt1],TU.l[rt2],rt);
	}
	if(T.r[rt1])
	{
		if(!TU.r[rt2])TU.r[rt2]=++TU.tot;
		Dfs(T.r[rt1],TU.r[rt2],rt);
	}	
}
LL dfs(LL x,LL dep)
{
	TU=node();
	TU.tot=TU.rt=1;
	Dfs(T.rt,TU.rt,x);
	LL ans=(TU.tot-1)*2-dep;
	if(T.l[x])ans=min(ans,dfs(T.l[x],dep+1));
	if(T.r[x])ans=min(ans,dfs(T.r[x],dep+1));
	return ans;
}
int main()
{
	T.rt=T.read();
	printf("%lld",dfs(T.rt,0));
}
```
