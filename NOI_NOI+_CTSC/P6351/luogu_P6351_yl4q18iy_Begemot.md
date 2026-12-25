**本题解介绍的做法不需要会 LCT、树链剖分、线段树等技术，只要会并查集即可。**

首先正难则反转化一下，把删边变成加边。

询问 $x,y$ 之间是否有两条完全不同的路径等价于询问 $x,y$ 是否在一个边双连通分量中。

割边连接不同的边双连通分量，如果把每个边双连通分量缩成一个点，图上只保留为割边的边，那么图将被转化成一个无环图（森林）。

我们从删到最后的图开始，一步一步加边，对于每次加的边 $(a,b)$:

- 如果 $a$ 和 $b$ 已经位于同一个双连通分量中了

  那么不会有任何变化。
  
- 如果 $a$ 和 $b$ 位于不同的双连通分量中，且缩点后位于不同的树上

  那么 $(a,b)$ 就是一个新的割边，而且两棵树被合并成一颗。
  
- 如果 $a$ 和 $b$ 位于不同的双连通分量中，但是缩点后位于同一颗树上

  那么 $(a,b)$ 和一些旧的割边一起形成了一个环，生成的环要被压缩成一个新的双连通分量。

那么用什么结构来维护森林呢？答案是并查集即可，我们来看看对于每个操作在并查集上如何维护：

- 检查两个顶点是否位于同一个树/双连通分量中，普通并查集查找就可以了

- 合并两颗树，因为有可能 $(a,b)$ 都不是树的根，所以要让两棵树中的一颗换根。

  然而把一棵树的根从 $u$ 换到 $v$ 需要访问从 $u$ 到 $v$ 路径上的所有点，把他们的父亲重新定义到相反的方向，而且并查集的祖先也要更改。

  因此换根的时间复杂度估计是 $O(h)$，$h$ 是树的高度，更糟糕的估计是 $O(size)$，$size$ 是树的大小。

  我们用一种标准技术处理，每次合并，给较小的树换根。最坏的情况是两个大小相同的树合并，但这种合并每次生成一个大小两倍的新树，不会发生很多次。

  总的成本用递归表示：

   $$ T(n) = \max_{k = 1 \ldots n-1} \left\{ T(k) + T(n - k) + O(\min(k, n - k))\right\} $$ 

  $T(n)$ 是生成一个大小为 $n$ 的新树所需要的操作，大小为 $n$ 的新树可以由大小为 $k$ 的树和大小为 $n-k$ 的树合并形成。这个递归是有解的：$T(n) = O(n\log n)$。

  我们要额外维护每棵树的大小，不过这很简单。
  
- 找到加边 $(a,b)$ 形成的环，首先我们要找到 $LCA(a,b)$，因为这个环包括从 $a$ 到 LCA，从 LCA 到 $b$，再从 $b$ 到 $a$。

  找到环后，我们要遍历环，把环压缩成一个点，由于这一步复杂度和环的长度成正比，所以求 LCA 就没必要倍增了，直接朴素求，也是和环的长度成正比。

- 在树中添加环压缩后的新点，压缩要满足树的结构不会变化，所有的父亲指针和两个并查集仍然正确。

  最简单的方法就是把所有点压缩到 LCA 上，LCA 是最高的节点，所以它的父亲指针不变，而在维护双连通分量的并查集中，环中所有的点都指向 LCA。

  为了方便，我们没有按秩合并优化，所以每次询问时间复杂度是 $O(\log n)$，如果用了按秩合并，就能分摊到 $O(1)$，不过这样麻烦一点，需要按秩相应的分配父亲指针。

代码：

```cpp
#include <iostream>
#include <vector>
#include <set>
#include <algorithm>
const int MAXN = 2e5 + 5;
using namespace std;
struct Query {
	char opr;
	int x, y;
} query[MAXN];
struct Edge {
	int x, y;
} edge[MAXN];
set<pair<int, int>> s;
int n, m, q, last_visit[MAXN], lca_iteration, dsu_2ecc[MAXN], dsu_tree[MAXN], tree_sz[MAXN], par[MAXN];
vector<string> res;
vector<int> adj[MAXN];
int find_2ecc(int v) {
	if (v == -1) return -1;
	return dsu_2ecc[v] == v ? v : dsu_2ecc[v] = find_2ecc(dsu_2ecc[v]);
}
int find_tree(int v) {
	v = find_2ecc(v);
	return dsu_tree[v] == v ? v : dsu_tree[v] = find_tree(dsu_tree[v]);
}
void init() {
	for (int i = 1; i <= n; ++i) {
		dsu_2ecc[i] = dsu_tree[i] = i;
		tree_sz[i] = 1;
		par[i] = -1;
	}
}
void change_rt(int v) {
	int root = v;
	int child = -1;
	while (v != -1) {
		int p = find_2ecc(par[v]);
		dsu_tree[v] = root;
		par[v] = child;
		child = v;
		v = p;
	}
	tree_sz[root] = tree_sz[child];
}
void merge_cycle(int a, int b) {
    ++lca_iteration;
    vector<int> path_a, path_b;
    int lca = -1;
    while (lca == -1) {
    	if (a != -1) {
    		a = find_2ecc(a);
    		path_a.push_back(a);
    		if (last_visit[a] == lca_iteration) {
    			lca = a;
    			break;
    		}
    		last_visit[a] = lca_iteration;
    		a = par[a];
    	}
    	if (b != -1) {
        	b = find_2ecc(b);
    		path_b.push_back(b);
    		if (last_visit[b] == lca_iteration) {
    			lca = b;
    			break;
    		}
    		last_visit[b] = lca_iteration;
    		b = par[b];		
    	}
    }
    for (int v : path_a) {
    	dsu_2ecc[v] = lca;
    	if (v == lca) break;
    }
    for (int v : path_b) {
    	dsu_2ecc[v] = lca;
    	if (v == lca) break;
    }
}
void add_edge(int a, int b) {
	a = find_2ecc(a), b = find_2ecc(b);
	if (a == b) return;
	int tree_a = find_tree(a), tree_b = find_tree(b);
	if (tree_a != tree_b) {
		if (tree_sz[tree_a] < tree_sz[tree_b]) {
			swap(a, b);
			swap(tree_a, tree_b);
		}
		change_rt(b);
		par[b] = dsu_tree[b] = a;
		tree_sz[tree_a] += tree_sz[b];
	} else {
		merge_cycle(a, b);
	}
}
int main() {
	ios::sync_with_stdio(false);
	cin >> n >> m >> q;
	init();
	for (int i = 1; i <= m; ++i) {
		cin >> edge[i].x >> edge[i].y;
		if (edge[i].x > edge[i].y) swap(edge[i].x, edge[i].y);
	}
	for (int i = 1; i <= q; ++i) {
		cin >> query[i].opr >> query[i].x >> query[i].y;
		if (query[i].x > query[i].y) swap(query[i].x, query[i].y);
		if (query[i].opr == 'Z') {
			s.insert({ query[i].x, query[i].y });
		}
	}
	for (int i = 1; i <= m; ++i) {
		if (s.count({ edge[i].x, edge[i].y })) continue;
		add_edge(edge[i].x, edge[i].y);
	}
	for (int i = q; i >= 1; --i) {
		if (query[i].opr == 'Z') {
			add_edge(query[i].x, query[i].y);
		} else {
			res.push_back(find_2ecc(query[i].x) == find_2ecc(query[i].y) ? "TAK" : "NIE");
		}
	}
	reverse(res.begin(), res.end());
	for (string ele : res) cout << ele << endl;
	return 0;
}
```
