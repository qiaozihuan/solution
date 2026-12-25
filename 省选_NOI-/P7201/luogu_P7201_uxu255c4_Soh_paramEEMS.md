## 题意
（另类的更好理解的题面）

有一个 $n$ 个结点 $m$ 条边的无向图，不存在环。

一开始所有的结点都是白色的。

如果想把第 $i$ 个结点染成黑色，需要 $cost_i$ 元。

对于第 $i$ 个结点来说，与它直接有边相连的结点被称为结点i的朋友。

对于第 $i$ 个结点来说，如果把第 $i$ 个结点染成黑色，而且它的朋友当中，至少也有一个结点是黑色，那么第 $i$ 个结点就是“黑色开心”结点。

现在有 $q$ 个问题，第i个问题给出一个整数 $a$，你需要回答：

假设给你 $a$ 元，你应该如何染色，使得“黑色开心”结点的数量最多？输出最多的黑色开心”结点的数量。

注意：这 $q$ 个问题是独立，不会相互影响。每一个问题都是新问题，此时的无向图的结点初始化都是白色。

## 思路
树形 $\rm dp$，设 $f_{i,j,op}$ 表示 $i$ 为根子树内有 $j$ 个“黑色开心节点”，$i$ 节点状态为 $op$。那么状态 $op$ 怎么设呢？
### 三元状态（洛谷100pts，云课堂63pts）
令 $op=0$ 表示该点是白色，$op=1$ 是黑色且开心（即周围至少有一个黑色），$op=2$ 是黑色但不开心（及周围没有黑色节点）。

考虑怎么转移到 $f_{u,j,0/1/2}$，钦定 $v$ 为根子树下有 $k$ 个黑色开心节点。

当 $u$ 是白色，那么显然的可以从 $f_{u,j-k,0}$ 转移过来，那么 $v$ 不管是黑是白，都不影响 $u$ 的状态：
$$f_{u,j,0}=\min \{f_{u,j-k,0}+\min (f_{v,k,0},f_{v,k,1},f_{v,k,2})\}$$

当 $u$ 是黑色且开心，从 $f_{u,j-k,1}$ 转移过来，那么当 $v$ 是白色或黑色开心，都不会被 $u$ 影响；但是如果 $v$ 是黑色但不开心，又因为 $v$ 相邻的 $u$ 是黑色，因此状态矛盾，无法转移：
$$f_{u,j,1}=\min \{f_{u,j-k,1}+\min (f_{v,k,0},f_{v,k,1})\}$$

当 $u$ 是黑色且不开心，从 $f_{u,j-k,2}$ 转移过来，那么 $u$ 周围的都得是白色节点：
$$f_{u,j,2}=\min \{f_{u,j-k,2}+f_{v,k,0}\}$$

考虑对 $u$ 或者 $v$ 新染色或者都染，那么以此类推即可，记得加上 $cost_{u/v}$ 即可。

```cpp
void dfs(ll u,ll fa)
{
	f[u][0][0]=0;
	f[u][0][2]=cost[u];
	siz[u]=1;
	for(int i=head[u];i;i=e[i].next)
	{
		ll v=e[i].to;
		if(v==fa)continue;
		dfs(v,u);
		siz[u]+=siz[v];
		for(ll j=siz[u];j>=0;j--)
		{
			for(int k=0;k<=min(siz[v],j);k++)
			{
				f[u][j][0]=min(f[u][j][0],f[u][j-k][0]+min(f[v][k][0],min(f[v][k][1],f[v][k][2])));
				f[u][j][1]=min(f[u][j][1],f[u][j-k][1]+min(f[v][k][0],f[v][k][1]));
				f[u][j][2]=min(f[u][j][2],f[u][j-k][2]+f[v][k][0]);
				if(j-k>=1)f[u][j][1]=min(f[u][j][1],min(f[u][j-k-1][2]+f[v][k][1],f[u][j-k-1][1]+f[v][k][2]));
				if(j-k>=2)f[u][j][1]=min(f[u][j][1],f[u][j-k-2][2]+f[v][k][2]);
			}
		}
	}
}
```
但由于 $op=0/1/2$ 实在是比较多，被毒瘤的云课堂卡大常，于是考虑缩减状态和优化：

### 二元状态（完全正解）
感性地发现，其实 $op=2$ 对上溯的整体的贡献是无用的，因此考虑缩减状态：

干脆就让 $op=0$ 表示节点为白色，$op=1$ 表示黑色且开心（即产生了贡献）；并且为了保证正确性，考虑使用一个临时数组 $tem$ 进行转移：
$$tem_{j,op}=f_{u,j,op}$$

