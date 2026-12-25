事实上这道题 A Star 标签具有很大的误导性，因为此题要求了必须走简单路径。剪枝后 A Star 在考场上确实有其用处，但不利于完成这道题目完整的练习。

重新思考：通常情况下完成简单路径非严格次短路的问题，需要使用这样的算法，即：每次删除掉一条在最短路上的边，之后再跑最短路。

这样的做法可以保证简单路径（似乎指的不是同种简单路径），也可以算出非严格次短路，但我们发现这样的话不方便算出非严格 $k$ 短路（似乎无法保证其正确性），时间复杂度也偏大。

（下文中约定 $k$ 短路直接代指非严格 $k$ 短路。）

对此，我们更换其次短路实现方式，即：

1. 假定已经走完原本的一个最短路 $\xi$ 前缀 $\epsilon$ 到达点 $u$，原本最短路的下一条边为 $e \gets(u,v)$。

2. 标记不能走边 $e$ 后，计算从 $u$ 开始到 $t$ 的最短路 $\xi'_i$（无法到达终点 $t$ 则直接到步骤 3），并记录其路径。

3. 按照原先最短路走到点 $v$，重复上述扩展，直到我们已经将前缀 $\epsilon$ 扩展到终点 $t$。

4. 扩展完毕后，其中最短的 $\xi'_i$ 就是我们的次短路。

这样做是因为在正权图 $G$ 上，删去最短路的那条边就会得到非严格次短路。

事实上因为我们已走前缀 $\epsilon$，保证了我们不会走不可能是当前最短路的路，更不会走重复路径。

这个算法可以直接被扩展到 $k$ 短路，方法如下。

1. 首先算出初始最短路 $\Xi$ 及其路径。

2. 不妨使用优先队列 $q$ 保存最短路 $\Xi$。

3. 取出 $q$ 中最小值 $\xi$，$\xi$ 出队后对其执行刚才我们的扩展的 1-3 步。

4. 完成扩展后将刚才算出的所有 $\xi'$ 全部放入优先队列 $q$ 中排序处理。

5. 重复 $3\sim 4$ 步，直到 $q$ 已经为空或者已经重复了 $k-1$ 次。此时若 $q$ 为空，则并不存在 $k$ 短路，否则输出 $k$ 短路（即 $q$ 中保存的最小值）。

注意到

- 这样做的时间复杂度是 $O(n^{3}k)$ 的，因为计算了 $O(nk)$ 的路径数，并算了 $O(n^2)$ 的最短路。

- 在题目已经明显暗示 $O(m)$ 趋近于 $O(n^2)$ 的情况下，应使用 $O(n^2)$ 的最短路算法。

- 到算法的后面，可以发现我们标记不能走的边 $e_i$ 有多条。

- 之所以要记录路径，是因为要保证按照字典序进行路径的排序。

附上一份代码，因为只看算法流程很可能无法理解算法的实现。

