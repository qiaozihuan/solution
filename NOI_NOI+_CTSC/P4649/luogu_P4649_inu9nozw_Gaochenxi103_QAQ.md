自认为很有难度的一道树形 DP。
## 做法
首先转化一下题目，在一个树上代价尽可能大的加边；且不存在偶环。

分析一下什么时候会出现偶环。

- 如果选边 $u,v$。$u,v$ 之间在树上的距离为奇数，那么选这条边就一定会形成偶环，故这条边不参与选择的考虑。
- 如果距离为偶数，直接选择不会产生偶环。

考虑什么时候多个奇环会形成偶环。**奇环出现边重合**。因为两个奇环都少走一条边变成一个不完整的偶长路径，而两个偶长路径的端点是重合的；因此可以形成一个大偶环。

在树上的描述就是，一条原树边。至多被一条新增边**覆盖**。**覆盖**的定义是，对于新增边 $u,v$；它**覆盖**了树上 $u$ 到 $v$ 路径上的所有边。

在树上直接 DP 时，会出现**覆盖**状态难以表示。但**覆盖**相当于是取消了一些边之后的利用选择。它们整体的贡献就是覆盖它们的新增边 $u,v$ 的边权 $w$。

从每个儿子是否已经贡献的角度出发，发现儿子数 $\le 10$。定义。

>$dp_{u,S}$ 表示子树 $u$ 内，$u$ 的儿子贡献状态为 $S$ 的最大代价。

其中如果 $S_v=1$，表示 $v$ 还没有给 $u$ 做贡献。而答案是 $sum w-dp_{1,0}$。$dp_{1,0}$ 表示根的所有儿子都最完贡献后的最大代价。

对于 $dp_{i,S}$，初始化时哪些 $S_v=0$，那些 $dp_{v,0}$ 给 $dp_{i,S}$ 做贡献。

$$
dp_{i,s}=\sum_{S_v=0}dp_{v,0}
$$

考虑转移。本质上是考虑选择 $u,v$ 会带来的影响。首先 $u,v$ 的影响是结算到 $\text{LCA}(u,v)$ 的。因此后文结计算 $dp_{i,S}$ 时的 $(u,v)$ 都认为其最近公共祖先为 $i$。

考虑人人为我。先计算加入 $(u,v)$ 前的转态应该是什么。定义 $x,y$ 为 $u,v$ 各自到 $i$ 的前的一个点。

然后有一个必要的要求是 $S_x=S_y=0$。计算完 $u,v$ 后 $x,y$ 一定贡献了。所以 $S$ 这个转态要满足 $x,y$ 是贡献后的状态。

然后贡献前的状态就是把 $S_x,S_y$ 两个位置赋为 $1$。记作 $lst$。

然后考虑计算此时的代价组成。如图。

