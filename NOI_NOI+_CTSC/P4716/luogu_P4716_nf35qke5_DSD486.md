好久没写题解了。

这篇题解讲的是 $O((n + m) \log m)$ 时间复杂度的朱刘算法。

[前置知识：可并堆](/problem/P3377)

----

有向图上的最小生成树（Directed Minimum Spanning Tree）称为最小树形图。

具体来说（也就是这道题），给定了一个有向图 $G=(V, E)$ 和指定根节点 $r$，求一棵以 $r$ 为根的包含所有顶点的有向生成树（每个非根节点恰好有一条入边），使得树上所有边的权值之和最小。

常用的算法是朱刘算法（也称 Edmonds 算法），可以在 $O(nm)$ 时间内解决此问题。

而且值得一提的是最小树形图在 NOI 大纲（2025 年修正版）中是 10 级算法。

~~但是我们模拟赛遇到了~~

~~而且是优化版的~~

---

一般朱刘算法的步骤是：

1. 为每个非根节点选择一条**权值最小的入边**；

2. 检查选择的边集是否存在**有向环**；

3. 如果无环，则已找到最小树形图；如果有环，将环缩为一个超级节点（缩点），并更新所有指向环内节点的边权：$w'(u \to v) = w(u \to v) - w(\text{in}[v])$，然后递归/循环处理。

这是非常朴实无华的，因为复杂度要求不高，全部暴力实现即可。

至于算法的正确性，它本质使用了反悔贪心的思想。感性理解的话，它每次都选择**增加贡献**最小的边权，那答案自然最小了。

考虑现在复杂度的瓶颈其实在**缩点与更新边权**。

---

现在我们要优化的是：缩点时，把一些点的入边全都合并到一个点上，且整体更新这些边的权值；还要支持快速查询这些边中的最小值。

合并集合本身看着非常难优化，但因为只用查询其中的最小值，有一个数据结构刚好能 $O(\log m)$ 做到这件事，并且完美支持全局打减法 Tag——它就是**可并堆**。

----

代码求解的部分还是要讲下的。

首先不是要判无解吗，这里有个非常好的技巧：

往图中加入 $n$ 条形如 $i \to (i \bmod n) + 1$ 的边，构成一个大环，边权设为极大的 $\text{INF}$。这里 $\text{INF}$ 的大小要求是**至少大于原图所有边的边权之和**。

这能保证无论原图怎样，加入这些边后整张图一定是强连通的，必然能求出最小树形图。

求出答案后，显然，如果最终的 $\text{Ans} \ge \text{INF}$，说明算法被迫选取了我们新加的虚拟边，也就意味着原图其实是无解的。

::::success[Code]

```cpp

#include <bits/stdc++.h>
#define int long long
#define PII pair < int , int >
#define x first
#define y second
using namespace std ;
const int N = 1e6 + 5 , inf = 1e10 + 5 ; 
int n , m , r ; 
int rt[N] ;  
struct LFT{
	int cnt = 0 , dis[N] = {-1} , val[N] , ls[N] , rs[N] , fr[N] , to[N] , tg[N] ; 
	int newnode(int u , int v , int w){
		int x = ++ cnt ; 
		fr[x] = u , to[x] = v , val[x] = w ; 
		dis[x] = ls[x] = rs[x] = tg[x] = 0 ; 
		return x ; 
	}
	void apply(int x , int add){
		if(!x) return ; 
		val[x] += add , tg[x] += add ; 
	}
	void pushdown(int x){
		if(x && tg[x]){
			apply(ls[x] , tg[x]) , apply(rs[x] , tg[x]) ; 
			tg[x] = 0 ; 
		}
	}
	int merge(int x , int y){
		if(!x || !y) return x | y ; 
		if(val[x] > val[y]) swap(x , y) ; // 小根堆
		pushdown(x) , pushdown(y) ; 
		rs[x] = merge(rs[x] , y) ; 
		if(dis[ls[x]] < dis[rs[x]]) swap(ls[x] , rs[x]) ; 
		dis[x] = dis[rs[x]] + 1 ; 
		return x ; 
	}
	int erase(int x){
		pushdown(x) ; 
		int nrt = merge(ls[x] , rs[x]) ; 
		val[x] = dis[x] = fr[x] = to[x] = 0 ; 
		return nrt ; 
	}
} h ; 
int stk[N] , top , vis[N] ; 
int fa[N] ; 
int find(int x){ return x == fa[x] ? x : fa[x] = find(fa[x]) ; }
signed main(){
//	freopen("data.in" , "r" , stdin) ;
//	freopen(".out" , "w" , stdout) ;
	ios::sync_with_stdio(0) ;
	cin.tie(0) ; cout.tie(0) ;
	cin >> n >> m >> r ; 
	for(int i = 1 , u , v , w ; i <= m ; i++){
		cin >> u >> v >> w ; 
		rt[v] = h.merge(rt[v] , h.newnode(u , v , w)) ; 
	}
	for(int i = 1 , u , v , w ; i <= n ; i++){
		u = i , v = i % n + 1 , w = inf ; 
		rt[v] = h.merge(rt[v] , h.newnode(u , v , w)) ; 
	}
	for(int i = 1 ; i <= n + m ; i++) fa[i] = i ; 
	stk[++ top] = r , vis[r] = 1 ; 
	int ans = 0 , cnt = n , x ; 
	while(x = rt[stk[top]]){
		int u = find(h.fr[x]) ; 
		if(u == stk[top]){
			rt[u] = h.erase(x) ; 
			continue ; 
		}
		if(!vis[u]){
			stk[++ top] = u , vis[u] = 1 ; 
			continue ; 
		}
		int p = ++ cnt ; 
		while(vis[u]){
			int v = stk[top --] ; 
			vis[v] = 0 , fa[v] = p ; 
			int val = h.val[rt[v]] ; 
			h.tg[rt[v]] -= val ; 
			ans += (find(h.to[rt[v]]) != find(r)) * val ; 
			rt[v] = h.erase(rt[v]) , rt[p] = h.merge(rt[p] , rt[v]) ; 
		}
		stk[++ top] = p , vis[p] = 1 ; 
	}
	cout << (ans >= inf ? -1 : ans) << '\n' ; 
    return 0 ;
}
/*

*/


```

::::

重点看 `main` 中的 `while` 循环。

我们用一个栈 `stk` 来维护一条当前的探索路径，用 `vis` 数组记录节点是否在当前的路径中。

注意这个 `rt[i]` 数组，记录的是 $i$ 的入边中，边权最小的边在左偏树中的编号。

流程是这样的：

1. 每次取出栈顶节点 `stk[top]` 的左偏树中的最小边。

2. 判掉自环。注意这种情况是可能出现的，一些比较劣的在我们缩的点中的边，在缩点之后，可能会被访问到。

3. 加点。

4. 处理环，每找到环上的一个点就打边权标记，合并入边，计算答案。这里注意对于包含根的环，我们是不需要计算答案的，因为显然根只能有出度。而且既然成环，说明根有入边了，那么只需把这个边删掉就行，也就是不计算其边权。

---

我知道的洛谷最小树形图的题目只有：[P2792 [JSOI2008] 小店购物](/problem/P2792)。

然后我可能对于实现还是有很多没讲清楚，读者可以问下 AI。
