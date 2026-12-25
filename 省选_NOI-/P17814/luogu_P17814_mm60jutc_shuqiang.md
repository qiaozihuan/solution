启发式合并的板子题。

先把所有点的儿子节点中最大的换到第一个，然后对每一个节点用平衡树维护所有子节点的信息，子节点的信息有：权值，到该节点的距离，节点编号，第三个是为了去重。

平衡树按照权值为第一关键字，距离为第二关键字，距离为第三关键字排序。

对于每一个节点，若为叶子节点，则自己新开一个平衡树，对其他节点。借用儿子节点中子树节点数量最大的平衡树，然后一个一个的合并其它节点并统计。

统计时，设枚举到的节点为 $u$，要合并的节点为 $v$，权值为 $a_i$，$v$ 到 $u$ 的距离为 $d_v$，则通过平衡树找到权值为 $2a_u-a_v$ 且距离为 $[1,k-d_v]$ 的所有点，统计到答案中。

最后合并统计到的数量 $\times 2$ 就是答案。

时间复杂度 $\mathcal{O}(n \log^2 n)$，可以轻松通过。

:::success[参考代码]
```cpp
#include<iostream>
#include<algorithm>
#include<vector>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/pb_ds/assoc_container.hpp>

using namespace std;
using namespace __gnu_pbds;
typedef long long ll;

const int N = 1e5 + 10, V = 1e5, inf = 1e9;
int n, k, nn, a[N], sz[N], dep[N], fa[N], tid[N];
ll ans; vector<int> g[N];

struct Node{
	int val, dis, id;
	
	bool operator < (const Node & o) const{
		if(val == o.val){
			if(dis == o.dis) return id < o.id;
			return dis < o.dis;
		}
		return val < o.val;
	}
};

struct Tree{
	tree<Node, null_type, less<Node>, rb_tree_tag, tree_order_statistics_node_update> tr;
	int tg;
	
	void setup(){
		tr.clear(); tg = 0;
	}
	
	ll mg(Tree & oth, int val){
		ll res = 0;
		for(Node ed: oth.tr){
			int ndis = ed.dis+oth.tg+1;
//			cout << ndis << ' ' << val << ' ' << ed.val << ' ' << k << ' ' << tg << ' ' << ndis << '\n';
			res += tr.order_of_key({val-ed.val, k-tg-ndis, inf}) - tr.order_of_key({val-ed.val, -tg-ndis, 0});
		}
		for(Node ed: oth.tr){
			int ndis = ed.dis+oth.tg+1;
			tr.insert({ed.val, ndis-tg, ed.id});
		}
		return res;
	}
	
	void add(int u){
		tr.insert({a[u], -tg, u});
	}
} t[N];

void sz_sort(int u, int f){
	dep[u] = dep[f] + 1;
	fa[u] = f; sz[u] = 1;
	for(int v: g[u]){
		sz_sort(v, u);
		sz[u] += sz[v];
	}
	if(g[u].size()){
		int mxn = 0;
		for(int i = 1; i < g[u].size(); i++) if(sz[g[u][mxn]] < sz[g[u][i]]) mxn = i;
		swap(g[u][mxn], g[u][0]);
	}
}

void dfs(int u){
	bool fg = 1;
	for(int v: g[u]){
		if(fg){
			dfs(v);
			tid[u] = tid[v];
			t[tid[u]].tg++;
			fg = 0;
		}
		else{
			dfs(v);
			ans += t[tid[u]].mg(t[tid[v]], a[u]*2);
			t[tid[v]].setup();
		}
	}
	if(fg){
		tid[u] = ++nn;
		t[tid[u]].setup();
	}
	t[tid[u]].add(u);
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> k;
	for(int i = 1; i <= n; i++) cin >> a[i];
	for(int i = 2, j; i <= n; i++){
		cin >> j; g[j].push_back(i);
	}
	sz_sort(1, 0);
	dfs(1);
	cout << ans*2;
	return 0;
}
```
:::
