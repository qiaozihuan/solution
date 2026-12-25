

### Update (2023)

偶然发现这场居然在洛谷重现了，那正好是时候祭出这篇 3 年前的题解了！

### 题意：

​		在一张有 $n$ 个点 $m$ 条边 $(n,m\leq 2\times10^5)$ 的简单图上，每个点有一个状态 $c_i$ 。状态只有两种，不妨令状态为 0 或 1 。

​		0 号节点的状态一定是 0。现在旅行商行要从 0 号节点开始，不断走，他的路径必须是 010101 交错的。此外，每当他离开一个节点，该节点状态会立刻取反。题目问，他是否能找到一种方案，可以无限走下去。输出 yes 和 no。



### 分析：

​		说实话，赛场上，我是看到题目名称非常经典，才决定看看这道题的……

#### 第一步思考：

​		商人想要无限制走下去，那么他的路径必须成环。考虑他第一次成环的时候。也就是假设他当前在 $u$ ，将要走向 $v$ ，而 $v$ 是一个已经到达过一次的点。如果 $u$ 能够走上 $v$ ，考虑到 $v$ 已经被反转一次了，因此必然在原图上满足 $c_v=v_u$ ，也就是 $u,v$ 同色。然后，他就可以从 $v$ 继续沿着第一次走过的路走下去了，并且不断沿着这个环无止境走下去。

​		也就是说，一旦成环，就能无限制走下去。

​		这个环，一定是一个奇环，而且必然满足这样的性质：通过走颜色交错的路径能够先到达 $v$，然后 $v$ 继续走交错路径到达 $u$，$c_u=c_v$ 且 $u,v$ 之间存在连边，那么在 $(u,v)$ 处，就可以成环。

​		所以就是要判断是否存在上述的这个结构。

​		例如下图中，能够从 0 走交错路到 2；2 走交错路到 6；然后 2，6 同色，就能够走上环。这时存在满足题意的路径：$[0,1,(2,7,10,12,9,11,6)^{\infin} ]$

