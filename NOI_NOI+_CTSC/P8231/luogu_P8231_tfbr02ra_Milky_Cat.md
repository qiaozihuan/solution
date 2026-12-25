宝宝题。

显然答案有单调性，不强制在线，考虑整体二分。

对于修改操作，是可以二维树状数组实现的，查询只需要查区间和是否大于等于某个值。

具体实现注意一个细节，先递归右半边，然后撤销修改，再递归左半边。

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int lowbit(int x){
	return x & -x;
}
struct BIT{
	int n, m;
	int c[505][505], d[505][505], f[505][505], g[505][505];
	BIT(){
		memset(c, 0, sizeof c);
		memset(d, 0, sizeof d);
		memset(f, 0, sizeof f);
		memset(g, 0, sizeof g);
	}
	void update(int u, int v, int x){
		for (int i = u; i <= n; i += lowbit(i))
			for (int j = v; j <= m; j += lowbit(j)){
				c[i][j] += x;
				f[i][j] += (u - 1) * x;
				g[i][j] += (v - 1) * x;
				d[i][j] += (u - 1) * (v - 1) * x;
			}
	}
	int query(int u, int v){
		int res = 0;
		for (int i = u; i; i -= lowbit(i))
			for (int j = v; j; j -= lowbit(j)){
				res += u * v * c[i][j];
				res -= v * f[i][j];
				res -= u * g[i][j];
				res += d[i][j];
			}
		return res;
	}
	void upd(int u, int v, int uu, int vv, int x){
		update(u, v, x);
		update(u, vv + 1, -x);
		update(uu + 1, v, -x);
		update(uu + 1, vv + 1, x);
	}
	int qry(int u, int v, int uu, int vv){
		return query(uu, vv) - query(u - 1, vv) - query(uu, v - 1) + query(u - 1, v - 1);
	}
}Bit;
int n, m, q, t, ans[50005], a[505][505];
struct updop{
	int x, y, c;
};
struct que{
	int l, r, L, R, v, id;
}Q[50005], tmp1[50005], tmp2[50005];
struct chg{
	vector<updop> vec;
}C[50005];
void solve(int l, int r, int L, int R){
	if (l > r || L > R)
		return; 
	if (L == R){
		for (int i = l; i <= r; i++)
			ans[Q[i].id] = L;
		return;
	}
	int mid = (L + R) >> 1;
	for (int i = L; i <= mid; i++){
		for (auto u : C[i].vec)
			Bit.upd(u.x, u.y, u.x, u.y, -u.c);
	}
	int nl, nr;
	nl = nr = 0; 
	for (int i = l; i <= r; i++){
		int sum = Bit.qry(Q[i].l, Q[i].r, Q[i].L, Q[i].R);
	//	cout << ">>" << mid << " " << Q[i].id << " " << sum << "\n";
		if (sum >= Q[i].v){
			tmp2[++nr] = Q[i];
		//	tmp2[nr].v -= sum;
		}else
			tmp1[++nl] = Q[i];
	}
	for (int i = 1; i <= nl; i++)
		Q[l + i - 1] = tmp1[i];
	for (int i = 1; i <= nr; i++)
		Q[l + i + nl - 1] = tmp2[i];
	solve(l + nl, r, mid + 1, R);
	for (int i = L; i <= mid; i++){
		for (auto u : C[i].vec)
			Bit.upd(u.x, u.y, u.x, u.y, u.c);
	}
	solve(l, l + nl - 1, L, mid);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> m;
	Bit.n = n;
	Bit.m = m;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++){
			cin >> a[i][j];
			Bit.upd(i, j, i, j, a[i][j]);
		}
	cin >> q;
	for (int i = 1; i <= q; i++){
		cin >> Q[i].l >> Q[i].r >> Q[i].L >> Q[i].R >> Q[i].v;
		Q[i].id = i;
	}
	cin >> t;
	for (int i = 1; i <= t; i++){
		int k;
		cin >> k;
		updop qwq;
		for (int j = 1; j <= k; j++){
			cin >> qwq.x >> qwq.y >> qwq.c;
			C[i].vec.emplace_back(qwq);
		}
	}
	for (int i = 1; i <= q; i++)
		ans[i] = -1;
	solve(1, q, 0, t + 1);
	for (int i = 1; i <= q; i++){
		if (ans[i] == t + 1)
			ans[i] = -1;
		else if (ans[i])
			ans[i]--;
	}
	for (int i = 1; i <= q; i++)
		cout << ans[i] << " ";
	return 0;
}
```
