# 凉快爱交易

## 思路

注意到“差值最小”，因此将交易按代价排序再滑动窗口即可，用树剖和线段树维护每一个点被覆盖的交易数。

然后你会获得一堆 75 pts 的好成绩，然后发现排序一遍后连续的 $k$ 个交易不一定都恰好覆盖同一个点，于是改进算法，使用双指针。新加入一个交易就把链上的点的交易数全部 $+1$，丢掉一个交易就把链上的点的交易数全部 $-1$。时间复杂度 $O(n+m\log_2^2n)$。

## ACCode
```cpp
#include <cstdio>
#include <vector>
#include <algorithm>
using namespace std;
typedef long long ll;

const int maxn = 5e4+5;
vector<int> G[maxn]; int __cnt;
int vat[maxn],son[maxn],I[maxn];
int siz[maxn],top[maxn],d[maxn];

void ddd1(int u, int fa) {
	vat[u] = fa;
	siz[u] = 1;
	d[u] = d[fa]+1;
	for (int v : G[u]) {
		if (v == fa) continue;
		ddd1(v,u);
		siz[u] += siz[v];
		if (siz[v] > siz[son[u]])
			son[u] = v;
	}
}
void ddd2(int u, int _Tp) {
	I[u] = ++__cnt;
	top[u] = _Tp;
	if (son[u]) ddd2(son[u],_Tp);
	for (int v : G[u]) {
		if (v == vat[u]) continue;
		if (v == son[u]) continue;
		ddd2(v,v);
	}
}

struct node {
	int l,r,tag,mxn;
} T[maxn<<2];
#define lch(u) (u<<1)
#define rch(u) (u<<1|1)
void push_up(int u) {
	T[u].mxn = max(T[lch(u)].mxn,T[rch(u)].mxn);
}
void build(int u, int l, int r) {
	T[u].l = l; T[u].r = r;
	if (l == r) return;
	int mid = (T[u].l+T[u].r)>>1;
	build(lch(u),l,mid+0);
	build(rch(u),mid+1,r);
	push_up(u);
}
void push_down(int u) {
	if (T[u].tag == 0) return;
	T[lch(u)].mxn += T[u].tag;
	T[rch(u)].mxn += T[u].tag;
	T[lch(u)].tag += T[u].tag;
	T[rch(u)].tag += T[u].tag;
	T[u].tag = 0;
}
void upd(int u, int l, int r, int w) {
	if (l <= T[u].l && T[u].r <= r) {
		T[u].mxn += w;
		T[u].tag += w;
		return;
	}
	push_down(u);
	int mid = (T[u].l+T[u].r)>>1;
	if (l <= mid) upd(lch(u),l,r,w);
	if (r >  mid) upd(rch(u),l,r,w);
	push_up(u);
}
int qry(int u, int l, int r) {
	if (l <= T[u].l && T[u].r <= r)
		return T[u].mxn;
	push_down(u); int re = 0;
	int mid = (T[u].l+T[u].r)>>1;
	if (l <= mid) re = max(re,qry(lch(u),l,r));
	if (r >  mid) re = max(re,qry(rch(u),l,r));
	return re;
}
int dis(int u, int v) {
	int re = 0;
	while (top[u] != top[v]) {
		if (d[top[u]] < d[top[v]]) swap(u,v);
		re += d[u]-d[top[u]]+1;
		u = vat[top[u]];
	}
	if (d[u] > d[v]) swap(u,v);
	return re+d[v]-d[u]+1;
}
void update(int u, int v, int w) {
	while (top[u] != top[v]) {
		if (d[top[u]] < d[top[v]]) swap(u,v);
		upd(1,I[top[u]],I[u],w);
		u = vat[top[u]];
	}
	if (d[u] > d[v]) swap(u,v);
	upd(1,I[u],I[v],w);
}
int query(int u, int v) {
	int re = 0;
	while (top[u] != top[v]) {
		if (d[top[u]] < d[top[v]]) swap(u,v);
		re = max(re,qry(1,I[top[u]],I[u]));
		u = vat[top[u]];
	}
	if (d[u] > d[v]) swap(u,v);
	return max(re,qry(1,I[u],I[v]));
}
struct GXR {
	int s,e,l;
} a[maxn];

int main() {
	int n,m,k;
	scanf("%d%d%d",&n,&m,&k);
	for (int i = 1; i < n; i++) {
		int u,v; scanf("%d%d",&u,&v);
		G[u].push_back(v);
		G[v].push_back(u);
	}
	ddd1(1,0); ddd2(1,1); build(1,1,n);
	for (int i = 1; i <= m; i++) {
		scanf("%d%d",&a[i].s,&a[i].e);
		a[i].l = dis(a[i].s,a[i].e);
	}
	sort(a+1,a+m+1,[](GXR u, GXR v) {
		return u.l < v.l;
	});
	int ans = 0x3f3f3f3f;
	int r = 0;
	for (int l = 1; l <= m; l++) {
		while (r <= m && qry(1,1,n) < k) {
			r++;
			if (r > m) goto final;
			update(a[r].s,a[r].e,1);
		}
		if (qry(1,1,n) < k) break;
		ans = min(ans,a[r].l-a[l].l);
		update(a[l].s,a[l].e,-1);
	}
	final:
	printf("%d",ans == 0x3f3f3f3f ? -1 : ans);
	return 0;
}
```
