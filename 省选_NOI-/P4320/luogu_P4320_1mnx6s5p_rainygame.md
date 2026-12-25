## 前言

终于会圆方树了，写篇题解纪念一下。感觉这种东西确实非常巧妙。

**前置知识：[点双连通分量](https://www.luogu.com.cn/problem/P8435)。**

### 定义

- 连通图：任意两个结点都可以相互到达的**无向图**。
- 割点：一张连通图中，如果删去一个点会导致图不连通，则这条边就称为**割点**。
- 点双连通图：一个**没有割点**的连通图。
- 点双连通分量：极大的点双连通子图。（以下简称“点双”）

## 算法过程

### 圆方树的定义

在圆方树中，原来的每个点对应一个**圆点**，每一个点双对应着一个**方点**。

对于每一个点双，新建一个方点，并对这个点双内的所有点连边，并把原来点双内的边删去（点双的性质：一条边最多属于一个点双）。

具体的可以看下面的图加深理解：

![](https://cdn.luogu.com.cn/upload/image_hosting/o9jgt0uo.png)

一些性质：

- 如果原图有 $n$ 个结点，那么圆方树的点数不会超过 $2n$。
- 当原图连通时圆方树才是树。否则若图有 $k$ 个连通分量，那么圆方**森林**呈一个由 $k$ 棵树形成森林。
- 一条边一定连接着一个圆点和一个方点。

**注意圆方森林需要谨慎考虑孤立点的情况！**（本题保证连通，不用考虑）

建立一颗圆方树也非常简单，删去对孤立点的特判之后，直接按照定义建树即可。代码如下：

```cpp
void tarjan(int x){
	dfn[x] = low[x] = ++cnt;
	st.push(x);
	for (auto i: e[x]){
		if (!dfn[i]){
			tarjan(i);
			low[x] = min(low[x], low[i]);
			if (low[i] == dfn[x]){
				++ssum;
				t[ssum].push_back(x);
				t[x].push_back(ssum);
				while (st.top() != i){
					t[st.top()].push_back(ssum);
					t[ssum].push_back(st.top());
					st.pop();
				}
				t[ssum].push_back(i);
				t[i].push_back(ssum);
				st.pop();
			}
		}else low[x] = min(low[x], dfn[i]);
	}
}
```

### 圆方树与本题的联系

说了这么多，所以圆方树到底有什么用？

我们可以发现方点和方点之间一定以一个圆点相连，且这个点一定是两点双之间的**割点**。

我们再次分析题目，发现题目就是在求 $(u,v)$ 之间的**割点**。

所以显而易见地，题目就是在求 $(u,v)$ 树上简单路径的圆点的个数。可以看出，在部分情况下，把无向连通图转化成圆方树可以更简单地解决问题（毕竟树有着更多地性质）。

因为起点和终点均为圆点，所以答案即为 $\lceil\dfrac{\texttt{简单路径长度}}{2}\rceil$。（和圆点相连的点必为方点，和方点相连的点必为圆点）

时间复杂度 $O(n+q \log n)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 500001

int n, m, q, u, v, cnt, ssum, res;
int id[MAXN<<1];
int dfn[MAXN], low[MAXN];
int dep[MAXN<<1], fa[MAXN<<1], top[MAXN<<1], siz[MAXN<<1], son[MAXN<<1];
vector<int> e[MAXN], t[MAXN<<1];
stack<int> st;

void tarjan(int x){
	dfn[x] = low[x] = ++cnt;
	st.push(x);
	for (auto i: e[x]){
		if (!dfn[i]){
			tarjan(i);
			low[x] = min(low[x], low[i]);
			if (low[i] == dfn[x]){
				++ssum;
				t[ssum].push_back(x);
				t[x].push_back(ssum);
				while (st.top() != i){
					t[st.top()].push_back(ssum);
					t[ssum].push_back(st.top());
					st.pop();
				}
				t[ssum].push_back(i);
				t[i].push_back(ssum);
				st.pop();
			}
		}else low[x] = min(low[x], dfn[i]);
	}
}

void dfs1(int x, int f){
	fa[x] = f;
	dep[x] = dep[f] + 1;
	siz[x] = 1;
	for (auto i: t[x]){
		if (i != f){
			dfs1(i, x);
			siz[x] += siz[i];
			if (siz[son[x]] < siz[i]) son[x] = i;
		}
	}
}

void dfs2(int x, int tp){
	top[x] = tp;
	if (!son[x]) return;
	dfs2(son[x], tp);
	for (auto i: t[x]){
		if (i != fa[x] && i != son[x]) dfs2(i, i);
	}
}

int LCA(int x, int y){
	while (top[x] != top[y]){
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		x = fa[top[x]];
	}
	if (dep[x] < dep[y]) return x;
	return y;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    
    cin >> n >> m;
    while (m--){
    	cin >> u >> v;
    	e[u].push_back(v);
    	e[v].push_back(u);
	}
	
	ssum = n;
	tarjan(1);
	dfs1(1, 0);
	dfs2(1, 1);
	
	cin >> q;
	while (q--){
		cin >> u >> v;
		cout << ((dep[u]+dep[v]-(dep[LCA(u, v)]<<1)+1)>>1) + 1 << '\n';
	}

    return 0;
}

```
