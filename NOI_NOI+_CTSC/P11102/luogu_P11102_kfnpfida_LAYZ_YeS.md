# 前言

看不懂题解区的巧妙线性做法的蒟蒻胡出来的一个根号做法，喜提最劣解。

# Step1

假设当前叉车在 $ u $ 点，并且携带着货物，那接下来它一定会这么走：

1. 把货物放到与 $ u $ 相邻的点 $ v $。
2. 在不经过 $ v $ 的情况下走到一个与 $ v $ 相邻的点 $ w $。
3. 再次拿起货物，此时叉车在 $ w $ 点，并且携带着货物。

我们称从 $ u $ 到 $ w $ 的过程为一步。如果你做过推箱子那题不难发现：$ u $ 和 $ w $ 一定位于同一个点双中，并且这个条件是充要的。换言之，对于同一个点双的一对点，如果它们存在一个共同的邻居，那么它们能一步走到。容易证明，如果不满足以上条件，则不能一步走到。

到这里，建出新图，就得到了 $ O(n ^ 2) $ 做法。一个很 trival 的优化是对每个点 $ u $ 建立虚点 $ x $。把 $ u $ 的所有邻居往 $ x $ 连边得到的图，和刚才的图完全等价，且边数是 $ O(n) $。

需要特别注意的是一个点不一定只属于一个点双，如果一个点属于不同的点双，那么对于每个点双我们都要一个不同的虚点。（因为上面的分析要求 $ u $ 和 $ w $ 在同一个点双）

# Step2

如果你觉得这道题已经结束，那就大错特错了。因为朴素的实现（如下）会把一个点遍历多次，遇到菊花图就直接爆了。

```cpp
N = n;
for (int i = 1; i <= BCC; ++i) {
	for (int j = 0; j < bel[i].size(); ++j) Is[ bel[i][j] ] = 1;
	for (int j = 0; j < bel[i].size(); ++j) {
		int u = bel[i][j];
		++N;
		for (int k = head[u]; k; k = e[k].next) {
			int v = e[k].to;
			if ( !Is[v] ) continue;
			AddNewEdge(v, N);
			AddNewEdge(N, v);
		}
	}
	for (int j = 0; j < bel[i].size(); ++j) Is[ bel[i][j] ] = 0;
}
```

