#### 前言
看见是四倍经验就过来了。

#### 圆方树 

会的可以跳过。

前置知识：点双连通分量。

先考虑只有两个点 $x,y$ 的时候怎么办。

很容易发现，题目要求的是 $x$ 到 $y$ 的所有路径中不包含 $x,y$ 不是必须经过的点有哪些。

考虑反过来，求 $x$ 到 $y$ 的所有路径中不包含 $x,y$ 必须经过的点有哪些。


发现对于点 $x,j$ 
**如果 $x$ 和 $j$ 在一个环内，那么删掉除它两外的任意点，它两都可以互相到达。**

那么这样的 $j$ 就**一定不是之间必须经过的点**。

那么就可以缩点建圆方树了，所谓圆方树，就是对于每个点双连通分量建一个虚点，也就是方点，然后互相连边就行了。

$x$ 到 $y$ 在这颗树上的路径上非虚点的个数就是 $x$ 到    $y$ 之间必须经过的点。

[P4320 道路相遇](https://www.luogu.com.cn/problem/P4320)

#### 思路

回到本题，可以发现本题可能存在多个点，例如下图为原图转成圆方树后的样子。

![](https://cdn.luogu.com.cn/upload/image_hosting/v3ekmzdr.png)

其中**红色点**为题目给出的**重点城市**，可以发现，不算**红色点**的情况下，$3,5$ 之间必须经过的点为 $3,4$ 之间必须经过的点加上 $4,5$ 之间必须经过的点。

考虑按照 `dfs` 遍历顺序排序，每相邻两个点算一次贡献，第 $1$ 个和最后一个点也要算，然后发现每个点贡献都算了两次，除二就行了。

##### 注意：答案还要特判第 $1$ 个和最后一个点的 `lca` 是否是非虚点，是就加上，因为没有算到。

[P4606 [SDOI2018] 战略游戏](https://www.luogu.com.cn/problem/P4606)

对于此题的动态加入删除，直接 `set` 维护就行了，每次最多更改几次贡献。

**code**

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,dep[1000010],dep1[1000010],cnt1,dfn[1000010],dfn1[1000010],st[1000010],top,f[1000010],low[1000010],v[1000010],x,y,cnt,o,lca,t,o1,sum1;
vector<int>w[1000010],w1[1000010]; 
set<int>se;
void dfs(int x)
{
	int sum = 0;
	st[++top] = x;
	low[x] = dep[x] = ++cnt;
	for(int i = 0;i < w[x].size();i++)
	{
		if(!dep[w[x][i]])
		{
			dfs(w[x][i]);
			low[x] = min(low[x],low[w[x][i]]);
			if(low[w[x][i]] == dep[x])
			{
				o++;
				while(st[top + 1] != w[x][i]) w1[st[top]].push_back(o),w1[o].push_back(st[top]),top--;
				w1[o].push_back(x),w1[x].push_back(o); 
			}
		}
		else low[x] = min(low[x],dep[w[x][i]]);
	}
}
int son[1000010],siz[1000010];
void dfs1(int x,int fa)
{
	dep1[x] = dep1[fa] + 1; f[x] = fa; siz[x] = 1;
	for(int i = 0;i < w1[x].size();i++)
	{
		if(w1[x][i] == fa) continue;
		dfs1(w1[x][i],x); siz[x] += siz[w1[x][i]];
		if(siz[son[x]] < siz[w1[x][i]]) son[x] = w1[x][i];
	}
}
int tot1[1000010],ans[1000010];
void dfs2(int x,int y)
{
	tot1[x] = y; dfn[x] = ++cnt1; dfn1[cnt1] = x;
	ans[x] = ans[f[x]] + (x <= n);
	if(!son[x]) return;
	dfs2(son[x],y);
	for(int i = 0;i < w1[x].size();i++)
	{
		if(w1[x][i] == son[x] || w1[x][i] == f[x]) continue;
		dfs2(w1[x][i],w1[x][i]);
	}
}
void Lca(int x,int y)
{
	while(tot1[x] != tot1[y])
	{
		if(dep1[tot1[x]] > dep1[tot1[y]]) x = f[tot1[x]];
		else y = f[tot1[y]];
	}
	if(dep1[x] > dep1[y]) lca = y;
	else lca = x;
}
int sum;
inline void check(int x,int f)
{
	v[x] = !v[x];
	if(f == -1) se.insert(dfn[x]);
	set<int>::iterator it,it1,it2;
	it = se.find(dfn[x]);
	if(it == se.begin())
	{
		it++; 
		if(it != se.end()) 
		{
			Lca(dfn1[*se.begin()],dfn1[*it]),sum -= (ans[dfn1[*se.begin()]] + ans[dfn1[*it]] - 2*ans[lca])*f; 
			Lca(dfn1[*se.begin()],dfn1[*se.rbegin()]),sum -= (ans[dfn1[*se.begin()]] + ans[dfn1[*se.rbegin()]] - 2*ans[lca])*f; 
			Lca(dfn1[*it],dfn1[*se.rbegin()]),sum += (ans[dfn1[*it]] + ans[dfn1[*se.rbegin()]] - 2*ans[lca])*f; 
			Lca(dfn1[*se.begin()],dfn1[*se.rbegin()]),sum1 -= (lca <= n)*f;
			Lca(dfn1[*it],dfn1[*se.rbegin()]),sum1 += (lca <= n)*f;
		}
		else sum1 -= 1*f;
	}
	else
	{
		it++; 
		if(it == se.end())
		{
			it--; it1 = it; it1--;
			if(se.size() != 1)
			{
				Lca(dfn1[*it1],dfn1[*it]),sum -= (ans[dfn1[*it1]] + ans[dfn1[*it]] - 2*ans[lca])*f; 
				Lca(dfn1[*se.begin()],dfn1[*it1]),sum += (ans[dfn1[*se.begin()]] + ans[dfn1[*it1]] - 2*ans[lca])*f;
				Lca(dfn1[*se.begin()],dfn1[*it]),sum -= (ans[dfn1[*se.begin()]] + ans[dfn1[*it]] - 2*ans[lca])*f;
				Lca(dfn1[*se.begin()],dfn1[*it]),sum1 -= (lca <= n)*f;
				Lca(dfn1[*se.begin()],dfn1[*it1]),sum1 += (lca <= n)*f;
			}
		}
		else
		{
			it1 = it,it--;
			it2 = it,it2--;
			Lca(dfn1[*it1],dfn1[*it2]),sum += (ans[dfn1[*it1]] + ans[dfn1[*it2]] - 2*ans[lca])*f; 
			Lca(dfn1[*it1],dfn1[*it]),sum -= (ans[dfn1[*it1]] + ans[dfn1[*it]] - 2*ans[lca])*f; 
			Lca(dfn1[*it2],dfn1[*it]),sum -= (ans[dfn1[*it2]] + ans[dfn1[*it]] - 2*ans[lca])*f; 
		}
	}
	if(f == 1) se.erase(dfn[x]);	
}
int main()
{
	scanf("%d%d%d",&n,&m,&q);
	for(int i = 1;i <= m;i++) scanf("%d%d",&x,&y),w[x].push_back(y),w[y].push_back(x);
	o = n;
	dfs(1); dfs1(1,0); dfs2(1,1);
	while(q--)
	{
		scanf("%d",&x);
		if(v[x] == 1) check(x,1);
		else check(x,-1);
		printf("%d\n",n-(sum>>1)-sum1);
	}	
	return 0;
}
```
