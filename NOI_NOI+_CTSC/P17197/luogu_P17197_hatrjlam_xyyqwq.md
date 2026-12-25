### [P17197 [KOI 2026 #2] 删除局部最小值](https://www.luogu.com.cn/problem/P17197)
即使是退役了还是那么热爱 DS，简单题，自己做掉了。$\\$
考虑建出大根笛卡尔树，这个操作等价于每次删去 $i-1$ 和 $i+1$ 不在 $i$ 子树中的 $i$，这等价于 $i$ 是叶子节点，那么每次等价于剥叶子。题意转化为，对于区间 $[l,r]$ 建立笛卡尔树，到链底距离大于 $t$ 的节点数，注意不包含左右链上的点。对于这个区间建树肯定是不能做的，考虑区间的树在全局上有什么区别。注意到其实就是区间树是原树的一棵虚树。那么考虑一个节点子区间 $[l_i,r_i] \subset (l,r)$ 的时候，这个节点必然在笛卡尔树中且不在最左链和最右链，于是三维偏序即可计算。对于左链和右链，一种做法是维护可持久化线段树，然后再上面用 dfn 序判断，但其实直接容斥减去到链底深度小于等于 $t$ 的节点即可。代码很好写。$\mathcal O((n+q) \log ^2 n)$ 
```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e5 + 10;

int n, q, w[N], stc[N], top;
int ls[N], rs[N], d[N], dep[N];
int l[N], r[N];
int u[N], v[N], t[N], res[N];
struct Qry {
	int x, y, z, sgn, id;
	bool operator < (const Qry& t) const {
		if (x != t.x) return x < t.x;
		if (y != t.y) return y < t.y;
		if (z != t.z) return z < t.z;
		return id < t.id;
	}
} qu[N << 3]; int cnt;

int c[N];
void add(int x, int y) {
	while (x <= n) c[x] += y, x += (x & -x);
}
int qry(int x) {
	int res = 0;
	while (x) res += c[x], x -= (x & -x);
	return res;
}
void dfs(int id, int fa) {
	d[id] = d[fa] + 1;
	l[id] = r[id] = id, dep[id] = 1;
	if (!ls[id] && !rs[id]) return dep[id] = 1, void();
	if (ls[id]) dfs(ls[id], id), l[id] = min(l[id], l[ls[id]]), dep[id] = max(dep[id], dep[ls[id]] + 1);
	if (rs[id]) dfs(rs[id], id), r[id] = max(r[id], r[rs[id]]), dep[id] = max(dep[id], dep[rs[id]] + 1);
}

void solve(int l, int r) {
	if (l == r) return ;
	int mid = l + r >> 1;
	solve(l, mid), solve(mid + 1, r);
	sort(qu + l, qu + mid + 1, [](Qry a, Qry b) {
		if (a.y != b.y) return a.y < b.y;
		return a.z < b.z;
	});
	sort(qu + mid + 1, qu + r + 1, [](Qry a, Qry b) {
		if (a.y != b.y) return a.y < b.y;
		return a.z < b.z;
	});
	int _p = 0;
	for (int i = mid + 1, j = l; i <= r; i ++ ) {
		while (j <= mid && qu[j].y <= qu[i].y) {
			if (!qu[j].id) add(qu[j].z, 1);
			_p = j ++ ;
		}
		if (qu[i].id) res[qu[i].id] += qu[i].sgn * qry(qu[i].z);
	} for (int i = l; i <= _p; i ++ ) if (!qu[i].id) add(qu[i].z, -1);
}

int main() {
	cin >> n >> q; int R = 0, maxv = 0;	
	for (int i = 1; i <= n; i ++ ) cin >> w[i];
	for (int i = 1; i <= n; i ++ ) {
		while (top && w[stc[top]] < w[i]) ls[i] = stc[top -- ];
		if (top) rs[stc[top]] = i; stc[ ++ top] = i;
		if (maxv < w[i]) maxv = w[i], R = i;
	} 
	dfs(R, 0);
	for (int i = 1; i <= n; i ++ ) qu[ ++ cnt] = {l[i], r[i], dep[i], 0, 0};
	for (int i = 1; i <= q; i ++ ) {
		cin >> u[i] >> v[i] >> t[i];
		qu[ ++ cnt] = {n, v[i] - 1, t[i], -1, i};
		qu[ ++ cnt] = {u[i], v[i] - 1, t[i], 1, i};
		res[i] += v[i] - u[i] + 1;
	} sort(qu + 1, qu + 1 + cnt);
	solve(1, cnt);
	for (int i = 1; i <= q; i ++ ) cout << res[i] << '\n';
	return 0;
}
```
