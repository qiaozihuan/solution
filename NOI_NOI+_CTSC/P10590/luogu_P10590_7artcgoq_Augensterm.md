# 洛谷 P10590
## 分块+BFS
看到这道题，首先想到纯 BFS，一看数据直接 ~~T 到姥姥家~~。   



### 解题思路
这道题目的数据范围又大，区间操作很明显，而且似乎线段树和树状数组又不好处理这道题目，所以我们只好运用大块维护，小块枚举的分块思想了。

首先我们得到的条件是：质量 $\le$ 磁力，距离 $\le$ 吸引半径。

既然如此的话，我们不妨先把这 $n$ 块磁铁石按照质量排序，分成 $\sqrt{n}$ 段，然后在每一段的内部，再按照距离排序。

我们可以开一个队列，这个队列刚开始只有赠送磁石，那么每次我们就可以取出队头，然后将队头可以吸引的磁石统统存储入队列之中即可。然后因为每一段内部已经按照距离排好序了。

设队头磁铁石为 $H$，那么必然存在一个 $K$，满足以下这些性质：


---


1. 第 $1 \sim K-1$ 段中所有的磁石质量都不大于 $H$ 的磁力。
2. 第 $K+1$ 段之后的磁铁石质量都不大于 $H$ 的磁力。


---



所以来说 $1 \sim K-1$ 段中与 $(x _ {0} ^ {}$,$y _ {0} ^ {})$ 距离小于 $H$ 的必定是处于每段的开头。

每段设一个上次因距离原因截止的标记 $P _ {i} ^ {}$，那么我们从左往右数，发现如果无法吸引过来了，那么下一次我们直接把这段的开头位置移到这个无法吸引的位置 $P _ {i} ^ {}$。  

其实这里排序的时候先排距离还是先排重量都可以，先排距离的话，每段按重量排序这样这里的 $P _ {i} ^ {}$ 就表示第一个不满足重量的位置。

下面的代码就是先总的按距离排序，内部再按重量排序的。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e5;
typedef long long LL;

struct Node
{
	LL d,r;//距离和吸引半径 
	LL m,p;//重量和磁力 
}a[N];
LL D[N],x_0,y_0,L[N],R[N],n,tot,l,r,p,x,y;
bool v[N];//标记数组防止重复入队 
queue<LL>q;
bool cmp_d(Node a,Node b)//距离排序 
{
	return a.d<b.d;
}
bool cmp_m(Node a,Node b)//重量排序 
{
	return a.m<b.m;
}
int bfs()
{
	int ans=0;
	q.push(0);
	while(q.size())
	{
		auto T=q.front();q.pop();
		auto now=a[T].r,p=a[T].p;//now为磁石控制的有效距离，p为磁石能吸动的重量
		for(LL i=1;i<=tot;i++)
		{
			if(D[i]>now)//不是全都满足距离<当前的now的段就要根据距离筛选
			{
				for(LL j=L[i];j<=R[i];j++)
				{
					if(!v[j]&&a[j].d <=now&&a[j].m<=p)//满足的 
					{
						ans++;q.push(j);v[j]=true;
					}
				}
				break;;//这一段的最大距离已经大于now,那么后面所有段的距离都大于now跳出循环
			}
			while(L[i]<=R[i]&&a[L[i]].m <=p)//扫描连续的一段直到重量不满足
			{
				if(!v[L[i]])
				{
					q.push(L[i]);ans++;
				}
				++L[i];//最后把该段的已经入队元素放弃，把左指针移到第一个不能入队的位置
			}
		}
	}
	return ans;
}
int main()
{
	scanf("%lld%lld%lld%lld%lld",&x_0,&y_0,&a[0].p,&a[0].r ,&n);
	a[0].r*=a[0].r;//比较时直接拿平方比较，避免失真 
	for(int i=1;i<=n;i++)
	{
		scanf("%lld%lld%lld%lld%lld",&x,&y,&a[i].m,&a[i].p ,&a[i].r );
		a[i].r*=a[i].r ;
		a[i].d =(x-x_0)*(x-x_0)+(y-y_0)*(y-y_0);
	}
	sort(a+1,a+n+1,cmp_d);
	int w=sqrt(n);
	for(LL i=1;i<=n;i+=w)
	{
		L[++tot]=i;//段的左边界 
		if(n<i+w-1)
			R[tot]=n;
		else
			R[tot]=i+w-1;
		//R[tot]=min(n,i+w-1);原谅我c++版本太低 
		D[tot]=a[R[tot]].d ;
		sort(a+L[tot],a+R[tot]+1,cmp_m);//段内按重量排序 
	}
	printf("%d\n",bfs());
	return 0;
}

```
2024-08-07 16:57 一稿被打回，已删除逗号后多余空格。
