# 题解：P4716 【模板】最小树形图
## 定义
相信大家都学过最小生成树。它的定义是这样的：**无向图**中边权和最小的生成树。

而最小树形图的定义与它非常相似，它指的是**有向图**中边权和最小的生成树。

虽然无和有仅一字之差，但它们却有着极大的区别。~~（不然你猜为什么一个才评黄一个能评紫）~~

我们都知道，生成树是无根且无向的。也就是说，不管用哪个节点当成根，最后都不会影响结果。但树形图不同。在有向边中，方向被严格钦定，求解生成树不能只考虑有没有边连通，还必须考虑方向。换句话说，树形图是**有根且有向**的。一般地，规定最小树形图为以给定根出发的**外向树**。
## 求解
这里给出**朱刘算法**求解最小树形图。

它的思想很简单。本质上可以看做是**贪心 + 缩环**。

首先，对于每一个节点，我们可以先贪心地选择一条**权值最小的入边**（每个非根节点肯定只有一条入边）并加上它们的权值。那么最终的答案肯定严格不小于这些边的权值和。同时，我们也统计出了最小树形图存在的必要条件就是**除了根节点，每个节点都必须存在一个最小的入边**。这可以用来判定是否存在最小树形图。

接下来，首先就要找出当前图中的环。因为存在环就说明显然不能简单地选权值最小的入边。对于每一个节点 $i$，我们需要统计每一个节点的**最小入边对应的点** $pre_i$，这样可以便于沿着 $pre$ 链往前跳，停止的时候会出现三种情况：

1. 链直接跳回了根，说明当前节点不在环上，就是一条链。
2. 跳回了一个已被分配过环的节点，此时说明节点跳到了一个处理过的环，那么也可以不管。
3. 跳回了**本轮访问过的节点**，此时就说明一定出现了新环。

假如出现了第三种情况，那么就要开始标记新环的信息，也就是需要将刚刚那一次跳的过程中得出的所有节点全部标记为一个新环信息。

然后考虑缩环并重建图的过程。首先如果对上面每一个节点跳 $pre$ 的过程，都**没有出现新环**，就说明此时已经到头了，不需要再进行缩环，统计出来的权值和就是最小树形图的权值和。直接返回即可。

否则对于每一条边对应的两个节点 $u$, $v$（假设 $u \rightarrow v$）和它们之间的权值 $w$，我们找出这两个点所在的新环编号，然后在这两个新环编号对应的新节点之间连一条新边。

那么这条边的权值该取多少呢？现在可以看作需要将原本到 $v$ 的那条最小入边替换成 $u \rightarrow v$ 的边。假设在最开始的贪心过程中，我们统计出终点 $v$ 的最小入边边权是 $inw_v$，由于之前的过程中，我们提前加过了 $inw_v$，现在要将其变为 $w$，那么这条新边的边权就应该是 **$w - inw_v$**。

最后，再将缩完环以后的图再不停地走上述的过程直到不再出现新环，最后累积出来的总和就是最小树形图的权值。

```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios :: sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr)
using namespace std;;
constexpr int N = 1e3 + 91; 

struct Edge{ int u, v, w; };
vector<Edge> graph;
int inw[N], pre[N], ID[N], vis[N];
//最小入边的权值和编号，所在环编号 

int Edmonds(int n, int r){
	int res = 0;
	while(true){
		memset(inw, 0x3f, sizeof inw);
		memset(pre, -1, sizeof pre);
		
		for (auto e : graph){//找出最小入边 
			int u = e.u, v = e.v, w = e.w;
			if(u != v && w < inw[v]) pre[v] = u, inw[v] = w;
		}
		inw[r] = 0;//根节点的最小入边权肯定为0 
		for (int i = 1; i <= n; i++) if(i != r && inw[i] == 0x3f3f3f3f) return -1;//肯定有边到不了 
		
		//找环，分配ID 
		int cir = 0;//环的个数
		memset(ID, 0, sizeof ID);
		memset(vis, 0, sizeof vis);
		
		for (int i = 1; i <= n; i++){
			res += inw[i];
			int v = i;
			//沿着pre走直到走到根或已分配ID或发现环 
			while(vis[v] != i && !ID[v] && v != r) vis[v] = i, v = pre[v];
			if(v != r && ID[v] == 0){//发现新环 
				++cir;
				ID[v] = cir;
				for (int x = pre[v]; x != v; x = pre[x]) ID[x] = cir;
			}
		}
		
		if(!cir) break;//无环
		for (int i = 1; i <= n; i++) if(!ID[i]) ID[i] = ++cir;//不在环上节点分配独立ID
		vector<Edge> cur;
		for (auto & e : graph){
			int u = e.u, v = e.v, w = e.w;
			int uu = ID[u], vv = ID[v];
			if(uu == vv) continue;//跳过自环
			cur.push_back({uu, vv, w - inw[v]});//更新边权 
		}
		graph = cur;
		r = ID[r];
		n = cir;
	}
	return res;
}

signed main(){
	LoveCyrene;
	int n, m, r;
	cin >> n >> m >> r;
	for (int i = 1; i <= m; i++){
		int u, v, w;
		cin >> u >> v >> w;
		graph.push_back({u, v, w});
	}
	cout << Edmonds(n, r);
	return 0;
}
```
由于每一次迭代都会遍历一遍所有边，且最坏情况下，每次缩点只能缩掉一个点，也就是最多会进行 $O(节点数)$ 次迭代，因此朱刘算法的时间复杂度为 $O(V \times E)$。

除了朱刘算法，Tarjan 还研究出了一种使用并查集和可并堆的优化算法（DMST 算法）。DMST 算法的时间复杂度为 $O(E \times \operatorname{log}V)$，但实现较为复杂。~~由于作者不会因此~~感兴趣的读者可以下来后自行研究。

完结撒花！
