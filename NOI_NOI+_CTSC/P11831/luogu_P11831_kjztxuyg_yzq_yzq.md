场上没调出来，死了，写个题解。

不难发现是不弱于可达性统计 $\frac {nm} w$ 的，而且 $a,b$ 是排列，考虑 bitset 。

图是不变的，提前跑一遍可达性统计 $O(\frac {nm} w)$ 。

修改很恶心，直接时间分块， $B$ 个一组，把修改过的点暴力查，然后再按照询问的端点把序列分成 $2B$ 块，然后询问挂在块上，然后考虑怎么快速把这挂着的 $qB$ 次查询快速做。

实际上不必做到 $O(1)$ 单次，$O(\frac {\sqrt n} w)$ 也是可以接受的，考虑先对询问的 $B$ 个点跑一遍可达性统计放到一个大小是 $B$ 的 bitset 里边，对于一个块内按 $b$ 从大到小排序过后，不难发现一个询问假如已经有一个数给过贡献的就不用再查询了，因为后边的一定不优，这个可以用 bitset 的 & 实现，每次把前边可到达这个点的点集的 bitset 跟查询集合 & 一下就是有贡献的查询，然后把查询集合中这次有贡献的删去，然后均摊下来单次询问是 $\frac {B^2}{w}$ 的。

至于排序，因为总的值域是 $n$ 而且 $b$ 是排列，所以 $2B$ 个块一起做，从 $n$ 到 $1$ 枚举就行了。