![](https://cdn.luogu.com.cn/upload/image_hosting/51f4oker.png)

首先是红色部分，也就是考虑 $u,v$ 之前 $i$ 的代价。$dp_{i,lst}$。

然后是绿色部分 $u,v$ 自己子树内的贡献，$dp_{u,0}+dp_{v,0}$。

然后是橙色部分 $u$ 到 $x$ 之间所有点除去 $u,x$ 路径上点贡献。$\sum_{k\in(u,x)}dp_{k,\{k'\}}$。$k'$ 是路径上上一个点。和 $\sum_{k\in(v,y)}dp_{k,\{k'\}}$，不过为了体现可能 $y=v$ 的特殊情况。所以图中未体现 $(v,y)$ 路径的橙色部分贡献。

最后是蓝色部分 $u,v$ 边权 $w$。

加起来就是此时的状态。所以总式为，$dp_{i,lst}+dp_{u,0}+dp_{v,0}+\sum_{k\in(u,x)}dp_{k,\{k'\}}+\sum_{k\in(v,y)}dp_{k,\{k'\}}+w$。

发现 $\sum_{k\in(u,x)}dp_{k,\{k'\}}+\sum_{k\in(v,y)}dp_{k,\{k'\}}$ 无法每次暴力计算，并且根据树结构的唯一父亲性质。可以预处理计算一个 $val_j$ 表示 $j$ 与当前点 $i$ 之间路径上所有点不考虑 $(i,j)$ 路径上边的 DP 和。且不计算 $i$ 这个点的贡献。

注意 DP 顺序为 $S$ 中 $1$ 数量多的状态先，因为 $S$ 依赖 $1$ 多两个的 $lst$ 转移。

实现即可，实现细节见代码。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1010;
const int M=5010;
int n,m,stok[N][15],dp[N][1<<10],idx[N][N],dep[N];
vector<int>G[N];
vector<int>P[N];
struct T{
	int u,v,x,y,w;
};
vector<T>E[N];
void dfs(int u,int fa)
{
	dep[u]=dep[fa]+1;
	for(auto v:G[u])
	{
		if(v==fa)continue;
		stok[v][0]=u;
		idx[u][v]=P[u].size();
		P[u].push_back(v);
		for(int i=1;i<=10;i++)stok[v][i]=stok[stok[v][i-1]][i-1];
		dfs(v,u);
	}
}
int jump(int u,int k)
{
	for(int i=10;i>=0;i--)
	{
		if(k>=(1<<i))
		{
			k-=(1<<i);
			u=stok[u][i];
		}
	}
	return u;
}
int LCA(int u,int v)
{
	if(dep[u]<dep[v])swap(u,v);
	u=jump(u,dep[u]-dep[v]);
	if(u==v)return v;
	for(int i=10;i>=0;i--)
	{
		if(stok[u][i]!=stok[v][i])
		{
			u=stok[u][i];
			v=stok[v][i];
		}
	}
	return stok[u][0];
}
int val[N];//i 到当前 u 路径上的 dp[fa[i]][1<<i] 之和 
void count(int u)
{
	for(auto v:P[u])
	{
		val[v]=val[u]+dp[u][1<<idx[u][v]];
		count(v);
	}
}
void DP(int u)
{
	for(auto v:P[u])DP(v);
	for(auto v:P[u])
	{
		val[v]=0;
		count(v);
	}
	int siz=P[u].size();
	for(int S=(1<<siz)-1;S>=0;S=(S-1)&((1<<siz)-1))
	{
		for(auto v:P[u])
		{
			if((S>>idx[u][v])&1)continue;
			dp[u][S]+=dp[v][0];
		}
		if(!S)break;
	}
	for(int S=(1<<siz)-1;S>=0;S=(S-1)&((1<<siz)-1))//1 数量多的状态先
	{
		for(auto e:E[u])
		{
			if(e.x!=-1&&(S>>idx[u][e.x])&1)continue;
			if(e.y!=-1&&(S>>idx[u][e.y])&1)continue;//非法的 S
			int lst=S;
			if(e.x!=-1)lst|=(1<<idx[u][e.x]);
			if(e.y!=-1)lst|=(1<<idx[u][e.y]);
			int w=e.w;
			if(e.x!=-1)w+=dp[e.u][0]+val[e.u];
			if(e.y!=-1)w+=dp[e.v][0]+val[e.v];
			dp[u][S]=max(dp[u][S],dp[u][lst]+w);
		}
		if(!S)break;
	}
}
struct S{
	int u,v,w;
};
vector<S>g;
int ans=0;
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v,w;cin>>u>>v>>w;
		if(w)
		{
			g.push_back({u,v,w});
			ans+=w;
			continue;
		}
		G[u].push_back(v);
		G[v].push_back(u);
	}
	dfs(1,0);
	for(auto i:g)
	{
		int u=i.u,v=i.v,w=i.w;
		int lca=LCA(u,v);
		if((dep[u]+dep[v]-2*dep[lca])%2)continue;
		int x=-1,y=-1;
		if(u!=lca)x=jump(u,dep[u]-dep[lca]-1);
		if(v!=lca)y=jump(v,dep[v]-dep[lca]-1);
		E[lca].push_back({u,v,x,y,w});
	}
	DP(1);
	cout<<ans-dp[1][0];
    return 0;
}
```
::::
