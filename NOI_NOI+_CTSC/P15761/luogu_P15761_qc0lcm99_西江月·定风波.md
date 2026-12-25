套路题。

不难发现这个很能整体二分。然后考虑如何维护路径上点的颜色相同。

考虑和哈希。给每个颜色随机一个值，全部加在一起。这样子就只要查询路径和。当然你也可以用乘法取模。

路径和具有可减性，不妨采取树上差分的方式维护根节点到某一个节点路径上的和。使用树状数组维护 dfs 序。加点/删点的时候修改整棵子树的哈希值，查询的时候单点查即为树上前缀和。

记 $s_i$ 表示根到 $i$ 路径上的和，设 $u$ 和 $v$ 的 LCA 为 $w$，$w$ 的父亲为 $f$。则路径 $u \leftrightarrow v$ 上的和即为 $s_u+s_v-s_w-s_f$。

如果采用双模哈希的话，写出来会很像潘德理的代码（尤其是如果用乘法要维护 $4$ 个树状数组，查询要查 $8$ 次），常数大。为了卡过去，采用 dfs 序求 LCA 或者直接倍增，但是把每组询问的点对的 LCA 存下来。我写了前者，然后用了加法（我不会告诉你是乘法 T 飞了才改加法的呜呜喵喵）。

设 $n,q$ 同阶。时间复杂度 $O(n\log^2n)$。

代码凑合着看。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n, q, c[200005], tim, dfn[200005], st[19][200005], ans[200005], out[200005];
int hsh[200005], hsh2[200005], fat[200005];
pair<int, int> pre[200005], ipre[200005];
bool acv[200005];
vector<int> buk[200005];
mt19937 eng(time(0));
const int m1 = 998244353, m2 = 1000000007;
vector<int> G[200005];
int lowbit(int x){
	return x & -x;
}
struct BIT{
	int n, pref[200005], pres[200005];
	void upd(int u, int x, int x2){
		for (; u <= n; u += lowbit(u)){
			pref[u] = (pref[u] + x) % m1;
			pres[u] = (pres[u] + x2) % m2;
		}
	}
	pair<int, int> qry(int u){
		u = dfn[u];
		int res = 0, rres = 0;
		for (; u; u -= lowbit(u))
			res += pref[u], rres += pres[u];
		return {res % m1, rres % m2};
	}
}Bit;
struct que{
	int u, v, uu, vv, id;
}Q[200005], lq[200005], rq[200005];
void write(pair<int, int> p){
	cout << p.first << " " << p.second;
}
void writeln(pair<int, int> p){
	cout << p.first << " " << p.second << "\n";
}
int qpow(int x, int k, int mod){
	int ans = 1;
	while (k){
		if (k & 1)
			ans = ans * x % mod;
		x = x * x % mod;
		k >>= 1;
	}
	return ans;
}
int get(int u, int v){
	return dfn[u] < dfn[v] ? u : v;
}
void dfs(int u, int fa){
	st[0][dfn[u] = ++tim] = fat[u] = fa;
	for (auto v : G[u])
		if(v != fa)
			dfs(v, u);
	out[u] = tim;
}
void ini(){
	for (int i = 1; i <= __lg(n); i++)
    	for (int j = 1; j + (1 << i) - 1 <= n; j++)
    		st[i][j] = get(st[i - 1][j], st[i - 1][j + (1 << i - 1)]);
}
int lca(int u, int v){
	if (u == v)
		return u;
	if ((u = dfn[u]) > (v = dfn[v]))
		swap(u, v);
	int j = __lg(v - u++);
	return get(st[j][u], st[j][v - (1 << j) + 1]);
}
pair<int, int> qry(int u, int v){
	int w = lca(u, v);
	pair<int, int> hu = Bit.qry(u), hv = Bit.qry(v);
	pair<int, int> iv1 = Bit.qry(w), iv2 = Bit.qry(fat[w]);
	auto res = hu;
	res.first = ((hu.first + hv.first - iv1.first - iv2.first) % m1 + m1) % m1;
	res.second = ((hu.second + hv.second - iv1.second - iv2.second) % m2 + m2) % m2;
	return res;
}
void solve(int l, int r, int L, int R){
	if (l > r || L > R)
		return;
//	cout << l << " " << r << "\n";
//	for (int i = L; i <= R; i++){
//		cout << Q[i].u << " " << Q[i].v << " " << Q[i].uu << " " << Q[i].vv << "\n";
//	}
	if (l == r){
		for (int i = L; i <= R; i++)
			ans[Q[i].id] = l;
		return;
	}
	int mid = (l + r) >> 1;
	for (int i = l; i <= mid + 1; i++)
		for (auto u : buk[i]){
		//	acv[u] = 1;
		//	cerr << dfn[u] << " " << out[u] << "\n";
			Bit.upd(dfn[u], hsh[c[u]], hsh2[c[u]]);
			Bit.upd(out[u] + 1, m1 - hsh[c[u]], m2 - hsh2[c[u]]);
		//	cerr << "qwq\n";
		}
//	pre[0] = pre[1] = {1, 1};
//	ipre[0] = ipre[1] = {1, 1};
//	dfs2(1, 0);
	int cl = 0, cr = 0;
	for (int i = L; i <= R; i++){
	//	cout << Q[i].u << " " << Q[i].v << " " << Q[i].uu << " " << Q[i].vv << "\n";
	//	writeln(qry(Q[i].u, Q[i].v));
	//	writeln(qry(Q[i].uu, Q[i].vv));
		if (qry(Q[i].u, Q[i].v) == qry(Q[i].uu, Q[i].vv))
			rq[++cr] = Q[i];
		else
			lq[++cl] = Q[i];
	}
	for (int i = 1; i <= cl; i++)
		Q[L + i - 1] = lq[i];
	for (int i = 1; i <= cr; i++)
		Q[L + cl + i - 1] = rq[i];
	solve(mid + 1, r, L + cl, R);
	for (int i = l; i <= mid + 1; i++)
		for (auto u : buk[i]){
		//	acv[u] = 0;
			Bit.upd(out[u] + 1, hsh[c[u]], hsh2[c[u]]);
			Bit.upd(dfn[u], m1 - hsh[c[u]], m2 - hsh2[c[u]]);
		}
	solve(l, mid, L, L + cl - 1);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for (int i = 1; i < n; i++){
		int u, v;
		cin >> u >> v;
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	Bit.n = n + 1;
	dfs(1, 0);
	ini();
	for (int i = 1; i <= n; i++){
		cin >> c[i];
		buk[c[i]].emplace_back(i);
	}
	for (int i = 1; i <= n; i++){;
		hsh[i] = eng() % m1;
		hsh2[i] = eng() % m2;
	}
	cin >> q;
	for (int i = 1; i <= q; i++){
		cin >> Q[i].u >> Q[i].v >> Q[i].uu >> Q[i].vv;
		Q[i].id = i;
	}
	solve(0, n, 1, q);
	for (int i = 1; i <= q; i++)
		cout << ans[i] << "\n";
	return 0;
}
```
