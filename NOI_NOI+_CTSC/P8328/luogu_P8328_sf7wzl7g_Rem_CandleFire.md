~~COCI 一堆 SPJ~~

### 题目大意与做法

本题的题目有理解难度，关键在于以下两点

- **图的形状**

- **对题目中集合的理解**

我们将从对这两点的分析中找出解题的线索（以样例一为例）。

对于**第一点**，读题之后可以得到这样一个图：

![](https://cdn.luogu.com.cn/upload/image_hosting/5o5oiakb.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

如图所示，两边箭头表示水路，中间的线表示航线（方向待定）。于是我们就对图有了一个清晰的认识：两侧的节点相当于顺次有道路单向连接，中间有单向航线需要确定方向

对于**第二点**，我们尝试给出集合稍微形式一点的定义：

设左河岸和右河岸分别有 $n$ 个与 $m$ 个城市。

设所有节点组成的全集 $U=\{1,2,3,\ldots,n+m-1,n+m\}$

我们记 $x,y$ 不互相可达为 $x\nleftrightarrow y$

那么题目要求的集合为：

$S=\{x\in U|\forall y \in S ,x \neq y,x\nleftrightarrow y \}$(不规范，能理解就行，轻喷)

人话就是：任意两个城市均不连通（即互相可达）。

现在来想想：**如何构造这样的集合？**

**由果溯因**：假设所有的航线已经确定了方向，那么图就成了一个有向图。于是就可以想到有向图中的著名概念：**强联通分量**

因为每个强联通分量中的任意两个节点均联通，所以 **$S$ 中的任意两个元素均不在同一个强联通分量中**。

于是我们就可以在每个强联通分量中任取一个节点加入 $S$ 中。

为了让元素最多的集合的元素尽可能小，我们必须尽可能让每一个强联通分量更大。

现在的目标很明确了：**构造环使强联通分量尽可能大（即其个数尽可能少）**

题目理解与初步思路到此结束。

---

### 具体做法

考虑到河流的作用，我们对边进行排序，使一条边的 $x$ 从小到大，两条边 $x$ 相等时 $y$ 从大到小。

然后让尽可能小的 $y$ 连到尽可能大的 $x$（类似贪心的思想），从而尽可能地构造回去的路线。

（其实我感觉这个过程想象一个工厂流水线中途把产品回收重新过流程会更好理解）

剩下的就是 tarjan 模版求 SCC 个数了。

### code:

```cpp
#include<bits/stdc++.h>
using namespace std;
const int size=4e5+5;
int n,m,ecnt,tim,top,scc_cnt,dir[size];
int dfn[size],sta[size],low[size],ins[size];
vector<int> g[size];
struct edge{
	int x,y,id;
}e[size];
bool cmp(edge a,edge b)
	{ return a.x!=b.x?a.x<b.x:a.y>b.y; }//排序 
void tarjan(int u)
{
	sta[++top]=u; ins[u]=1;
	dfn[u]=low[u]=++tim;
	for(int i=0;i<g[u].size();i++)
	{
		int v=g[u][i];
		if(!dfn[v]) 
			tarjan(v) , low[u]=min(low[u],low[v]);
		else if(ins[v]) low[u]=min(low[u],dfn[v]);
	}
	if(low[u]==dfn[u])
	{
		scc_cnt++;
		int v;
		do{
			v=sta[top]; top--;
			ins[v]=0;
		}while(v!=u);
	}
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<n;i++)
		g[i].push_back(i+1);
	for(int i=1;i<m;i++)
		g[i+n].push_back(i+n+1); //把右河岸的点并入 
	scanf("%d",&ecnt);
	int x,y;
	for(int i=1;i<=ecnt;i++)
		scanf("%d%d",&e[i].x,&e[i].y), e[i].id=i;
	sort(e+1,e+1+ecnt,cmp);
	int hy=0;
	for(int i=1;i<=ecnt;i++)
	{
		if(e[i].y>hy)
		{
			g[e[i].y+n].push_back(e[i].x);
			hy=e[i].y; dir[e[i].id]=1;
		} 
		else g[e[i].x].push_back(e[i].y+n);
	}
	n+=m;
	for(int i=1;i<=n;i++)
		if(!dfn[i])tarjan(i);
	printf("%d\n",scc_cnt);
	for(int i=1;i<=ecnt;i++)
		printf("%d ",dir[i]);

	return 0;
}
```
