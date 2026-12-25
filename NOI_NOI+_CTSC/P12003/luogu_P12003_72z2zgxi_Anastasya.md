代码又长又难写的毒瘤卡常臭题。

拿到题第一眼直接暴力拆质因子，然后变成树上数颜色板子。这么做当然能过[普通版](https://www.luogu.com.cn/problem/P12001)，但是因为常数巨大，在这里交一发就会发现 T 的不知天地为何物。

于是需要~~学习 Ynoi 精神往死里卡常~~添加一些优化。注意到标签有根号分治，且观察发现对于一个数，它至多**只会有一个 $\ge \sqrt{V}$ 的质因子**。于是可以考虑**根号分治**一下，把质因子按照 $\le \sqrt{V}$ 和 $> \sqrt{V}$ 分开来搞。

对于 $> \sqrt{V}$ 的部分，可以直接把这个质因子当成节点的颜色（如果没有就是 $0$，判一下即可），然后弄一个**树上数颜色**上去。

而对于 $\le \sqrt{V}$ 的部分，由于 $\pi(10^4)$ 只有大约 $1200$ 左右，因此可以直接上个 **bitset** 维护第 $i$ 个质数是否出现了。于是路径信息就是维护**区间或**，套个**树剖线段树**上去搞搞就行了。总体时间复杂度大约 $O(n ^ {\frac{3}{2}} + (n + m) \log^2n)$。

下面是又臭又长的代码，最慢的点也是直接跑满了 5s，简直是个闪电。
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios :: sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr)
using namespace std;;
constexpr int N = 3e5 + 9178;
constexpr int S = 1e4 + 78;
constexpr int K = 1267;
int a[N], ans[N];

struct SEG{//小质数线段树维护 
	vector<bitset<K>> sum;
	
	void init(int n){ sum.resize(n * 4 + 3); }
	
	void modify(int x, int l, int r, int p, bitset<K> &mask){
		if(l == r){ sum[x] = mask; return; }
		int mid = (l + r) >> 1;
		if(p <= mid) modify(x << 1, l, mid, p, mask);
		else modify(x << 1 | 1, mid + 1, r, p, mask);
		sum[x] = sum[x << 1] | sum[x << 1 | 1];
	}
	
	bitset<K> qxor(int x, int l, int r, int ql, int qr){
		bitset<K> ans;
		if(l > r || ql > r || qr < l) return ans;
		if(ql <= l && r <= qr) return sum[x];
		int mid = (l + r) >> 1;
		ans |= qxor(x << 1, l, mid, ql, qr);
		ans |= qxor(x << 1 | 1, mid + 1, r, ql, qr);
		return ans;
	}
	
	#define initseg(n) seg.init(n)
	#define modify(n, p, mask) seg.modify(1, 1, n, p, mask)
	#define qxor(n, l, r) seg.qxor(1, 1, n, l, r)
} seg;

struct TreeChainSeg{//预处理欧拉序与LCA 
	
	vector<int> tree[N];
	
	void Vodyanitsa(int u, int v){
		tree[u].push_back(v);
		tree[v].push_back(u);
	}
	
	int in[N << 1], out[N << 1], eu[N << 1], dfn[N];
	int dep[N], fa[N], top[N], sz[N], heavy[N];
	int tim = 0, timi = 0;
	
	void dfs1(int u, int f){
		fa[u] = f;
		sz[u] = 1;
		dep[u] = dep[f] + 1;
		for (int v : tree[u]){
			if(v == f) continue;
			dfs1(v, u);
			sz[u] += sz[v];
			if(sz[v] > sz[heavy[u]]) heavy[u] = v;
		}
	}
	
	void dfs2(int u, int tp){
		in[u] = ++tim;
		dfn[u] = ++timi;
		eu[tim] = u;
		top[u] = tp;
		if(heavy[u]) dfs2(heavy[u], tp);
		for (int v : tree[u]){
			if(v == fa[u] || v == heavy[u]) continue;
			dfs2(v, v);
		}
		out[u] = ++tim;
		eu[tim] = u;
	}
	
	int LCA(int u, int v){
		while(top[u] != top[v]){
			if(dep[top[u]] < dep[top[v]]) swap(u, v);
			u = fa[top[u]];
		}
		return dep[u] < dep[v] ? u : v; 
	}
	
	bitset<K> query(int n, int u, int v){
		bitset<K> ans;
		while(top[u] != top[v]){
			if(dep[top[u]] < dep[top[v]]) swap(u, v);
			ans |= qxor(n, dfn[top[u]], dfn[u]);
			u = fa[top[u]];
		}
		if(dep[u] > dep[v]) swap(u, v);
		ans |= qxor(n, dfn[u], dfn[v]);
		return ans;
	}
	