初始置为极大值。

遍历到 $u$ 及其子节点 $v$，考虑 $u$ 为根子树内已经有了 $j\in siz_u$ 个黑色开心，$v$ 为根的子树提供 $k\in siz_v$ 个黑色开心，从而进行转移。

那么和上一个思路大差不差了：

利用现成的：
$$tem_{j+k,0}=\min \{ f_{u,j,0}+\min(f_{v,k,0},f_{v,k,1})\}$$

$$tem_{j+k,1}=\min \{ f_{u,j,1}+\min(f_{v,k,0},f_{v,k,1})\}$$

染 $u$ 或 $v$ 其中一个：
$$tem_{j+k+1,1}=\min \{f_{u,j,1}+f_{v,k,0}+cost_v,f_{u,j,0}+f_{v,k,1}+cost_u\}$$

两个都染：
$$tem_{j+k+2,1}=\min \{f_{u,j,0}+f_{v,k,0}+cost_u+cost_v\}$$

考虑到图不一定联通，可以建一个超级源点 $rt=0$ 连接所有节点使成为“森林”，只要把 $rt$ 的点权设为 $\rm inf$ 就不会往 $rt$ 回溯了，达到链接所有树的效果。

答案怎么计算呢？我们发现答案序列 $ans_i$ 表示创造 $i$ 个黑色开心需要的最小花费：
$$ans_i=\min_{i=1}^{n}(f_{rt,i,0},f_{rt,i,1})$$

并非单调递增，即可能存在 $a$ 不够创造 $i$ 个黑色开心，但是可能可以创造$i+1,i+2,...$个黑色开心的。

因为要求最多可以创造多少黑色开心节点，所以不妨对 $ans$ 作后缀最小，然后查询时二分查找答案即可（偷懒的话可以直接用 upper_bound 函数实现）。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=3002,inf=0x3f3f3f3f;
ll n,m,q,cost[N],rt;
ll idx,head[N];
struct edge
{
	ll to,next;
}e[N<<1];
void addedge(ll u,ll v)
{
	idx++;
	e[idx].to=v;
	e[idx].next=head[u];
	head[u]=idx;
}
ll f[N][N][2],siz[N],ans[N],tem[N][2];//ans(i):可能转移到i之后，i个黑色开心的最小花费 
//f(i,j,0/1/2):i为根子树，j个黑色开心，i是白/黑开心，最小费用 
void dfs(ll u,ll fa)
{
	f[u][0][0]=0;
	siz[u]=1;
	for(int i=head[u];i;i=e[i].next)
	{
		ll v=e[i].to;
		if(siz[v])continue;
		dfs(v,u);
		memset(tem,inf,sizeof(tem));
		for(int j=0;j<=siz[u];j++)
		{
			for(int k=0;k<=siz[v];k++)
			{
				tem[j+k][0]=min(tem[j+k][0],f[u][j][0]+min(f[v][k][0],f[v][k][1]));//现成 
				tem[j+k][1]=min(tem[j+k][1],f[u][j][1]+min(f[v][k][0],f[v][k][1]));
				tem[j+k+1][1]=min(tem[j+k+1][1],min(f[u][j][1]+f[v][k][0]+cost[v],//染儿子 
													f[u][j][0]+f[v][k][1]+cost[u]));//染自己
				tem[j+k+2][1]=min(tem[j+k+2][1],f[u][j][0]+f[v][k][0]+cost[u]+cost[v]);//双染 
			}
		}
		siz[u]+=siz[v];
		for(int j=0;j<=siz[u];j++)
		{
			f[u][j][0]=tem[j][0];
			f[u][j][1]=tem[j][1];
			tem[j][0]=tem[j][1]=inf;
		}
	}
}
int main()
{
	scanf("%lld%lld",&n,&m);
	cost[rt]=ans[rt]=3e14;
	for(int i=1;i<=n;i++)
	scanf("%lld",&cost[i]);
	for(int i=1;i<=m;i++)
	{
		ll u,v;
		scanf("%lld%lld",&u,&v);
		addedge(u,v);
		addedge(v,u);
	}
	for(int i=1;i<=n;i++)
	{
		addedge(rt,i);
		addedge(i,rt);
	}
	memset(f,inf,sizeof(f));
	dfs(rt,-1);
	for(int i=0;i<=n;i++)
	ans[i]=min(f[rt][i][0],f[rt][i][1]);
	scanf("%lld",&q);
	while(q--)
	{
		ll a;
		scanf("%lld",&a);
		printf("%lld\n",upper_bound(ans+1,ans+n+1,a)-ans-1);
	}
	return 0;
}
```
