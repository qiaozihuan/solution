~~一周了，终于是切出来了。~~
## 正文
首先，我们发现当 $k=0$ 时这就是一道很简单的拓扑排序，只是在每次选入度为 $0$ 的点的时候要选当前最小的那个罢了，用优先队列就行了。

我们固定每次处理只输出一个点，就是我们要让当前输出的点尽可能大，如果当前有 $num$ 个入度为 $0$ 的点，当前可加边数量为 $k$。我们分类讨论，如果 $k\ge num-1$ 说明可以保证当前输出的点为最大，否则输出当前第 $k+1$ 大的。

可是那些被连出去的边怎么办呢？相比各位有很多想法，我当时也是，这里先给出一个图。

对于该图 $n=6,m=4,k=2$。![](https://cdn.luogu.com.cn/upload/image_hosting/w3oy5eka.png)

```
6 4 2
5 4
4 6
6 2
2 1
```
答案应该是。
```
5 4 6 3 2 1
2
6 3
3 2（这里有Special Judge）
```
然后发现按照上述做法，$3$ 在和 $5$ 最开始的时候就被排除了，我们是怎么确定在和 $2$ 的时候再加进来呢?

这里我们发现，因为有些点被排除之后的具体连边不能立刻确定，而有要使当前的点最大，我们将所有的点存入一个数据结构，可以满足快速加入和找出，删除最大值，这里我用的是大根堆（优先队列）。

然后对于一次操作，在 $k\ge num-1$ 的时候。我们不单单直接输出最大的点，将其他的点加入上述点优先队列，还要考虑是否比优先队列的点大，如果没有**优先队列中最大**的大那么就也将当前最大点加入优先队列。当剩余所有的点都在优先队列里面的时候就可以依次输出了。

我们发现，加入优先队列的点可以保证一定被至少一个边连向（在入队点时候 $k$ 就减一了），那么在输出该点的时候就可以**从上一个输出的点连一条边连向它**，这样就可以解决不知道该连那里合适了。

正确代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int n,m,k,ind[N];
vector<int>G[N];
priority_queue<int> pq;
priority_queue<int, vector<int>, greater<int>> q;
vector<pair<int,int> >ans;
void f(int lst)
{
	for(auto v:G[lst])
	{
		ind[v]--;
		if(ind[v]==0)
		{
			q.push(v);
		}
	}
}
int lst,num;
int main()
{
	cin>>n>>m>>k;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		G[u].push_back(v);
		ind[v]++;
	}
	for(int i=1;i<=n;i++)
	{
		if(ind[i]==0)
		{
			q.push(i);
		}
	}
	for(int i=1;i<=n;i++)
	{
		while(q.size() && k)
		{
            int x=q.top(),y=-1;
            if((pq.size() && q.top()>pq.top() && q.size()==1) || (pq.size()==0 && q.size()==1)) break;//说明当前队列剩余的点是最大的且不需要优化的点
			pq.push(q.top());
			q.pop();
			k--;//不要写到判断里面！不要写到判断里面！不要写到判断里面！

		}
		if(q.size())//当前队列有剩余点说明队列中的剩余点是不需要进行连边优化点
		{
			cout<<q.top()<<" ";
			lst=q.top();
			q.pop();
		}
		else//否则说明优先队列最大的点应该是我们要的点
		{
			cout<<pq.top()<<" ";
            ans.push_back({lst,pq.top()});
			lst=pq.top();
			pq.pop();
		}
		f(lst);
	}
	
	cout<<"\n"<<ans.size()<<"\n";
	for(auto v:ans)
	{
		cout<<v.first<<" "<<v.second<<"\n";
	}
    return 0;
}
```
## 后记
重构是一个好东西！不要怕重构。
