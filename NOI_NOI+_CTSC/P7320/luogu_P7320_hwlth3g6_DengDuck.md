构造神仙题！

无向图的最大独立集和最小路径覆盖都不太可做，所以要转化一下问题。

独立集，我们能想到啥？二分图？树？

路径覆盖，我们能想到啥？二分图？树？

二分图思考一会儿之后不会做，于是我们可以思考树。

## 独立集

把无向图变成树必然是 DFS 遍历一遍建树，那么我们遍历 $x$ 的时候，$x$ 的子树会包含 $x$ 能够到达的所有节点，所以两点没有祖先关系才能保证两点没有边。

由此可以推导出，对于我们的一棵生成树，能得到的最大独立集就是所有的叶子。

那么如果叶子数量 $x\geq \dfrac n 3$，那么我们直接操作二秒了。

## 路径覆盖

我们只需要满足 $\lceil \dfrac n 6 \rceil$ 个路径即可。

根据数学直觉，这玩意应该就是 $\lfloor \dfrac n 3 \rfloor$ 除一个二的样子，所以应该每条路径的端点都是两个叶子节点。

> 这里有个小问题：如果根节点只有一个儿子，那叶子咋覆盖都没用啊！
>
> 所以我们在这种情况下把节点一当叶子，然后就解决了问题。

这个怎么构造？考虑我们要避免子树内的叶子互相匹配，都希望匹配远一点的，所以我们让叶子前一半匹配后一半即可。

比如有 $m$ 项，那就是点 $i$ 匹配 $\lfloor \dfrac m 2 \rfloor+i$，证明可以考虑手玩。

注意路径不够的时候可以乱扔一些形如 $i\to i$ 的路径占位置。


```cpp
#include<bits/stdc++.h>
#define pb push_back
using namespace std;
const int N=1005;
vector<int>E[N],V;
int n,m,Fa[N],D[N],Flg,Vis[N],Lf[N];
void Dfs(int u,int f)
{
	int Cnt=0;
	Vis[u]=1,Fa[u]=f,D[u]=D[f]+1;
	for(int v:E[u])
	{
		if(Vis[v])continue;
		Cnt++;
		Dfs(v,u);
	}
	if(Cnt==0)V.pb(u),Lf[u]=1;
	if(u==1&&Cnt==1)Flg=1;
}
inline void Pt(int x,int y)
{
	vector<int>L,R;
	while(x!=y)
	{
		if(D[x]>D[y])L.pb(x),x=Fa[x];
		else R.pb(y),y=Fa[y];
	}
	reverse(R.begin(),R.end());
	printf("%d ",(int)(L.size()+R.size())+1);
	for(int i:L)printf("%d ",i);
	printf("%d ",x);
	for(int i:R)printf("%d ",i);	
	puts("");
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1,u,v;i<=m;i++)
	{
		scanf("%d%d",&u,&v);
		E[u].pb(v),E[v].pb(u);
	}
	Dfs(1,0);
	if(V.size()>=n/3)
	{
		puts("2");
		for(int i=0;i<n/3;i++)printf("%d ",V[i]);
	}
	else
	{
		puts("1");
		if(Flg)V.pb(1),Lf[1]=1;
		int m=V.size(),Cnt=(n+5)/6;
		for(int i=0;i+m/2<m&&Cnt;i++)Pt(V[i],V[i+m/2]),Cnt--;
		for(int i=1;i<=n&&Cnt;i++)if(!Lf[i])Pt(i,i),Cnt--;
	}
}
```
