首先，题目要求最小化答案，那么我们不妨**先计算答案的下界**以考虑其可行性。

设加了 $K$ 个新点，那么边数变为 $N+N-3+3K$，点数变为 $N+K$。

能构造出来两棵树，这给出 $2N+3K-3\ge 2(N+K-1)$，解得 $K\ge 1$，即**至少进行一次建设。**

随便画一张图尝试进行”一次建设“的构造，**注意现在图有 $(N+1)$ 个点。**

既然是构造两棵树，那么对于任意一个点，都要和两种颜色的边相连。

假如删去一个点，问题规模变小且与原问题“**同构**”，这启示我们进行**递归构造：**

**一个点在什么条件下可以直接删去**，从而获得子问题？

- 假如一个点**恰与两条**不同色的边相连，那么这个点就可删去；

**是否始终存在可以被删去的点？**

- 若不存在任何一点可以删去，则每个点的度数 $\ge 3$，故总边数  $\ge \dfrac{3(N+1)}{2}$，而事实上总边数 $= 2N-2$；因此需要满足 $N+1\le 4$；即当剩余点数多于 $4$ 时，这个过程始终可以进行下去。

而对于恰有 $4$ 个点的图（其应是一个四阶完全图）的构造是容易的。

**故递归构造的可行性得证。**

![](https://cdn.luogu.com.cn/upload/image_hosting/lemddj4i.png)

**代码实现方面：**

**建图**：找到一个三元环（三角形）是容易的，比如你可以找一条在图形内部连接点 $i-1,i+1$（对 $N$ 取模意义下） 的边。这种边显然一定存在。**注意 $n=3$ 时特判。**

**递归**：维护每个点的度数，假如度数为 $2$ 即可将其删去进行递归。对度数的维护是简单的，比如你暴力地可以使用 set 实现。

**终止**：假如不满足上述条件，拿出剩下的那 $4$ 个点直接构造即可。

时间复杂度 $\mathcal{O}(N \log N)$。
```cpp
#include"island.h"
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define mkp make_pair
#define fi first
#define se second
const int Mx=500005,p=998244353;
map<array<int,2>,bool>ed;
int deg[Mx];
set<int>e[Mx];
void construct_two_trees(int n,vector<int>U,vector<int>V){
	if(n==3){
		add_vertex(0,1,2);
		report({{0,1},{1,3},{3,2}});
   		report({{0,2},{0,3},{1,2}});
   		return;
	}
	set<pii>s;
	for(int i=0;i<n-3;i++){
		ed[{U[i],V[i]}]=ed[{V[i],U[i]}]=1;
		e[U[i]].insert(V[i]),e[V[i]].insert(U[i]);
		deg[U[i]]++,deg[V[i]]++;
	}
	for(int i=0;i<n;i++){
		deg[i]+=2;
		int u=(i+n-1)%n,v=(i+1)%n;
		e[u].insert(i),e[v].insert(i);
		e[i].insert(u),e[i].insert(v);
	}
	for(int i=0;i<n;i++){
		int u=(i+n-1)%n,v=(i+1)%n;
		if(ed[{u,v}]){
			add_vertex(u,i,v);
			e[u].insert(n),e[v].insert(n),e[i].insert(n);
			e[n].insert(u),e[n].insert(v),e[n].insert(i);
			deg[u]++,deg[v]++,deg[i]++,deg[n]+=3;
			break;
		}
	}
	for(int i=0;i<=n;i++) s.insert({deg[i],i});
	vector<array<int,2> >Red,Blue;
    while(!s.empty()&&(s.begin()->fi)==2){
    	int u=s.begin()->se;
    	s.erase(s.begin());
    	for(int v:e[u]) e[v].erase(u);
    	int x=*e[u].begin(),y=*e[u].rbegin();
    	Red.push_back({u,x}),Blue.push_back({u,y});
    	s.erase({deg[x],x}),s.erase({deg[y],y});
    	deg[x]--,deg[y]--;
    	s.insert({deg[x],x}),s.insert({deg[y],y});
    	e[u].clear();
	}
	int rem[4]={0},tot=0;
	for(pii _:s) rem[tot++]=_.se;
	Red.push_back({rem[0],rem[1]}),Red.push_back({rem[1],rem[3]}),Red.push_back({rem[3],rem[2]});
	Blue.push_back({rem[0],rem[2]}),Blue.push_back({rem[0],rem[3]}),Blue.push_back({rem[1],rem[2]});
    report(Red);
    report(Blue);
}
```