![](https://cdn.luogu.com.cn/upload/image_hosting/836wip0h.png)

#### 第二步思考：

​		成环的关键是一条连接同色点的边。那么可以考虑先从原图 $G$ 导出所有连接异色点的边，得到一张子图 $H$。然后考虑加入连接同色点的边，看看能否构成满足题意的路径。可以看到，对于上面的图，导出所有异色连边就是下面的样子（同色连边淡化掉，假装没有）

![](https://cdn.luogu.com.cn/upload/image_hosting/ind9boso.png)

​		那么问题就变得清晰了。对于每条连接同色点的边 $(u,v)$ ，我们需要知道，在图 $H$ 上，是否存在一条从 $0$ 到 $u$ 再到 $v$ 的简单路径（或者从 $0$ 到 $v$ 再到 $u$ 的简单路径）。

​		如果存在某一条连接同色点的边 $(u,v)$ ，满足在 $H$ 上存在这样的路径，那么答案就是 yes，否则就是 no。

​		如何判断是否存在这样的简单路径呢？

​		我们发现，将图 $H$ 求出点双连通分量后，可以构造“分量-割点”树 $T$。如下图：(大的圆表示点双分量，小圆表示割点)

![](https://cdn.luogu.com.cn/upload/image_hosting/yqbm9iw5.png)

​		如果说存在某一条连接同色点的边 $(u,v)$，$u$ ,$v$ 分别在 $T$ 上对应的点为 $U,V$，如果 $U,V$ 在 $T$ 上存在祖孙关系，那么在 $H$ 上就存在上面所说的简单路径。



#### 算法流程：

​		先把异色连边取出，得到图 $H$，跑Tarjan求点双，根据点双包含的割点，构造“分量-割点”树 $T$。接下来遍历原来的同色连边。对于同色连边的 $u,v$，分别在 $T$ 中所属分量 $U=belong(u),V=belong(v)$，如果 $U,V$ 在 $T$ 上具有祖孙关系（求 LCA，看 LCA 是不是 $U,V$ 中的某一个）,那么输出 yes。如果遍历的同色连边都没有成功，就输出 no。

​		（对于 $u$ 或者 $v$ 是割点的情况，令其 belong() 是 $T$ 上它的父亲节点代表的分量就可以了）

#### 关于正确性

要点在于证明点双分量中任何三个不同的点 A、B、C，存在一条 A->B->C 且不重复经过点的路径。（证明有空补上）



#### 一点感悟：

​		2020 年暑假最后一场校内积分赛，有一道题决胜，就是一道点双建树求 LCA 的题目（HDU4338）。此前我从来没有写过点双。当时我最后也没有调出来。那时候很沮丧，明明是个板子的题，但我却因为从来没写过，就自己建了个错误的模型。

​		但是那天之后我就死磕了一下那道题，在 HDU 交了 20 多发，终于找到了细节 bug，还写了一篇[博客](https://www.luogu.com.cn/blog/George-Plover/hdu-4338simple-path-dian-shuang-lian-tong-fen-liang)来记录这道题。

​		到这里，形成了呼应。若当时我没有花一下午加一晚上去调试那道题目，那我在 ICPC 的赛场上，也就会和暑假末的积分赛一样，死也调不出这道 K 题了。

​		正是因为 3 个多月前的自己不屈不挠把那道题目弄明白了，才造就了我，在赛场上，最后 25 分钟时的幡然醒悟，把挂了 8 发的 K 题，重构一下，改对了。

​		谨以此题解感谢过去努力的自己。



#### 比赛时的 AC 代码：

```cpp
#include <cstdio>
#include <cstring>
#include <iostream>
#include <algorithm>
#define MAXN 1020000

using namespace std;
int T,n,m;
char c[MAXN];
struct Edge{
	int l,r;
}e[MAXN];
int tot,pre[MAXN],lin[MAXN*10],to[MAXN*10];
int dfn[MAXN],low[MAXN],stk[MAXN],top;
int siz[MAXN],dep[MAXN],up[MAXN],fa[MAXN],son[MAXN];
int belong[MAXN];
bool vis[MAXN];
vector<int> dcc[MAXN];
int cnt,num;
bool cut[MAXN];
void init()
{
	tot=top=cnt=num=0;
	for(int i=1;i<=3*n+3;i++)
	{
		dcc[i].clear();
		dfn[i]=low[i]=fa[i]=dep[i]=up[i]=son[i]=belong[i]=pre[i]=0;
		vis[i]=0;
		cut[i]=0;
	}
}
void add(int x,int y)
{
	tot++;lin[tot]=pre[x];pre[x]=tot;to[tot]=y;
}

void Tarjan(int x,int root)
{
	dfn[x]=low[x]=++num;
	stk[++top]=x;
	if(x==root && pre[x]==0)
	{
		++cnt;
		dcc[++cnt].push_back(x);
		if(!cut[x])
			belong[x]=cnt;
		return;;
	}
	int flag=0;
	for(int i=pre[x];i;i=lin[i])
	{
		int v=to[i];
		if(!dfn[v])
		{
			Tarjan(v,root);
			low[x]=min(low[x],low[v]);
			if(low[v]>=dfn[x])
			{
				flag++;
				if(x!=root || flag>1)cut[x]=true;
				cnt++;
				int z;
				do
				{
					z=stk[top--];
					dcc[cnt].push_back(z);
					if(!cut[z])
						belong[z]=cnt;
				}while(z!=v);
				dcc[cnt].push_back(x);
				if(!cut[x])
						belong[x]=cnt;
			}
		}
		else low[x]=min(low[x],dfn[v]);
	}
}

void dfs(int x)
{
	vis[x]=1;
	siz[x]=1;
	for(int i=pre[x];i;i=lin[i])
	{
		int v=to[i];
		if(v!=fa[x] && !vis[v])
		{
			fa[v]=x;
			dep[v]=dep[x]+1;
			dfs(v);
			siz[x]+=siz[v];
			if(siz[v]>siz[son[x]])
				son[x]=v;
		}
	}
}
void dfs2(int x)
{
	vis[x]=1;
	if(x==son[fa[x]])
		up[x]=up[fa[x]];
	else
		up[x]=x;
		
	for(int i=pre[x];i;i=lin[i])
	{
		int v=to[i];
		if(v!=fa[x] && !vis[v])
			dfs2(v);
	}
}
int lca(int x,int y)
{
	while(up[x]!=up[y])
	{
		if(dep[up[x]]<dep[up[y]])
		{
			int t=x;x=y;y=t;
		}
		x=fa[up[x]];
	}
	return dep[x]>dep[y]?y:x;
}

inline int val(int x)
{
	if(cut[x])return n+n+x;
	return belong[x]+n;
}
int main()
{
    scanf("%d",&T);
    while(T--)
    {
    	
    	scanf("%d%d",&n,&m);
    	init();
    	
    	scanf("%s",c+1);
    	for(int i=1;i<=m;i++)
    	{
    		scanf("%d%d",&e[i].l,&e[i].r);
    		e[i].l++;e[i].r++;
    		if(c[e[i].l]!=c[e[i].r])
    		{
    			add(e[i].l,e[i].r);
    			add(e[i].r,e[i].l);
    		}
    	}
    	
    	Tarjan(1,1);
    	for(int i=1;i<=cnt;i++)
    	{
    		for(int j=0;j<dcc[i].size();j++)
    		{
    			if(cut[dcc[i][j]])
    			{
    				add(val(dcc[i][j]),i+n);
    				add(i+n,val(dcc[i][j]));
    			}
    		}
    	}
    	
    	dfs(val(1));//cout<<"!";
    	for(int i=1;i<=3*n+3;i++)vis[i]=0;
    	dfs2(val(1));
    	
    	bool flag=0;
    	
    	for(int i=1;i<=m&&!flag;i++)
    	{
    		if(c[e[i].l]==c[e[i].r])
    		{
    			if(!dfn[e[i].l] || !dfn[e[i].r])continue;
    			int u=val(e[i].l),v=val(e[i].r);
    			if(cut[e[i].l] && e[i].l!=1)u=fa[u];
    			if(cut[e[i].r] && e[i].r!=1)v=fa[v];
    			int LCA=lca(u,v);
    			
    			if(u==LCA||v==LCA)
    			{
    				flag=1;
    			}
    		}
    	}
    	if(flag)
    		printf("yes\n");
    	else
    		printf("no\n");
    }
    return 0;
}

```
