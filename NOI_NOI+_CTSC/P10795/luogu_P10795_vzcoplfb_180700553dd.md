这道题的性质 A 能给我们很大启示。

考虑性质 A 做法，发现若 $x$ 是 $y$ 祖先，$t_x<t_y$，那么对于任意 $i,j$，他 $t$ 最小的点就是 $\operatorname{LCA}(i, j)$。
那么我们枚举 $\operatorname{LCA}$，问题就是有多少条经过 $\operatorname{LCA}$ 且 $v_i\le v_{LCA} \le v_j$ 的点对。
发现就是 $i,j$ 不同子树，$\le v_{LCA}$ 的个数乘上 $\ge v_{LCA}$ 的个数。
这是一个经典问题，可以启发式合并或线段树合并，也可以离线扫描线或主席树。

现在考虑对于任意的树怎么处理，利用一个经典~~但是我不会~~的 trick，将普通树转换成 A 性质的树。
考虑将边按照 $\min(t_u,t_v)$ **从大到小排序**，然后建出 **Kruskal 重构树**，新建的点 $v$ 和 $t$ 和端点 $t$ 值更小的点相同的，这样路径 $(i,j)$ 的 $x$ 仍然是 $\operatorname{LCA}(i,j)$，可以使用上面的方法求解，注意只要统计初始的点对。复杂度 $O(n\log n$)。

代码如下（选择的是离线扫描线树状数组）：

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>
#define ll long long
using namespace std;
int n;
const int N = 1e5 + 5;
int t[N], v[2 * N];
int vb[N];
struct edge{
	int u, v, mn;
	bool operator < (const edge &p) const{
		return t[mn] > t[p.mn];
	}
}e[N];
int fa[2 * N];
int ls[2 * N], rs[2 * N], val[2 * N], tot;
void init(){
	for(int i = 1;i <= 2 * n;i++){
		fa[i] = i;
	}
	tot = n;
}
int find(int x){
	if(fa[x] != x){
		fa[x] = find(fa[x]);
	}
	return fa[x];
}
void uni(int x, int y, int mn){
	int gx = find(x), gy = find(y);
	if(gx != gy){
		tot++;
		fa[gx] = fa[gy] = tot;
		ls[tot] = gx, rs[tot] = gy;
		val[tot] = mn;
		v[tot] = v[mn];
	}
}
int idd[2 * N], dfn[2 * N], ind, si[2 * N];
void dfs(int x){
	idd[x] = ++ind;
	dfn[ind] = x;
	si[x] = 1;
	if(ls[x]){
		dfs(ls[x]);
		dfs(rs[x]);
		si[x] += si[ls[x]] + si[rs[x]];
	}
}
int cnt[2 * N][2][2];
struct node{
	int x, v, op, id, fl, lr;//1~x >=v/<=v >=/=< id *fl l/r
	bool operator < (const node &p)const{
		return x < p.x;
	}
}qry[16 * N];
int ccc;
struct BIT{
	int tree[N];
	int lowbit(int x){
		return x & (-x);
	}
	void update(int x, int t){
		while(x <= n){
			tree[x] += t;
			x += lowbit(x);
		}
	}
	int query_tr(int x){
		int sum = 0;
		while(x){
			sum += tree[x];
			x -= lowbit(x);
		}
		return sum;
	}
	int query(int x, int y){
		return query_tr(y) - query_tr(x - 1);
	}
}bit;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i++){
		cin >> t[i];
	}
	for(int i = 1;i <= n;i++){
		cin >> v[i];
		vb[i] = v[i];
	}
	sort(vb + 1, vb + n + 1);
	for(int i = 1;i <= n;i++){
		v[i] = lower_bound(vb + 1, vb + n + 1, v[i]) - vb;
	}
	for(int i = 1;i < n;i++){
		int x, y;
		cin >> x >> y;
		if(t[x] < t[y]) e[i] = {x, y, x};
		else e[i] = {x, y, y};
	}
	sort(e + 1, e + n);
	init();
	for(int i = 1;i < n;i++){
		uni(e[i].u, e[i].v, e[i].mn);
	}
	dfs(tot);
	for(int i = n + 1;i <= tot;i++){
		qry[++ccc] = {idd[ls[i]] - 1, v[i], 1, i, -1, 0};//idd[ls[i]] idd[ls[i]] + si[ls[i]] - 1       >=v[i]    l
		qry[++ccc] = {idd[ls[i]] + si[ls[i]] - 1, v[i], 1, i, 1, 0};
		
		qry[++ccc] = {idd[ls[i]] - 1, v[i], 0, i, -1, 0};//idd[ls[i]] idd[ls[i]] + si[ls[i]] - 1       <=v[i]    l
		qry[++ccc] = {idd[ls[i]] + si[ls[i]] - 1, v[i], 0, i, 1, 0};
		
		qry[++ccc] = {idd[rs[i]] - 1, v[i], 1, i, -1, 1};//idd[rs[i]] idd[rs[i]] + si[rs[i]] - 1       >=v[i]    r
		qry[++ccc] = {idd[rs[i]] + si[rs[i]] - 1, v[i], 1, i, 1, 1};
		
		qry[++ccc] = {idd[rs[i]] - 1, v[i], 0, i, -1, 1};//idd[rs[i]] idd[rs[i]] + si[rs[i]] - 1       <=v[i]    r
		qry[++ccc] = {idd[rs[i]] + si[rs[i]] - 1, v[i], 0, i, 1, 1};
	}
	sort(qry + 1, qry + ccc + 1);
	int nw = 1;
	for(int i = 1;i <= tot;i++){
		int x = dfn[i];
		if(x <= n) bit.update(v[x], 1);
		while(nw <= ccc && qry[nw].x <= i){
			int v = qry[nw].v, op = qry[nw].op, fl = qry[nw].fl, id = qry[nw].id, lr = qry[nw].lr;
			cnt[id][lr][op] += fl * (op ? bit.query(v, n) : bit.query(1, v));
			nw++;
		}
	}
	ll ans = 0;
	for(int i = 1;i <= tot;i++){
		if(i <= n) ans += i;
		ll sum = 1ll * cnt[i][0][0] * cnt[i][1][1] + 1ll * cnt[i][0][1] * cnt[i][1][0];
		ans += sum * val[i];
	}
	cout << ans;
	return 0;
}
```