	#define Vodyanitsa(u, v) tcs.Vodyanitsa(u, v)
	#define maketree() tcs.dfs1(1, 0), tcs.dfs2(1, 1)
	#define LCA(u, v) tcs.LCA(u, v)
	#define query(n, u, v) tcs.query(n, u, v)
	#define in(x) tcs.in[x]
	#define out(x) tcs.out[x]
	#define dfn(x) tcs.dfn[x]
	#define eu(x) tcs.eu[x]
} tcs;

struct Q{ int l, r, ex, id; } q[N];

struct DISCRETE{
	vector<int> re;
	
	int getid(int x){ return lower_bound(re.begin(), re.end(), x) - re.begin() + 1; }
	
	void discr(int n, vector<int>& a){
		re.clear(); 
		for (int i = 1; i <= n; ++i) if(a[i]) re.push_back(a[i]);
		
		sort(re.begin(), re.end());
		re.erase(unique(re.begin(), re.end()), re.end());
		
		for (int i = 1; i <= n; ++i) if(a[i]) a[i] = getid(a[i]);
	}
	
	#define discr(n, a) dc.discr(n, a)
} dc;

struct MO{//大质数莫一下 
	int curans = 0;
	vector<int> big;
	int cnt[N];
	bool vis[N];
	
	void add(int x){ curans += (big[x] && ++cnt[big[x]] == 1); }
	
	void del(int x){ curans -= (big[x] && !--cnt[big[x]]); }
	
	void Vesna(int p){
		int x = eu(p);
		vis[x] ? del(x) : add(x);
		vis[x] ^= 1;
	}
	
	void Anastasya(int n, int m){
		int bsz = max(1, (int)sqrt(n << 1));
		
		sort(q + 1, q + m + 1, [&](auto x, auto y){
			if(x.l / bsz != y.l / bsz) return x.l / bsz < y.l / bsz;
			return (x.l / bsz) & 1 ? x.r < y.r : x.r > y.r;
		});
		discr(n, big);
		
		int L = 1, R = 0;
		for (int i = 1; i <= m; ++i){
			while(R < q[i].r) Vesna(++R);
			while(L > q[i].l) Vesna(--L);
			while(R > q[i].r) Vesna(R--);
			while(L < q[i].l) Vesna(L++);
			
			if(q[i].ex) add(q[i].ex);
			
			ans[q[i].id] += curans;
			
			if(q[i].ex) del(q[i].ex);
		}
	}

    #define big mo.big
	#define Anastasya(n, m) mo.Anastasya(n, m)
} mo; 

struct PRI{//预处理每个数的所有质因子 
	int id[S << 1];
	
	vector<int> sieve(){
		vector<int> pri, ispri(S, 1);
		ispri[0] = ispri[1] = 0;
		for (int i = 2; i < S; ++i){
			if(ispri[i]) pri.push_back(i);
			for (int p : pri){
				if(i * p >= S) break;
				ispri[i * p] = 0;
				if(i % p == 0) break;
			}
		}
		return pri;
	}
	
	void makepri(int n, vector<int>& bp){
		vector<int> pri = sieve();
		for (int i = 0; i < pri.size(); ++i) id[pri[i]] = i + 1;
		
		for (int i = 1; i <= n; ++i){
			int x = a[i]; 
			bitset<K> mask = 0;
			for (int p : pri){
				if(p * p > x) break;
				if(x % p) continue;
				mask.set(id[p]);
				while(x % p == 0) x /= p;
			}
			if(x > 1){
				if(x > S) bp[i] = x;
				else mask.set(id[x]);
			}
			modify(n, dfn(i), mask);
		}
	}
	
	#define makepri(n, bp) P.makepri(n, bp)
} P;

void Sandrone(int n, int u, int v){
	static int i = 1;
	ans[i] = query(n, u, v).count();//预处理小质数的贡献 
	int lca = LCA(u, v);
	if(in(u) > in(v)) swap(u, v);
	
	if(lca == u) q[i] = {in(u), in(v), 0, i};
	else q[i] = {out(u), in(v), lca, i};
	
	++i;
}

void Odette(int n){
	initseg(n);
	maketree();
	big.resize(n + 5);
	makepri(n, big);
}

signed main(){
	LoveCyrene;
	int n, m; cin >> n >> m;
	for (int i = 1; i <= n; ++i) cin >> a[i];
	for (int i = n, u, v; ~-i; --i) cin >> u >> v, Vodyanitsa(u, v);
	Odette(n);
	for (int i = 1, u, v; i <= m; ++i) cin >> u >> v, Sandrone(n, u, v);
	Anastasya(n, m);
	for (int i = 1; i <= m; ++i) cout << ans[i] << '\n';
}
```