这个做法比较卡常，bitset 建议手写压 64 位，不然不太可能过。

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; ++i)
#define drep(i, x, y) for (int i = x; i >= y; --i)
#define ll long long
#define pb emplace_back
#define IOS ios::sync_with_stdio(false), cin.tie(0), cout.tie(0)
#define ull unsigned ll
using namespace std;
const int N = 100010;
int n, m, q, a[N], b[N];
namespace ae86 {
	const int bufl = 1 << 20;
	char buf[bufl], *s = buf , *t = buf;
	inline int fetch() {
		if(s==t){ t = (s = buf) + fread(buf, 1, bufl, stdin); if(s == t) return EOF; }
		return *s++;
	}
	inline int read() {
		int a = 0, c = fetch();
		while(!isdigit(c)) c = fetch();
		while(isdigit(c)) a = a * 10 + c - 48, c = fetch();
		return a;
	}
}
using ae86::read;
struct Bs {
	ull f[1584];
	inline void reset() { __builtin_memset(f, 0, sizeof f); }
	inline void operator |=(const Bs &y) {
		for(int i = 0; i < 1584; i += 8) {
			f[i] |= y.f[i];
			f[i + 1] |= y.f[i + 1];
			f[i + 2] |= y.f[i + 2];
			f[i + 3] |= y.f[i + 3];
			f[i + 4] |= y.f[i + 4];
			f[i + 5] |= y.f[i + 5];
			f[i + 6] |= y.f[i + 6];
			f[i + 7] |= y.f[i + 7];
		}
	}
	inline void set1(int x) { f[x >> 6] |= (1ull << (x & 63)); }
	inline bool Q(int x) { return (f[x >> 6] >> (x & 63)) & 1; }
};
Bs f[N]; int tt[2048];
struct Bitset {
	ull f[7];
	inline void reset() { f[0] = f[1] = f[2] = f[3] = f[4] = f[5] = f[6] = 0; }
	inline void fill() { f[0] = f[1] = f[2] = f[3] = f[4] = f[5] = f[6] = ~0ull; }
	inline void set1(int x) { f[x >> 6] |= (1ull << (x & 63)); }
	inline void set0(int x) { f[x >> 6] &= ~(1ull << (x & 63)); }
	inline friend Bitset operator |(const Bitset &x, const Bitset &y) {
		return {x.f[0] | y.f[0], x.f[1] | y.f[1], x.f[2] | y.f[2], x.f[3] | y.f[3], x.f[4] | y.f[4], x.f[5] | y.f[5], x.f[6] | y.f[6]};
	}
	inline friend Bitset operator &(const Bitset &x, const Bitset &y) {
		return {x.f[0] & y.f[0], x.f[1] & y.f[1], x.f[2] & y.f[2], x.f[3] & y.f[3], x.f[4] & y.f[4], x.f[5] & y.f[5], x.f[6] & y.f[6]};
	}
	inline friend Bitset operator ^(const Bitset &x, const Bitset &y) {
		return {x.f[0] ^ y.f[0], x.f[1] ^ y.f[1], x.f[2] ^ y.f[2], x.f[3] ^ y.f[3], x.f[4] ^ y.f[4], x.f[5] ^ y.f[5], x.f[6] ^ y.f[6]};
	}
#define ck(i) if(f[i]) return __builtin_ctzll(f[i]) + (i << 6)
	inline int find() { ck(0); ck(1); ck(2); ck(3); ck(4); ck(5); ck(6); return -1; }
} F[N], v[2048];
vector<int> G[N], g[N]; int ans[N], ida[N], idb[N];
int bl[N], tot, cnt_st, st[N], pt[N], cnt, id[N], vl[N], vr[N], val[N], p[N], qid[N]; bitset<N> vis;
struct node { int op, x, y, u; } Q[N];
inline void swa(int x, int y) {
	swap(ida[a[x]], ida[a[y]]);
	swap(a[x], a[y]);
}
inline void swb(int x, int y) {
	swap(idb[b[x]], idb[b[y]]);
	swap(b[x], b[y]);
}
int pos[N];
inline void solve() {
	n = read(), m = read(), q = read();
	rep(i, 1, n) G[i].clear(), f[i].reset(), g[i].clear();
	rep(i, 1, m) {
		int u = read(), v = read();
		G[u].pb(v), g[v].pb(u);
	}
	rep(i, 1, n) f[i].set1(i);
	rep(i, 1, n) {
		for(int j : G[i]) f[j] |= f[i];
	}
	rep(i, 1, n) a[i] = read(), ida[a[i]] = i;
	rep(i, 1, n) b[i] = read(), idb[b[i]] = i;
	rep(i, 1, q) {
		int op = read(), x = read(), y, l, r; ans[i] = 0;
		Q[i].op = op, Q[i].u = -1;
		if(op <= 2) y = read(), Q[i].x = x, Q[i].y = y;
		else l = read(), r = read(), Q[i].x = l, Q[i].y = r, Q[i].u = x;
	}
	int sq = 600, v_ = 0;
	for(int L = 1, R; L <= q; L = R + 1) {
		R = min(q, L + sq - 1);
		v_ = 0;
		rep(i, L, R) {
			v_ += (Q[i].op == 3);
			if(v_ > 440) {
				R = i - 1;
				break;
			}
		}
		//	cout << "Qblock : " << L << " " << R << '\n';
		bool if_q = 0;
		rep(i, L, R) if_q |= (Q[i].op == 3);
		if(!if_q) {
			rep(i, L, R) {
				if(Q[i].op == 1) swa(Q[i].x, Q[i].y);
				if(Q[i].op == 2) swb(Q[i].x, Q[i].y);
			}
			continue;
		}
		cnt = 0, vis.reset(), tot = 0, cnt_st = 0;
		auto ins = [&](int x) {
			if(vis[x] == 1) return;
			vis[x] = 1, pt[++cnt] = x;
			id[x] = cnt;
		};
		rep(i, L, R) {
			if(Q[i].op <= 2) ins(Q[i].x), ins(Q[i].y);
			else {
				if(Q[i].x > 1) bl[++tot] = Q[i].x - 1;
				bl[++tot] = Q[i].y;
				st[++cnt_st] = Q[i].u;
				qid[cnt_st] = i;
			}
		}
		rep(i, 1, n) F[i].reset();
		rep(i, 1, cnt_st) F[st[i]].set1(i);
		rep(i, 1, n) {
			for(int j : G[i]) F[j] = F[j] | F[i];
		}
		bl[++tot] = n;
		sort(bl + 1, bl + 1 + tot);
		tot = unique(bl + 1, bl + 1 + tot) - bl - 1;
		rep(i, 1, tot) {
			vl[i] = bl[i - 1] + 1, vr[i] = bl[i];
			rep(j, vl[i], vr[i]) pos[j] = i, val[j] = b[ida[j]];
			v[i].fill(), tt[i] = cnt_st;
			rep(j, 1, cnt_st) if(Q[qid[j]].y < vl[i] || Q[qid[j]].x > vr[i]) v[i].set0(j), --tt[i];
		}
		Bitset t;
		drep(o, n, 1) {
			int j = a[idb[o]], i = pos[j];
			if(!tt[i]) continue;
			if(vis[ida[j]] == 1) continue;
			t = v[i] & F[ida[j]];
			while(1) {
				int x = t.find();
				if(x == -1) break;
				ans[qid[x]] = max(ans[qid[x]], o);
				v[i].set0(x), t.set0(x), --tt[i];
			}
		}
		rep(i, L, R) {
			if(Q[i].op == 1) swa(Q[i].x, Q[i].y);
			if(Q[i].op == 2) swb(Q[i].x, Q[i].y);
			if(Q[i].op == 3) {
				rep(j, 1, cnt) {
					int x = pt[j];
					if(f[x].Q(Q[i].u) && a[x] >= Q[i].x && a[x] <= Q[i].y)
						ans[i] = max(ans[i], b[x]);
				}
			}
		}
	}
	rep(i, 1, q) if(Q[i].op == 3) printf("%d\n", ans[i]);
}
int main() {
	int task_id = read(), T = read();
	while(T--) solve();
	return 0;
}
```
