:::info[简要题意]{open}

给定一个 $n$ 个点，$m$ 条边的无向图，给定为每个点染色的代价，求让任意相邻两点至少有一个染色的最小代价。保证给定的图中最长简单路径长度不超过 $10$。

:::

这道题可以在生成树上做。由于不一定连通，所以是生成森林。

由于图中最长简单路径长度不超过 $10$，所以每棵生成树的深度不超过 $10$。

$10$ 比较小，容易想到状压 DP。

设 $f_{i,S}$ 表示根节点到深度为 $i$ 的节点的路径上点的状态为 $S$ 时，除根节点到深度为 $i$ 的节点的路径以外的点，均满足任意相邻两点至少有一个染色，此时的最小染色代价。

$S$ 是一个三进制数，第 $pos$ 位为 $0$ 表示该点未染色且邻点也未染色，为 $1$ 表示该点未染色但存在邻点已染色，为 $2$ 表示该点已染色。

$dep_u$ 表示 $u$ 的深度，$val_u$ 表示给点 $u$ 染色的代价，$x_u$ 表示 $S$ 的第 $u$ 位。

$x_u=\lfloor \frac{S}{3^{u-1}}\rfloor \mod 3$

如果 $u$ 是根节点，则 $f_{1,0}=0,f_{1,1}=\infty,f_{1,2}=val_u$

先从与 $u$ 的父节点 $fa$ 的状态对 $u$ 进行转移。定义 $v$ 为与 $u$ 相邻的祖先节点，即满足 $(u,v)\in G$ 且 $dep_v<dep_u$。

（1）当节点 $u$ 染色时，与 $u$ 相邻的祖先 $v$ 都满足存在邻点染色。即，原状态为 $0$ 的 $v$ 都将变为 $1$。于是状态的变化量有：

$$
sum=2\times3^{dep_u-1}+
\sum^v_{
\begin{subarray}{}
(u,v)\in G\\
dep_v<dep_u\\
x_{dep_v}=0
\end{subarray}
}
3^{dep_v-1}
$$

$$
f_{dep_u,S+sum}\gets f_{dep_{fa},S}+val_u
$$

（2）当节点 $u$ 不染色时

1. 若存在与 $u$ 相邻的祖先 $v$ 已染色，则点 $u$ 状态为 $1$。

$$
f_{dep_u,S+3^{dep_u-1}}\gets f_{dep_{fa},S}
$$

2. 若不存在与 $u$ 相邻的祖先 $v$ 已染色，则点 $u$ 状态为 $0$。

$$
f_{dep_u,S}\gets f_{dep_{fa},S}
$$

以上是从 $u$ 的父节点转移。在递归完 $u$ 的子节点后，回溯时要用子节点的状态转移 $u$ 的状态。

（1）若 $x_{dep_u}=0$，则其子节点必然未染色但有邻点染色，即状态为 $1$。

$$
f_{dep_u,S}\gets f_{dep_u+1,S+3^{dep_u}}
$$

（2）若 $x_{dep_u}=1$，则其子节点必然染色，即状态为 $2$。

$$
f_{dep_u,S}\gets f_{dep_u+1,S+2\times 3^{dep_u}}
$$

（3）若 $x_{dep_u}=2$，则其子节点染不染色皆可，即状态为 $1$ 或 $2$。

$$
f_{dep_u,S}\gets \min(f_{dep_u+1,S+3^{dep_u}},f_{dep_u+1,S+2\times 3^{dep_u}})
$$

由于不存在的状态会初始为 $\infty$，不影响结果，因此可以直接 $f_{dep_u,S}\gets \min(f_{dep_u+1,S+3^{dep_u}},f_{dep_u+1,S+2\times 3^{dep_u}})$。

总的时间复杂度是 $\Omicron(3^{10}(n+m))$ 的。

注意图不一定连通，答案为每个连通块的 $\min(f_{1,1},f_{1,2})$ 相加。

