## 简要题意

给定一个 $n$ 个点 $m$ 条边的无向简单图。

有 $q$ 次操作，每次操作支持删除一条存在的边，或询问两点之间是否存在至少两条边集无交的路径。

$1\leq n,m,q\leq 10^5$。

## 思路

模拟赛的题目的弱化版。在这里就讲一个小常数 $O(n\log n)$ 做法，也许可以优化到线性。

首先不难发现所谓“存在至少两条边集无交的路径”等价于这两个点在同一个边双联通分量内，我们可以考虑建立边双树，在边双树上考虑问题。

将时光倒流，转换成加边和查询。首先求出没被删的边组成的森林，为了方便，可以直接将每条边打上被删除的时间戳，然后求一个最大生成树，这样的好处是增加的边不会合并连通块。

然后考虑如何加边，如果不考虑时间复杂度，可以新建一个点，将加边构成的路径上的所有点全部缩在这个新点上。可是构造一条链这个做法就死了。

不难想到其实我们没有必要真正的去删所有点，只需要这个点所在的“真实点”就好了。

这个可以用并查集维护。具体来说，我们维护一个并查集，通过并查集查询这个点会被缩到哪个点，然后我们钦定一条路径缩到 LCA 上。

由于并查集维护信息具备传递性，所以这样子正确性没有问题，时间复杂度由于每个点只会被访问常数次，所以是 $O(n\log n)$ 的。

## 代码

代码修改自考场代码，可能会比较丑。

```cpp
#include <bits/stdc++.h>
#define getchar getchar_unlocked
#define putchar putchar_unlocked
using namespace std;

template <class Type>
void read (Type &x){
    char c;
    bool flag = false;
    while ((c = getchar()) < '0' || c > '9')
        c == '-' && (flag = true);
    x = c - '0';
    while ((c = getchar()) >= '0' && c <= '9')
        x = (x << 1) + (x << 3) + c - '0';
    flag && (x = ~x + 1);
}
template <class Type, class ...rest>
void read (Type &x, rest &...y) { read(x), read(y...); }
template <class Type>
void write (Type x){
    x < 0 && (putchar('-'), x = ~x + 1);
    x > 9 && (write(x / 10), 0);
    putchar('0' + x % 10);
}

const int N = 8e5 + 5, M = 1e6 + 5;
int father[N];
int n, m, q, tid;

struct edge{
	int u, v, w, id;
	bool operator<(const edge &x) const {
		return w < x.w;
	}
} g[M];

struct qrynode{
	int op, x, y;
} qry[M];

struct UnionFind{
	int fa[N];
	int find(int x){ return fa[x] == x ? x : fa[x] = find(fa[x]); }
	void init(){ iota(fa, fa + n + 1, 0); }
	void merge(int x, int y){ fa[find(x)] = find(y); }
	bool same(int x, int y){ return find(x) == find(y); }
} st;

vector<int> tree[N];
bool ontree[M];
int dep[N];

void dfs(int u, int fa){
	father[u] = fa; dep[u] = dep[fa] + 1;
	for(int v : tree[u]){
		if(fa == v) continue;
		dfs(v, u);
	}
}

void connect(int u, int v){
	vector<int> nds;
	u = st.find(u); v =  st.find(v);
	while(u != v){
		if(dep[u] < dep[v]) swap(u, v);
		nds.emplace_back(u);
		u = st.find(father[u]);
	}
	for(int i : nds) st.merge(i, u);
}

bool answer[M];

signed main(){
	read(n, m, q);
    map<pair<int,int>, int> mp;
	for(int i=1;i<=m;i++) read(g[i].u, g[i].v), g[i].id = i, mp[{g[i].u, g[i].v}] = mp[{g[i].v, g[i].u}] = i;
	for(int i=1;i<=q;i++){
        char op = getchar(); qry[i].op = (op == 'Z') ? 1 : 2;
		read(qry[i].x, qry[i].y);
		if(qry[i].op == 1) qry[i].x = mp[{qry[i].x, qry[i].y}], g[qry[i].x].w = i;
	}
	st.init();
	priority_queue<edge> pq;
	for(int i=1;i<=m;i++){
		if(!g[i].w) g[i].w = INT_MAX;
		pq.emplace(g[i]);
	}
	while(!pq.empty()){
		edge e = pq.top(); pq.pop();
		if(st.same(e.u, e.v)) continue;
		st.merge(e.u, e.v);
		tree[e.u].emplace_back(e.v);
		tree[e.v].emplace_back(e.u);
		ontree[e.id] = true;
	}
	for(int i=1;i<=n;i++){
		if(!father[i]) dfs(i, 0);
	}
	st.init();
	for(int i=1;i<=m;i++){
		if(g[i].w > q && !ontree[i]){
			connect(g[i].u, g[i].v);
		}
	}
	for(int i=q;i;i--){
		if(qry[i].op == 1){
			if(!ontree[qry[i].x]) connect(g[qry[i].x].u, g[qry[i].x].v);
		}
		else answer[i] = st.same(qry[i].x, qry[i].y);
	}
	for(int i=1;i<=q;i++){
		if(qry[i].op == 2){
			if(answer[i]) putchar('T'), putchar('A'), putchar('K');
			else putchar('N'), putchar('I'), putchar('E');
			putchar('\n');
		}
	}
	return 0;
}
```
