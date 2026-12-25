## 题解报告

首先这道题是可以想到暴力做法的，就是对于每个出边都匹配上一个入边，然后合成一条新的边，这样建出来的图是 $\cal O(m^2)$ 的，显然是过不了的。那么就要考虑优化建图了。

那么怎么优化呢？这是一个最为关键的问题，我先给出建图方式，再进行证明。

```cpp
for (int i=1;i<=m;i++){
	int a,b,c;cin>>a>>b>>c;
	mp[a].push_back({b,c,++cnt});
	mp[b].push_back({a,c,++cnt});
}
```

事先声明：接下来所新建的图的点指的是原图中的边的编号（可以在输入的时候就对边进行编号），同时所建的边皆为有向边。

1. 建立超级源点 $s$ 和超级汇点 $t$，鉴于后面会建反边，因此可以考虑设 $s=0$ 且 $t=1$。

   ```cpp
   s=0,t=1;
   ```

2. 超级源点连向所有从 $1$ 出发的边，权值为原图权值；对于所有结束于 $n$ 的边，皆连向超级汇点连边，权值亦为原图权值。

   ```cpp
   for (Node v:mp[1])G[0].push_back({v.id,v.w});
   for (Node v:mp[n])G[v.id^1].push_back({t,v.w});
   ```

3. **所有的边**皆建反边，同时边权保持不变。

   ```cpp
   for (int i=1;i<=n;i++)for (Node v:mp[i])G[v.id].push_back({v.id^1,v.w});
   ```

4. 将一个点出发的所有边按照边权排序，对于排序后相邻的两条边 $i$ 与 $i+1$，从 $i$ 向 $i+1$ 连权值为 $w_{i+1}−w_i$ 的边，从 $i+1$ 向 $i$ 连权值为 $0$ 的边。

   ```cpp
   for (int i=1;i<=n;i++){
   	if (mp[i].empty())continue;
   	sort(mp[i].begin(),mp[i].end(),cmp);
   	int len=mp[i].size()-1;
   	for (int j=0;j<len;j++){
   		int u=mp[i][j].id,v=mp[i][j+1].id,w1=mp[i][j].w,w2=mp[i][j+1].w;
   		G[u].push_back({v,w2-w1});
   		G[v].push_back({u,0});
   	}
   }
   ```

这样建完图之后直接跑最短路就可以了。我先把代码给出来，如果你想直接抄，你就可以不往下看了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long 
const int INF=1e5+10;

int n,m,cnt=1,s,t;
struct Node{int u,w,id;};
struct Pair{
	int u,w;
	bool operator <(const Pair a1)const{
		return a1.w<w;
	}
};
vector<Pair> G[INF<<2];
vector<Node> mp[INF];