关于卡常，首先要开 $O_2$，如果开了也没通过，可以多交几遍，或者在函数前加上 `static inline`。

:::info[code]{open}

```cpp
#include<iostream>
#include<cstdio>
#include<cmath>
using namespace std;
int n,m,w_cnt,x,y,w_is,w_val[20005],w_head[20005];
int k,w_sum,w_ans,w_pow[15],w_fa[15],w_dep[20005],f[15][177205];
bool w_vis[20005];
struct node{
	int w_next,w_to;
}w_edge[50005];
static inline void w_add(int u,int v)
{
	w_edge[++w_cnt]={w_head[u],v};
	w_head[u]=w_cnt;
}
static inline int w_num(int s,int x)
{
	return s/w_pow[x-1]%3;
}
//void w_print(int s)
//{
//	for(int i=1;i<=4;i++)
//		printf("%d",w_num(s,i));
//}
static inline void w_dfs(int u)
{
//	printf("u=%d,dep=%d\n",u,w_dep[u]);
	w_vis[u]=1;
	if(w_dep[u]==1)
	{
		f[1][0]=0;
		f[1][1]=1e9;
		f[1][2]=w_val[u];
	}
	else
	{
		for(int s=0;s<w_pow[w_dep[u]+1];s++)
			f[w_dep[u]][s]=1e9;
		k=0;
		for(int i=w_head[u];i;i=w_edge[i].w_next)
		{
			if(w_dep[w_edge[i].w_to]&&w_dep[w_edge[i].w_to]<w_dep[u])
				w_fa[++k]=w_edge[i].w_to;
		}
		for(int s=0;s<w_pow[w_dep[u]-1];s++)
		{
			w_sum=s;
			w_is=0;
			for(int i=1;i<=k;i++)
			{
				if(w_num(s,w_dep[w_fa[i]])==0)
					w_sum+=w_pow[w_dep[w_fa[i]]-1];
				if(w_num(s,w_dep[w_fa[i]])==2)
					w_is=1;
			}
			w_sum+=2*w_pow[w_dep[u]-1];
//			printf("s=%d,u=%d,sum=%d\n",s,u,w_sum);
//			f[w_dep[u]][s+w_sum]=min(f[w_dep[u]][s+w_sum],f[w_dep[u]-1][s]+w_val[u]);
			f[w_dep[u]][w_sum]=min(f[w_dep[u]][w_sum],f[w_dep[u]-1][s]+w_val[u]);
//			printf("f[%d][",w_dep[u]);
//			w_print(w_sum);
//			printf("]=%d=min(",f[w_dep[u]][w_sum]);
//			printf("f[%d][",w_dep[u]);
//			w_print(w_sum);
//			printf("]%d,f[%d][",f[w_dep[u]][w_sum],w_dep[u]-1);
//			w_print(s);
//			printf("]%d+val[%d]%d\n",f[w_dep[u]-1][s],u,w_val[u]);
			f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]]=min(f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]],f[w_dep[u]-1][s]);
//			printf("f[%d][",w_dep[u]);
//			w_print(s+w_is*w_pow[w_dep[u]-1]);
//			printf("]=%d=min(",f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]]);
//			printf("f[%d][",w_dep[u]);
//			w_print(s+w_is*w_pow[w_dep[u]-1]);
//			printf("]%d,f[%d][",f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]],w_dep[u]-1);
//			w_print(s);
//			printf("]%d\n",f[w_dep[u]-1][s]);
//			for(int i=1;i<=k;i++)
//			{
//				f[w_dep[u]][s+w_sum]=min(f[w_dep[u]][s+w_sum],f[w_dep[w_fa[i]]][s]+w_val[u]);
//				printf("f[%d][",w_dep[u]);
//				w_print(s+w_sum);
//				printf("]=%d=min(",f[w_dep[u]][s+w_sum]);
//				printf("f[%d][",w_dep[u]);
//				w_print(s+w_sum);
//				printf("]%d,f[%d][",f[w_dep[u]][s+w_sum],w_dep[w_fa[i]]);
//				w_print(s);
//				printf("]%d+val[%d]%d\n",f[w_dep[w_fa[i]]][s],u,w_val[u]);
//			}
//			for(int i=1;i<=k;i++)
//			{
//				f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]]=min(f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]],f[w_dep[w_fa[i]]][s]);
//				printf("f[%d][",w_dep[u]);
//				w_print(s+w_is*w_pow[w_dep[u]-1]);
//				printf("]=%d=min(",f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]]);
//				printf("f[%d][",w_dep[u]);
//				w_print(s+w_is*w_pow[w_dep[u]-1]);
//				printf("]%d,f[%d][",f[w_dep[u]][s+w_is*w_pow[w_dep[u]-1]],w_dep[w_fa[i]]);
//				w_print(s);
//				printf("]%d\n",f[w_dep[w_fa[i]]][s]);
//			}
		}
	}
	for(int i=w_head[u];i;i=w_edge[i].w_next)
	{
		if(w_vis[w_edge[i].w_to])
			continue;
		w_dep[w_edge[i].w_to]=w_dep[u]+1;
		w_dfs(w_edge[i].w_to);
		for(int s=0;s<w_pow[w_dep[u]];s++)
//		{
//			printf("f[%d][",w_dep[u]);
//			w_print(s);
//			printf("]=");
//			if(w_num(s,w_dep[u])==0)
//			{
//				f[w_dep[u]][s]=f[w_dep[u]+1][s+w_pow[w_dep[u]]];
//				printf("f[%d][",w_dep[u]+1);
//				w_print(s+w_pow[w_dep[u]]);
//				printf("]=%d\n",f[w_dep[u]+1][s+w_pow[w_dep[u]]]);
//			}
//			if(w_num(s,w_dep[u])==1)
//			{
//				f[w_dep[u]][s]=f[w_dep[u]+1][s+2*w_pow[w_dep[u]]];
//				printf("f[%d][",w_dep[u]+1);
//				w_print(s+2*w_pow[w_dep[u]]);
//				printf("]=%d\n",f[w_dep[u]+1][s+2*w_pow[w_dep[u]]]);
//			}
//			if(w_num(s,w_dep[u])==2)
//			{
				f[w_dep[u]][s]=min(f[w_dep[w_edge[i].w_to]][s+w_pow[w_dep[u]]],f[w_dep[w_edge[i].w_to]][s+2*w_pow[w_dep[u]]]);
//				printf("min(f[%d][",w_dep[w_edge[i].w_to]);
//				w_print(s+2*w_pow[w_dep[u]]);
//				printf("]%d,f[%d][",f[w_dep[w_edge[i].w_to]][s+2*w_pow[w_dep[u]]],w_dep[w_edge[i].w_to]);
//				w_print(s+w_pow[w_dep[u]]);
//				printf("]%d)=%d\n",f[w_dep[w_edge[i].w_to]][s+w_pow[w_dep[u]]],f[w_dep[u]][s]);
//			}
//		}
	}
}
int main()
{
	scanf("%d %d",&n,&m);
	for(int i=1;i<=n;i++)
		scanf("%d",&w_val[i]);
	for(int i=1;i<=m;i++)
	{
		scanf("%d %d",&x,&y);
		w_add(x,y);
		w_add(y,x);
	}
	w_pow[0]=1;
	for(int i=1;i<=11;i++)
		w_pow[i]=w_pow[i-1]*3;
	for(int i=1;i<=n;i++)
	{
		if(!w_vis[i])
		{
			w_dep[i]=1;
			w_dfs(i);
			w_ans+=min(f[1][1],f[1][2]);
		}
	}
	printf("%d",w_ans);
	return 0;
}
```

:::
