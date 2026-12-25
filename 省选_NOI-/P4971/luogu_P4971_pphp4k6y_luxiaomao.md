## 左偏树解法

这道题没有很大的思维难度，虽然说是道板子题但是仍有许多需要注意的地方。（~~我是不会告诉你我一道水题调了两小时的~~）

本题解主要补充数据更新后目前题解区的不足。

## 分析

题意似乎很花里胡哨，但其实就是要你写一个能实现以下功能的数据结构：

- 合并两个集合。

- 查询一个集合中的最大值。

- 将任意一个点（不一定是它所在集合中的最大值）修改权值。

**合并功能**我们可以采用并查集，**最值查询功能**我们可以采用堆，那么不难看出我们要写一个**可并堆**，这篇题解使用左偏树，因为左偏树码量不会特别大，而且也贴合题目标签哈哈哈~

## 实现

首先是左偏树经典的合并：

```cpp
int merge(int x,int y)
{
	if(!x || !y)return x + y;
	if(v[x] < v[y] || (v[x] == v[y] && x > y))swap(x,y);
	r[x] = merge(r[x],y);
	if(d[l[x]] < d[r[x]])swap(l[x],r[x]);
	d[x] = d[r[x]] + 1;
	fa[x] = fa[l[x]] = fa[r[x]] = x;
	return x;
}
```

接下来是本题的一个重点了（pia 黑板！）：与洛谷的模板题不同，本题要求修改权值或者删除的节点**不保证是它所在集合中的最大值**。

**PS：因为本题要构造大根堆，所以删除一个节点实际上相当于把它的权值改为 0 再重新合并进去，这样它就成为了一个“死点”，实现了删除效果。**

删除功能的流程：记要删除的节点为 $x$。先把 $x$ 的左右儿子拆分出来成为独立的集合，再把 $x$ 置为“死点”，然后**合并三个集合：原来 $x$ 的左儿子，原来 $x$ 的右儿子，原来 $x$ 的根节点**。这样你就会发现我们把 $x$ 节点从原来的集合中“拆”了出来并且不会影响到同集合中的其他节点。

请看具体的代码实现。

```cpp
void del(int x)
{
	int L = l[x],R = r[x];
	fa[L] = L,fa[R] = R,l[x] = r[x] = d[x] = 0;
	merge(find(x),merge(L,R));
}
```

## Code Time

你们最爱的环节来啦~

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

int t,w,k;
int n,m;

int d[2000005],l[2000005],r[2000005],fa[2000005];
int v[2000005];
bool vis[2000005];

int find(int x){return fa[x]==x ? x : fa[x]=find(fa[x]);}
int merge(int x,int y)
{
	if(!x || !y)return x + y;
	if(v[x] < v[y] || (v[x] == v[y] && x > y))swap(x,y);
	r[x] = merge(r[x],y);
	if(d[l[x]] < d[r[x]])swap(l[x],r[x]);
	d[x] = d[r[x]] + 1;
	fa[x] = fa[l[x]] = fa[r[x]] = x;
	return x;
}
void del(int x)
{
	int L = l[x],R = r[x];
	fa[L] = L,fa[R] = R,l[x] = r[x] = d[x] = 0;
	merge(find(x),merge(L,R));
}

signed main()
{
	scanf("%lld%lld%lld",&t,&w,&k);
	while(t--)
	{
		fa[0] = l[0] = r[0] = 0,d[0] = -1;
		memset(vis,0,sizeof(vis));
		scanf("%lld%lld",&n,&m);
		for(int i = 1;i <= n;i++)
		{
			scanf("%lld",&v[i]);
			fa[i] = i;
			d[i] = l[i] = r[i] = 0;
		}
		while(m--)
		{
			int o,x,y;
			scanf("%lld%lld",&o,&x);
			if(o == 2)
			{
				v[x] = 0;
				del(x);
			}
			else if(o == 3)
			{
				scanf("%lld",&y);
				x = find(x);
				v[x] -= min(v[x],y);
				del(x);
			}
			else
			{
				scanf("%lld",&y);
				x = find(x),y = find(y);
				if(x != y)merge(x,y);
			}
		}
		int maxx = 0,sum = 0;
		for(int i = 1;i <= n;i++)
		{
			int x = find(i);
			if(vis[x])continue;
			vis[x] = 1;
			sum += v[x];
			maxx = max(maxx,v[x]);
		}
		if(w == 2)sum -= maxx;
		if(w == 3)sum += maxx;
		if(sum == 0)printf("Gensokyo 0\n");
		else if(sum > k)printf("Hell %lld\n",sum);
		else printf("Heaven %lld\n",sum);
	}
	return 0;
}
```

未压行 83 行的码量，以及个人觉得还算易读的码风 QAQ。

如果大家有问题欢迎私信我呀，感谢支持~
