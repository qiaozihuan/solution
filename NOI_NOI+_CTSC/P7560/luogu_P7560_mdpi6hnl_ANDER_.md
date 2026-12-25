换维扫描线。

考虑 $N = 1$ 怎么做，并尝试把删除操作去掉。我们可以在线维护该店历史总人数和当前人数，可以通过线段树实现，支持区间加，区间 $\text{checkmax}$。相减得到该店当前出队人数 $c$。此时就可以不显式维护删除操作，询问时查询位置 $b + c$ 即可。

因为单点查询，我们若得知了某个店的上述信息，就可以直接维护。又因为离线，考虑换维扫描线，对 $N$ 这一维扫描线，数据结构维护 $Q$ 一维。将加入操作在 $N$ 这一维上差分，拆成二元组 $(i,k)$ 表示操作 $i$ 对应的人数加上 $k$，挂在对应的 $l,r + 1$ 处。对于询问，拆成二元组 $(i,k)$ 表示操作 $i$ 查询位置 $k$，挂在对应的 $a$ 处。即可用线段树区间加，动态维护当前店在某个操作时的人数。这时处理询问，只需找到第一个大于其 $k$ 的操作位置，答案即为对应的 $C$。

时间复杂度单 $\log$，空间线性。

``` cpp
#include<bits/stdc++.h>
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;

const int N = 2.5e5 + 5;
const ll INF = 1e18;

int n, m, q;

struct SGT {
	#define ls (p << 1)
	#define rs (p << 1 | 1)
	#define mid ((pl + pr) >> 1)
	ll tg[N << 2], mx[N << 2], tg1[N << 2];
	void bld(int p, int pl, int pr) {
		tg1[p] = -INF;
		if(pl == pr) return;
		bld(ls, pl, mid), bld(rs, mid + 1, pr);
		return;
	}
	void down(int p) {
		if(tg[p] != 0) {
			tg[ls] += tg[p], tg[rs] += tg[p], mx[ls] += tg[p], mx[rs] += tg[p];
			if(tg1[ls] != -INF) tg1[ls] += tg[p];
			if(tg1[rs] != -INF) tg1[rs] += tg[p];
			tg[p] = 0;
		}
		if(tg1[p] != -INF) {
			mx[ls] = max(mx[ls], tg1[p]), mx[rs] = max(mx[rs], tg1[p]);
			tg1[ls] = max(tg1[ls], tg1[p]), tg1[rs] = max(tg1[rs], tg1[p]);
			tg1[p] = -INF;
		}
		return;
	}
	void add(int p, int pl, int pr, int l, int r, ll d) {
		if(l <= pl && pr <= r) {
			tg[p] += d, mx[p] += d;
			if(tg1[p] != -INF) tg1[p] += d;
			return;
		}
		down(p);
		if(l <= mid) add(ls, pl, mid, l, r, d);
		if(r > mid) add(rs, mid + 1, pr, l, r, d);
		mx[p] = max(mx[ls], mx[rs]);
		return;
	}
	void cmx(int p, int pl, int pr, int l, int r, ll d) {
		if(l <= pl && pr <= r) {
			tg1[p] = max(tg1[p], d), mx[p] = max(mx[p], d);
			return;
		}
		down(p);
		if(l <= mid) cmx(ls, pl, mid, l, r, d);
		if(r > mid) cmx(rs, mid + 1, pr, l, r, d);
		mx[p] = max(mx[ls], mx[rs]);
		return;
	}
	ll qry(int p, int pl, int pr, int pos) {
		if(pl == pr) return mx[p];
		down(p);
		if(pos <= mid) return qry(ls, pl, mid, pos);
		else return qry(rs, mid + 1, pr, pos);
	}
	int bin(int p, int pl, int pr, ll k) {
		if(mx[p] < k) return 0;
		if(pl == pr) return pl;
		down(p);
		if(mx[ls] >= k) return bin(ls, pl, mid, k);
		else return bin(rs, mid + 1, pr, k);
	}
} T1, T2, T3;

bool ok[N];
int c[N], ans[N];
vector<pair<int, ll>> V[N], Q[N];

void TEST() {
	cin>>n>>m>>q;
	T1.bld(1, 1, n), T2.bld(1, 1, n), T3.bld(1, 1, q);
	for(int _ = 1 ; _ <= q ; _ ++) {
		int op;
		cin>>op;
		if(op == 1) {
			int l, r, k;
			cin>>l>>r>>c[_]>>k;
			V[l].push_back({_, k}), V[r + 1].push_back({_, -k});
			T1.add(1, 1, n, l, r, k), T2.add(1, 1, n, l, r, k);
		} else if(op == 2) { 
			int l, r, k;
			cin>>l>>r>>k;
			T2.add(1, 1, n, l, r, -k), T2.cmx(1, 1, n, l, r, 0);
		} else if(op == 3) {
			int a;
			ll b;
			cin>>a>>b;
			ok[_] = true;
			Q[a].push_back({_, b + T1.qry(1, 1, n, a) - T2.qry(1, 1, n, a)});
		}
	}
	for(int i = 1 ; i <= n ; i ++) {
		for(auto j : V[i]) T3.add(1, 1, q, j.first, q, j.second);
		for(auto j : Q[i]) ans[j.first] = T3.bin(1, 1, q, j.second);
	}
	for(int i = 1 ; i <= q ; i ++) if(ok[i]) cout<<(ans[i] > i ? 0 : c[ans[i]])<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
