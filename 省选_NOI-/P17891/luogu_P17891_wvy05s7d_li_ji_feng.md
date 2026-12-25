## 题意

有 $m$ 种樱桃，对于一个节点 $i$，它包含 $k_i$ 种樱桃。可以执行一种操作，修改某个叶子节点的樱桃种类。求对于每个节点作为根，最少需要多少次操作，使得每一个从根到叶子所包含的樱桃种类相等。

## 做法

考虑到 $m$ 非常小，可以直接把每个节点的樱桃种类状压。若根节点为 $1$，我们可以先做一个树形 DP 求出节点 $1$ 的代价。

状态应该比较显然，定义 $f_{u , s}$ 为从叶子到节点 $u$ 的终态为 $s$ 时有多少个叶子满足。若 $u$ 是叶子，可以先看作它需要 $1$ 的代价去做，最后统计答案时减去即可。转移需要考虑节点 $u$ 的樱桃种类，定义为 $mask_u$，此时 $u$ 节点的终态应为 $s | mask_u$，于是转移：$f_{u , s | mask_u} + = f_{v , s}$。

现在考虑怎么换根 DP，定义 $g_{u,s}$ 为从 $u$ 的父亲 $fa$ 转移来的 $f$，$sum_{s | mask_{fa}} = \sum f_{u , s}$，显然我们从父亲转移过来的肯定不能包含其子树，所以转移为：$g_{u , s | mask_u} + = g_{fa , s} + f_{fa , s} - sum_s$。

最后时算答案，定义除叶子外的节点樱桃种类的并集为 $Mask$，因为只能改叶子，所以答案一定时 $Mask$ 的超集，具体细节看代码中的注释。

```cpp
#include<bits/stdc++.h>
using namespace std;

inline int read();

const int N=2e5+10;

int n,m,Mask,mask[N];
int d[N],leaf;
int idx=0,head[N];struct edge
{
	int v,nt;
}e[N<<1];inline void add(int u,int v){e[++idx]={v,head[u]};head[u]=idx;return ;}
int f[N][64],g[N][64],ans[N],sum[N];

inline void dfs1(int u,int fa)
{
	for(int i=head[u];i;i=e[i].nt)
	{
		int v=e[i].v;
		if(v==fa)
		{
			continue;
		}
		dfs1(v,u);
		for(int j=0;j<(1<<m);++j)
		{
			f[u][j|mask[u]]+=f[v][j];
		}
	}
	if(d[u]==1)//先统计用于转移，后面计算答案时再减去 
	{
		f[u][mask[u]]++;
	}
	return ;
}

inline void dfs2(int u,int fa)
{
	for(int i=head[u];i;i=e[i].nt)
	{
		int v=e[i].v;
		if(v==fa)
		{
			continue;
		}
		for(int j=0;j<(1<<m);++j)
		{
			sum[j]=0;
		}
		for(int j=0;j<(1<<m);++j)
		{
			sum[j|mask[u]]+=f[v][j];
		}
		for(int j=0;j<(1<<m);++j)
		{
			g[v][j|mask[v]]+=g[u][j]+f[u][j]-sum[j]; 
		}
		dfs2(v,u);
	}
	int mx=0;
	for(int i=0;i<(1<<m);++i)
	{
		if((i&Mask)!=Mask)//枚举其超集 
		{
			continue;
		}
		mx=max(mx,f[u][i]+g[u][i]-(d[u]==1&&i==mask[u]));//子树内的代价加上从父边换根来的代价，但u不能是叶子 
	}
	ans[u]=leaf-mx-(d[u]==1);//容斥，总的-符合条件的=需要修改的 
	return ; 
}

int main()
{
	n=read();m=read();
	for(int i=1;i<n;++i)
	{
		int u=read(),v=read();
		add(u,v);add(v,u);
		d[u]++;d[v]++;
	}
	for(int i=1;i<=n;++i)
	{
		int k=read();
		while(k--)
		{
			int x=read();
			mask[i]|=(1<<(x-1));
		}
		if(d[i]!=1)
		{
			Mask|=mask[i];
		}
		else
		{
			leaf++;
		}
	}
	dfs1(1,0);
	dfs2(1,0);
	for(int i=1;i<=n;++i)
	{
		printf("%d ",ans[i]);
	}
	return 0;
}

inline int read()
{
	int x=0,f=1;
	char c=getchar();
	while(!isdigit(c))
	{
		if(c=='-')
		{
			f=-1;
		}
		c=getchar();
	}
	while(isdigit(c))
	{
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}

```
