比较有意思的动态淀粉，正好和[模板](https://www.luogu.com.cn/problem/P6329)反了过来，建议先完成那道题再做这道加深印象。

形式化题意：
 > 给定一颗树，点带权，支持两个操作：
>
> 1. 单点查权。
> 2. 将与单点距离不超过 $k$ 的点点权加 $w$。

邻域信息操作和查询，和淀粉树模板很像，因此考虑点分树。

由于用到了区间修改，因此考虑把树状数组换成线段树（或者维护差分数组）。看其他题解有说标记永久化什么的，感觉好像没必要。大体操作和模板大差不差但略有不同。

修改的时候，依然暴力往上跳祖先，每跳一层就区间修改当前节点的线段树，同时同步修改下面一层的线段树以便容斥。

查询的逻辑和板子一样，往上跳祖先，跳一层就加上当前层的并删去下面那层的（除了第一次的），最后得到的就是最开始跳的那个点的权值。

时间复杂度 $O(n\operatorname{log}^2n)$。

代码：
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios :: sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr)
using namespace std;;
constexpr int N = 1e5 + 678;
constexpr int B = 18;

int n, m, val[N];
vector<int> tree[N];

void add_edge(int u, int v){
	tree[u].push_back(v);
	tree[v].push_back(u);
}

int dep[N], dis[N], anc[N][B];
void dfs(int u, int f){
	dep[u] = dep[f] + 1;
	anc[u][0] = f;
	for (int i = 1; i < B; i++){
		anc[u][i] = anc[anc[u][i - 1]][i - 1];
	}
	for (int v : tree[u]){
		if(v == f) continue;
		dis[v] = dis[u] + 1;
		dfs(v, u);
	}
}
int LCA(int u, int v){
	if(dep[u] < dep[v]) swap(u, v);
	for (int i = B - 1; i >= 0; i--){
		if(dep[anc[u][i]] >= dep[v]) u = anc[u][i];
	}
	if(u == v) return v;
	for (int i = B - 1; i >= 0; i--){
		if(anc[u][i] != anc[v][i]) u = anc[u][i], v = anc[v][i];
	}
	return anc[u][0];
}
int dist(int u, int v){ return dis[u] + dis[v] - 2 * dis[LCA(u, v)]; }


int siz[N], root, fa[N];
bool vis[N];

void Sonsz(int x, int f){
	siz[x] = 1;
	for (int v : tree[x]){
		if(v != f && !vis[v]){
			Sonsz(v, x);
			siz[x] += siz[v];
		}
	}
}

void getroot(int u, int f, int tot){
	for (int v : tree[u]){
		if(v != f && !vis[v] && siz[v] > tot / 2){
			getroot(v, u, tot);
			return;
		}
	}
	root = u;
}

void build(int u, int f){
	vis[u] = 1;
	fa[u] = f;
	for (int v : tree[u]){
		if(!vis[v]){
			Sonsz(v, 0);
			getroot(v, 0, siz[v]);
			build(root, u);
		}
	}
}

struct SEG{
	int n;
	struct Node{ int sum, tag; };
	vector<Node> seg;
	SEG(int Cyrene = 0) : n(Cyrene + 1), seg((Cyrene + 1) << 2) {} 
	void pushup(int o){
		seg[o].sum = seg[o << 1].sum + seg[o << 1 | 1].sum;
	} 
	void pushdown(int o, int l, int r){
		if(seg[o].tag){
			int mid = (l + r) >> 1;
			seg[o << 1].tag += seg[o].tag;
			seg[o << 1 | 1].tag += seg[o].tag;
			seg[o << 1].sum += seg[o].tag * (mid - l + 1);
			seg[o << 1 | 1].sum += seg[o].tag * (r - mid);
			seg[o].tag = 0;
		}
	}
	void construct(int o, int l, int r){
		if(l > r) return;
		if(l == r) {
			seg[o].sum = val[l];
			return;
		}
		int mid = (l + r) >> 1;
		construct(o << 1, l, mid);
		construct(o << 1 | 1, mid + 1, r);
		pushup(o);
	}
	void modify(int o, int l, int r, int L, int R, int val){
		if(l > r) return;
		if(L <= l && r <= R){
			seg[o].sum += val * (r - l + 1);
			seg[o].tag += val;
			return;
		}
		pushdown(o, l, r);
		int mid = (l + r) >> 1;
		if(L <= mid) modify(o << 1, l, mid, L, R, val);
		if(R > mid) modify(o << 1 | 1, mid + 1, r, L, R, val);
		pushup(o);
	}
	int sum(int o, int l, int r, int L, int R){//其实可以直接写单点查询 
		if(l > r) return 0;
		if(L <= l && r <= R){
			return seg[o].sum;
		}
		pushdown(o, l, r);
		int mid = (l + r) >> 1;
		int ans = 0;
		if(L <= mid) ans += sum(o << 1, l, mid, L, R);
		if(R > mid) ans += sum(o << 1 | 1, mid + 1, r, L, R);
		return ans;
	}
}Seg1[N], Seg2[N];

int mx1[N], mx2[N];

void init(){
	for (int i = 1; i <= n; i++){
		for (int j = i; j ; j = fa[j]){
			mx1[j] = max(mx1[j], dist(i, j));
			if(fa[j]) mx2[j] = max(mx2[j], dist(i, fa[j]));
		}
	}
	for (int i = 1; i <= n; i++){
		Seg1[i] = SEG(mx1[i]);
		Seg2[i] = SEG(mx2[i]);
	}
	for (int i = 1; i <= n; i++){
		for (int j = i; j ; j = fa[j]){
			Seg1[j].modify(1, 0, mx1[j], dist(i, j), dist(i, j), val[i]);
			if(fa[j]) Seg2[j].modify(1, 0, mx2[j], dist(i, fa[j]), dist(i, fa[j]), val[i]);
		}
	}
}

int query(int x){
	int ans = 0;
	for (int i = x, y = 0; i ; y = i, i = fa[i]){
		ans += Seg1[i].sum(1, 0, mx1[i], dist(x, i), dist(x, i));
		if(y) ans -= Seg2[y].sum(1, 0, mx2[y], dist(x, fa[y]), dist(x, fa[y]));
	}
	return ans;
}

void update(int x,int k, int w){
	for (int i = x, y = 0; i ; y = i, i = fa[i]){
		int d = dist(x, i);
		if(d > k) continue;
		Seg1[i].modify(1, 0, mx1[i], 0, k - d, w);
		if(y) Seg2[y].modify(1, 0, mx2[y], 0, k - d, w);		
	}
}


signed main(){
	LoveCyrene;
	cin >> n >> m;
	for (int i = 1; i < n; i++){
		int u, v;
		cin >> u >> v;
		add_edge(u, v);
	}
	
	dfs(1, 0);
	Sonsz(1, 0);
	root = 0;
	getroot(1, 0, siz[1]);
	build(root, 0);
	init();
	
	while(m--){
		char opt;
		cin >> opt;
		if(opt == 'Q'){
			int u;
			cin >> u;
			cout << query(u) << '\n';
		}
		else if(opt == 'M'){
			int x, k, w;
			cin >> x >> k >> w;
			update(x, k, w);
		}
		else cout << "Love Cyrene. \n";
	}
	return 0;
}

```