bool cmp(const Node a1,const Node a2){return a1.w<a2.w;}
int dis[INF<<2];
bool book[INF<<2];
void dij(int st){
	priority_queue<Pair> q;
	memset(dis,0x3f,sizeof(dis));
	dis[st]=0;
	q.push({st,0});
	while (!q.empty()){
		int u=q.top().u;q.pop();
		if (book[u])continue;
		book[u]=1;
		for (Pair v:G[u]){
			if (dis[v.u]>dis[u]+v.w){
				dis[v.u]=dis[u]+v.w;
				q.push({v.u,dis[v.u]});
			}
		}
	}
}
signed main(){
	cin>>n>>m;
	for (int i=1;i<=m;i++){
		int a,b,c;cin>>a>>b>>c;
		mp[a].push_back({b,c,++cnt});
		mp[b].push_back({a,c,++cnt});
	}
	s=0,t=1;
	for (Node v:mp[1])G[0].push_back({v.id,v.w});
	for (Node v:mp[n])G[v.id^1].push_back({t,v.w});
	for (int i=1;i<=n;i++)for (Node v:mp[i])G[v.id].push_back({v.id^1,v.w});
	for (int i=1;i<=n;i++){
		if (mp[i].empty())continue;
		sort(mp[i].begin(),mp[i].end(),cmp);
		int len=mp[i].size()-1;
		for (int j=0;j<len;j++){
			int u=mp[i][j].id,v=mp[i][j+1].id,w1=mp[i][j].w,w2=mp[i][j+1].w;
			G[u].push_back({v,w2-w1});
			G[v].push_back({u,0});
		}
	}
	dij(s);
	cout<<dis[t];
	return 0;
}
```

---

然后我们就要思考这个为什么是正确的了。

### 正确性证明

为证明该构造方法的正确性，我们需说明：在所建立的新图中，从超级源点到超级汇点的最短路长度，恰等于原图中从点 $1$ 到点 $n$ 的最小代价。

---

对原图 $G=(V,E)$，其中每条无向边 $(u,v,c)$ 具有权值 $c$。
根据题意，路径的总代价定义如下：

- 起点的代价为离开起点的边权；
- 终点的代价为进入终点的边权；
- 对于路径上其余顶点，经过该点的代价为**进入和离开该点的两条边的权值中的较大者**。

为此，将原图转化为如下的新图 $G′=(V′,E′)$：

1. 对每条无向边 $(u,v,c)$，建立两个**有向边节点** $e_{u\to v}$ 与 $e_{v\to u}$，均带权值 $c$。

2. 建立超级源点 $S$ 与超级汇点 $T$：

   - 对所有与点 $1$ 相连的边 $(1,x,c)$，从 $S$ 向 $e_{1\to x}$ 连接一条权为 $c$ 的有向边；
   - 对所有与点 $n$ 相连的边 $(y,n,c)$，从 $e_{y\to n}$ 向 $T$ 连接一条权为 $c$ 的有向边。

3. 对于原图中每个顶点 $v$，设其相连的所有有向边节点为&#x20;

   $w_1,w_2,\dots,w_k$

   &#x20;对应的边权依次为&#x20;

   $t_1\le t_2\le\dots\le t_k$

   &#x20;在新图中依次连边：

   $w_{i-1}\to w_i,\quad \text{权值 } t_i-t_{i-1}; \quad w_i\to w_{i-1},\quad \text{权值 } 0 \quad (i=2,3,\dots,k)$

该结构保证：在顶点 $v$ 内部，任意两个相连的有向边节点间的最短路径费用

$\text{cost}(w_i,w_j)=\max(t_i,t_j)-t_i$

从而在通过该顶点时能体现“进入与离开边权的较大值”。

---

设原图中从 $1$ 到 $n$ 的一条合法路径为

$E=(e_1,e_2,\dots,e_\ell)$

其中第 $i$ 条边的权值为 $w_i$。

根据题意，该路径的总代价为：

$\text{Cost}_{\text{orig}} = w_1 + \sum_{i=2}^{\ell}\max(w_{i-1},w_i)$

我们在新图中对应地构造路径：

$S \to e_1 \to e_2 \to \cdots \to e_\ell \to T$

其中：

- 边 $S\to e_1$ 权值为 $w_1$；

- 边 $e_\ell\to T$ 权值为 $w_\ell$；

- 在任意相邻的两条边 $e_{i-1}$ 与 $e_i$ 之间，经过共同顶点的代价为：

  $\Delta(w_{i-1}\to w_i) = \begin{cases} 0, & w_{i-1}\ge w_i,\\ w_i-w_{i-1}, & w_{i-1}<w_i. \end{cases}$

于是，新图中该路径的总代价为：

$\begin{aligned} \text{Cost}_{\text{new}} &= w_1 + \sum_{i=2}^{\ell}\Delta(w_{i-1}\to w_i) + w_\ell \\ &= w_1 + \sum_{i=2}^{\ell}(\max(w_{i-1},w_i)-w_{i-1}) + w_\ell\\ &= w_1 + \sum_{i=2}^{\ell}\max(w_{i-1},w_i) - \sum_{i=1}^{\ell-1}w_i + w_\ell\\ &= w_1 + \sum_{i=2}^{\ell}\max(w_{i-1},w_i). \end{aligned}$

由此可见：

$\text{Cost}_{\text{new}} = \text{Cost}_{\text{orig}}$

即在两图之间存在严格的代价保持对应关系。

---

反向方向同样成立：新图中任意一条从 $S$ 到 $T$ 的路径，必然对应于原图中一条从 $1$ 到 $n$ 的可行路径。因为在 $G′$ 中，只有当两个有向边节点共用一个原顶点时才有边相连，故新图中的路径恰对应于在原图中连续经过的边序列。
并且由于代价等价，对应路径的总费用完全一致。

因此，原问题中从 $1$ 到 $n$ 的最小代价，恰等于新图中从 $S$ 到 $T$ 的最短路径长度。

---

新图中节点数为 $2m + 2$，每个顶点内部的边数量为其度数的线性级别，总边数为 $\cal O(m)$。
经一次按度数排序（总复杂度 $\cal O(m\log m)$）后，利用 Dijkstra 算法即可在 $\cal O(m\log n)$ 时间内求出最短路。
故整体算法在题目约束下可以高效运行。

---

综上所述，通过将原图中的边转化为节点，并在各顶点内部建立按边权排序的有向链结构，能够在新图中准确地模拟“经过顶点时取两条边权较大值”的代价定义。
因此，在新图上求超级源 $S$ 到超级汇 $T$ 的最短路长度，**等价于**原题中从点 $1$ 到点 $n$ 的最小代价，构造方法正确无误。

那么证明就愉快的结束了！能看完的全部都是大佬啊！！！