一些大佬们到这里使用了一些很牛的[线性做法](https://www.luogu.com.cn/article/9aczjpg3)，但正如前言所说，我将给出一个更简单好想容易实现的做法。具体的，我们考虑根号分治。

1. 如果一个点不是割点，那么它只会属于一个点双，直接暴力遍历边集。
2. 否则，我们运用根号分治的想法，设当前的点双大小为 $ S $，如果 $ S > \sqrt{n} $，运用上面的暴力。如果 $ S \leq \sqrt{n} $，就枚举点双里的每个点，查询是否有边相连。

分析一下时间复杂度，对于每个割点 $ u $，设它属于 $ C_u $ 个边双，有 $ E_u $ 条边。则它对最后的贡献最多是 $ O( E_u\sqrt{V} + C_u\sqrt{V} T( \sqrt{V} ) )$ 。（$ T $ 是使用的查找是否存在边的算法的复杂度）

所以复杂度为：$ O( E + \sum_{u}  E_u \sqrt{V} + \sum_uC_u \sqrt{V} T(\sqrt{V}) ) = O( E \sqrt{V} T( \sqrt{V} ) ) $。

这里笔者使用了 set 来查询，所以复杂度为 $ O(E \sqrt{V} \log V) $。

当然用哈希表可以优化到 $ O( E \sqrt{V} ) $，根号平衡也能优化到 $ O( E \sqrt{V \log V} ) $。


# Code

因为最近题解爆破行动正如火如荼（详见[置顶帖](https://www.luogu.com.cn/discuss/1435357)），故笔者保证这份代码已经提交并通过（证据在[这里](https://www.luogu.com.cn/record/310923876)）

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 2000005;

struct Edge { int to, next; };

int T;

int n, m;

int cnt;
int head[MAXN];
Edge e[MAXN * 2];

int Ncnt;
int Nhead[MAXN * 2];
Edge Ne[MAXN * 2];

set<int> exist[MAXN];

void AddEdge(int x, int y) {
	e[ ++cnt ] = (Edge) {y, head[x]};
	head[x] = cnt;
	exist[x].insert(y);
}

void AddNewEdge(int x, int y) {
	Ne[ ++Ncnt ] = (Edge) {y, Nhead[x]};
	Nhead[x] = Ncnt;
}

int indx;
stack<int> Stk;
int dfn[MAXN], low[MAXN];

int BCC;
vector<int> bel[MAXN];

int In[MAXN], Is[MAXN];

int dis[MAXN * 2];

void Tarjan(int u, int fa) {
	dfn[u] = low[u] = ++indx;
	Stk.push(u);
	
	for (int i = head[u]; i; i = e[i].next) {
		int v = e[i].to;
		if ( !dfn[v] ) {
			Tarjan(v, u);
			low[u] = min(low[u], low[v]);
			
			if ( low[v] == dfn[u] ) {
				Is[u] = 1;
				++BCC;
				while ( Stk.top() != v ) {
					bel[BCC].push_back( Stk.top() );
					Stk.pop();
				}
				Stk.pop();
				bel[BCC].push_back(v);
				bel[BCC].push_back(u);
			}
		}
		else low[u] = min(low[u], dfn[v]);
	}
}

int N;

void BFS() {
	queue<int> Q;
	for (int i = 1; i <= N; ++i) dis[i] = 1e9;
	Q.push(1);
	dis[1] = 0;
	while ( !Q.empty() ) {
		int u = Q.front();
		Q.pop();
		
		for (int i = Nhead[u]; i; i = Ne[i].next) {
			int v = Ne[i].to;
			if ( dis[v] > dis[u] + 1 ) {
				dis[v] = dis[u] + 1;
				Q.push(v);
			}
		}
	}
}

int main() {
	cin >> T;
	
	while (T--) {
		cin >> n >> m;
		
		for (int i = 1; i <= m; ++i) {
			int x, y;
			scanf("%d %d", &x, &y);
			AddEdge(x, y);
			AddEdge(y, x);
		}
		
		Tarjan(1, 0);
		
		N = n;
		for (int i = 1; i <= BCC; ++i) {
			for (int j = 0; j < bel[i].size(); ++j) {
				int u = bel[i][j];
				In[u] = 1;
			}
			int S = bel[i].size();
			
			for (int j = 0; j < bel[i].size(); ++j) {
				int u = bel[i][j];
				++N;
				if ( Is[u] && 1ll * S * S <= n) {
					for (int k = 0; k < S; ++k) {
						int v = bel[i][k];
						if ( exist[u].find(v) != exist[u].end() ) {
							AddNewEdge(v, N);
							AddNewEdge(N, v);
						}
					}
				}
				else {
					for (int k = head[u]; k; k = e[k].next) {
						int v = e[k].to;
						if ( !In[v] ) continue;
						AddNewEdge(v, N);
						AddNewEdge(N, v);
					}
				}
				
				
			}
			for (int j = 0; j < bel[i].size(); ++j) {
				int u = bel[i][j];
				In[u] = 0;
			}
		}
		
		BFS();
		for (int i = 2; i <= n; ++i) {
			if ( dis[i] >= 1e8) printf("%d ", -1);
			else printf("%d ", dis[i]);
		}
		cout << endl;
		
		cnt = Ncnt = indx = 0;
		for (int i = 1; i <= n; ++i) head[i] = dfn[i] = low[i] = Is[i] = 0, exist[i].clear();
		for (int i = 1; i <= N; ++i) Nhead[i] = 0;
		while ( !Stk.empty() ) Stk.pop();
		for (int i = 1; i <= BCC; ++i) bel[i].clear();
		BCC = 0;
	}
}

```
最后笔者并不建议你写这个效率极低的根号做法，当然如果这篇题解帮助你快速的水过了这道题目请不要吝啬一个小小的点赞。