```cpp
#include<cstdio>
#include<vector>
#include<ext/pb_ds/priority_queue.hpp>
#include<bitset>
#include<stack>
#include<cstring>
namespace Use {
	using std::vector;
	using std::min;
	using std::max;
	using __gnu_pbds ::priority_queue;
	using std::bitset;
	using std::stack;
	bool operator <(const vector<int>&a, const vector<int>&b) {
		unsigned sx = a.size(), sy = b.size(), siz = min(sx, sy);
		for (unsigned i = 0; i < siz; ++i) 
			if (a[i] > b[i]) return 0;
			else if (a[i] < b[i]) return 1;
		return sx < sy;
	}
	bool operator >(const vector<int>&a, const vector<int>&b) {
		unsigned sx = a.size(), sy = b.size(), siz = min(sx, sy);
		for (unsigned i = 0; i < siz; ++i) 
			if (a[i] > b[i]) return 1;
			else if (a[i] < b[i]) return 0;
		return sx > sy;
	}//保证字典序的途径
}
using namespace Use;
typedef long long ll;
const int maxn = 55, maxm = 2505, inf = 0x3f3f3f3f;
struct Edge {
	int to, dis, next;
} edge[maxm];

int head[maxn], len;
inline void insert(const int &u, const int &v, const int &w) {
	edge[++len] = {v, w, head[u]}, head[u] = len;
}

int n, dis[maxn], to;
bitset<maxn>onTheSP;//onTheSP[u] = 1 表示点 u 在最短路上
bitset<maxn>vis;//vis[u] = 1 表示在求最短路时 u 在 close 表上
bitset<maxm>isErased;//isErased[i] = 1 表示有向边 i 被删除了
stack<int>s;// 算出最短路时经过的点的栈，满足 LIFO，辅助求最短路路径
struct Path {
	int start;//路径的起始点
    int len;//当前将算出的最短路长度
    int lastplace;//已经走过的属于前缀的点个数
    int lastlen;//已经走过的前缀的长
	vector<int>path;//当前将算出的最短路路径
    vector<int>erasedEdges;//已经被删去的边
	Path (const int &_s = 0) : start(_s), len(0), lastplace(0), lastlen(0) {
		path.clear(), erasedEdges.clear();
	}
	void Init(const int &_s)  {
		start = _s, len = lastplace = lastlen = 0, path.clear(), erasedEdges.clear();
	}
	bool operator <(const Path &b) const & {
		return len == b.len ? path > b.path : len > b.len;
	}//堆使得 < 反向
	bool Dijkstra() {
		for (int i = 1; i <= n; ++i) dis[i] = inf;//路径初始
		isErased.reset();
		onTheSP.reset();
		vis.reset();
		dis[start] = 0;
		for (int i = 0, k = lastplace = path.size(); i < k; ++i) vis[path[i]] = 1;
		for (int i : erasedEdges) isErased[i] = 1;
		for (; !s.empty(); s.pop());
		for (int __ = 1, u, w; __ <= n; ++__) {//跑 Dijkstra
			u = 0;
			w = inf;
			for (int i = 1; i <= n; ++i) if (!vis[i] && w > dis[i]) w = dis[i], u = i;
			if (!u || w == inf) break;
			vis[u] = 1;
			s.push(u);
			for (int i = head[u], v, d; i; i = edge[i].next)
				if (!isErased[i] && dis[v = edge[i].to] > (d = w + edge[i].dis))
					dis[v] = d;
		}
		if (!vis[to] || dis[to] == inf) return 0;// 判断从点 start 开始能不能到达终点 to
		for (onTheSP[to] = 1; !s.empty(); s.pop()) //找到全部的在当前最短路上的点
			for (int u = s.top(), i = head[u], w = dis[u], v, d; i; i = edge[i].next)
				if (!isErased[i] && onTheSP[v = edge[i].to] && dis[v] == (d = w + edge[i].dis)) {
					onTheSP[u] = 1;//通过判断能否松弛下一条边判断是否在最短路 
					break;
				}
		for (int u = start, w; u != to; ) {
			path.emplace_back(u), w = dis[u];
			for (int i = head[u], v = (u = n + 1, 0); i; i = edge[i].next)
				if (!isErased[i] && onTheSP[v = edge[i].to] && dis[v] == w + edge[i].dis)
					u = min(u, v);//保证字典序 
		}
		path.emplace_back(to);
        len = lastlen + dis[to];//合并之前的路径前缀
		return 1;
	}
	void Write() {
		for (int u : path) printf("%d%c", u, u == to ? 10 : '-');
	}
} U, V;

int k, start;
priority_queue<Path>h;
void kthShortestPath() {
	if ((U = {start}).Dijkstra()) h.push(U);
	for (int siz, u, v, w, e; !h.empty() && --k; ) {
		U = h.top();
        h.pop();
        siz = U.path.size() - 1;//减掉 1 保证不走到终点 to
        w = U.lastlen;//直接从上一次走到的前缀的最后点开始走
		for (int p = U.lastplace/*同理*/; p < siz; ++p) {
			u = U.path[p];
			v = U.path[p + 1];
			for (e = head[u]; e; e = edge[e].next) if (edge[e].to == v) break;//取出边 e
			V.Init(u);//使路径以点 u 为起点
			V.erasedEdges = U.erasedEdges;//加入已经不能走的边 
			V.erasedEdges.emplace_back(e);//去除边 e
			V.lastlen = w;//记录已走路径前缀
			w += edge[e].dis;//之后路径前缀长增加了 edge[e].dis
			for (int i = 0; i < p; ++i) V.path.emplace_back(U.path[i]);//加入已走的点
			if (V.Dijkstra()) h.push(V);//在这些条件下，试图扩展路径并入队
		}
	}
	if (h.empty()) printf("No");
	else U = h.top(), U.Write();
}

int main() {
	int m;
	scanf("%d%d%d%d%d", &n, &m, &k, &start, &to);
	for (int u, v, w; m; --m) scanf("%d%d%d", &u, &v, &w), insert(u, v, w);
	kthShortestPath();
	return 0;
}
```
