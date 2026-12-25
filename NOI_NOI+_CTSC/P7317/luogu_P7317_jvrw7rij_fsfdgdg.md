## 题解 P7317

### 题意简述

给定一个含 $N$ 个点，$M$ 条边的无向图，边有权值。现在你可以进行任意次操作，每次选定一个整数 $x$ 和一个边集 $S$，将 $S$ 中的所有边的权值异或上 $x$，使得最后图中每个环的边权异或和为 $0$。最小化操作次数并输出方案。

$N,M\leq 1e5$

### 前置知识

[线性基](https://www.luogu.com.cn/problem/P3812)

### 正文

首先套路地，我们可以求出原图的一棵生成树，此时所有非树边和其两个端点在树上的路径构成了一个环，原图中所有的环的权值都可以由若干个这样的环的权值异或得到（读者自证不难）。因此，现在问题转化为使所有这样的环权值为 $0$。

我们声称，**一定存在一种方案，使得只需修改非树边的权值即可**。

**证明**：首先对于每个环，都至多只需修改一次（将其对应非树边的权值异或上环的权值即可）。如果存在一种方案中修改了树边，则包含这条树边的所有环权值一定相同，此时如果不修改树边，修改它们的非树边，操作次数不变，假设得证。

现在我们可以求出若干条需要修改的边，此时直接将所有权值相同的边操作一次，可以得到 $26pts$ 的好成绩。

怎么回事呢？发现一个权值可以被拆分成若干个其他权值的异或和，此时即可减少操作次数。我们不难想到线性基，只有线性基的基底需要被操作，构造方案也是好构造的，可以详见代码。

时间复杂度 $O(n\log V)$。

（~~丑陋无比的~~）Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
struct node
{
	int id,to,w;
};
int n,m,dep[N],cnt,base[N];  //dep表示根节点到当前节点的路径异或和，base是线性基的基底 
bool vis[N],Vis[N];
map < int,vector<int> > H;  //需要修改的边 
vector <int> ans[N];  //答案 
vector <node> nex[N];  //vector存图 
void dfs(int x)
{
	vis[x]=true;
	for(node op:nex[x])
		if(!Vis[op.id])
		{
			Vis[op.id]=true;
			int y=op.to;
			if(vis[y]&&(op.w^dep[x]^dep[y]))  //只有异或和不为 0 时需要修改 
				H[op.w^dep[x]^dep[y]].push_back(op.id);
			if(!vis[y])
			{
				dep[y]=dep[x]^op.w;
				dfs(y);
			}
		}
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++)
	{
		int x,y,w;
		scanf("%d%d%d",&x,&y,&w);
		nex[x].push_back((node){i,y,w}); nex[y].push_back((node){i,x,w});
	}
	for(int i=1;i<=n;i++)
		if(!vis[i])
			dfs(i);
	for(pair < int,vector<int> > op:H)
		for(int i=30;i>=0;i--)
			if((op.first>>i)&1)
			{
				for(int j:op.second)
					ans[i].push_back(j);
				if(!base[i])
				{
					base[i]=op.first;
					++cnt;
					break;
				}
				op.first^=base[i];
			}
	printf("%d\n",cnt);
	for(int i=30;i>=0;i--)
		if(base[i])
		{
			printf("%d %d ",base[i],ans[i].size());
			for(int j:ans[i])
				printf("%d ",j);
			printf("\n");
		}
}
```
