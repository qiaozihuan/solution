唐龙题，傻逼卡常题。

来个有代码的带猫树做法。

### 思路：

首先一眼根号分治：

- 若 $k \le B$：则对于每个 $k$，算出 $b_i = a_i \bmod k$，然后就变为查询区间最小值；使用线段树可以线性预处理，做到 $O(Bn + m \log n)$。

- 否则 $k > B$：那么整个值域可以被划分成 $\frac{V}{k}$ 个部分，即 $[0. k), [k, 2k), \cdots$，那么答案是每段的最小值模 $k$ 的最小值。那么现在我们要支持 $\frac{V}{B} m$ 次查询区间 $[l, r]$ 在值域 $[x, y]$ 内的最小值。

- 这样有点唐了，实际上你只需要枚举 $k$ 的倍数 $ak$，然后查询 $\ge ak$ 的最小值即可；于是问题变为求区间 $\ge v$ 的最小值。

- 容易想到从大到小扫值域，即我们需要支持 $O(n)$ 次单点修改，$O(\frac{V}{B} m)$ 区间最小值查询；如何使查询降到 $O(1)$？想到分块，维护每个块的前后缀 $\min$，但是当 $l, r$ 在一个块的时候怎么办，暴力跑肯定就炸了，那么你其实可以在询问刚开始的时候就判定 $l, r$ 是不是在一个块内而不去管 $k$ 的根号分治，在的话就可以 $O(\sqrt n)$ 暴力扫一遍即可。

- 然后查询的时候还需要考虑中间整块的最小值，怎么办？相当于有 $\sqrt n$ 个数了，单点取 $\min$，查询区间最小值，还是要 $O(1)$ 询问，考虑猫树，每次更新 $O(\sqrt n)$ 修改一下，然后就能 $O(1)$ 查了。

- 于是该部分时间复杂度是 $O(\frac{V}{B} m + n \sqrt n)$。

于是取 $B = \sqrt V$，总时间复杂度为 $O((n + m) \sqrt V + n \sqrt n + m \log n)$，空间复杂度可以直接把所有询问离线下来是 $O(m \sqrt V)$ 的，但是因为这些询问有性质，可以扫到 $v$ 的时候枚举 $v$ 的因子作为 $k$ 找到对应的询问，做到线性空间；但是这样可能会被卡常，于是可以先 $O(V \log V)$ 调和级数存每个数的所有因子。

接下来说卡常，$k \le V$ 的部分，实测用分块比线段树快很多，因为线段树预处理带了两倍常数；然后还有其它乱七八糟的东西。

[AC link](https://www.luogu.com.cn/record/270558919)

不保证随时能够通过（但是跑到了最优解第三？？？）。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 3e5 + 10, M = (1 << 11) + 10, inf = 1e9;
char buf[1 << 20], *p1 = buf, *p2 = buf;
inline char gc() { return (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 20, stdin), p1 == p2) ? EOF : *p1++); }
char pbuf[1 << 20], *pp = pbuf;
inline void flush() { fwrite(pbuf, 1, pp - pbuf, stdout); pp = pbuf; }
inline void pc(char x) { if(pp - pbuf == 1 << 20) flush(); *pp++ = x; }
inline ll read(){
	int x = 0, f = 1;
	char c = gc();
	while(c < '0' || c > '9'){
		if(c == '-') f = -1;
		c = gc();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = gc();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){
		pc('-');
		x = -x;
	}
	if(x > 9) write(x / 10);
	pc(x % 10 + '0');
}
int n, m, l, r, k, t, len, V, B;
int a[N], b[N], A[N], L[N], R[N], mn[N], pre[N], suf[N], h[N];
int ans[N];
bool fk[N];
vector<int> P[N], D[N];
vector<pair<int, pair<int, int>>> E[N];
namespace CatTree{
	const int LM = 12;
	int n;
	int a[M], lg[M], pos[M];
	int pre[LM][M], suf[LM][M];
	inline void build(register int k, register int l, register int r, register int dep){
		if(l == r){
			pos[l] = k;
			return ;
		}
		register int mid = (l + r) >> 1;
		suf[dep][mid] = a[mid];
		for(register int i = mid - 1; i >= l; --i)
			suf[dep][i] = suf[dep][i + 1] < a[i] ? suf[dep][i + 1] : a[i];
		pre[dep][mid + 1] = a[mid + 1];
		for(register int i = mid + 2; i <= r; ++i)
			pre[dep][i] = pre[dep][i - 1] < a[i] ? pre[dep][i - 1] : a[i];
		build(k << 1, l, mid, dep + 1);
		build(k << 1 | 1, mid + 1, r, dep + 1);
	}
	inline void init(int _n){
		n = 2;
		while(n < _n)
			n <<= 1;
		lg[0] = -1;
		for(register int i = 1; i <= (n << 1); ++i){
			lg[i] = lg[i >> 1] + 1;
			a[i] = inf;
		}
		build(1, 1, n, 1);
	}
	inline void upd(register int k, register int l, register int r, register int dep, register int id){
		if(l == r)
			return ;
		register int mid = (l + r) >> 1;
		if(id <= mid){
			suf[dep][id] = a[id];
			for(register int i = id - 1; i >= l; --i){
				if(suf[dep][i] <= a[id])
					break;
				suf[dep][i] = a[id];
			}
			upd(k << 1, l, mid, dep + 1, id);
		}
		else{
			pre[dep][id] = a[id];
			for(register int i = id + 1; i <= r; ++i){
				if(pre[dep][i] <= a[id])
					break;
				pre[dep][i] = a[id];
			}
			upd(k << 1 | 1, mid + 1, r, dep + 1, id);
		}
	}
	inline int ask(register int l, register int r){
		if(l == r)
			return a[l];
//		cerr << "ask: " << l << ' ' << r << ' ' << pos[l] << ' ' << pos[r] << '\n';
		register int d = lg[pos[l]] - lg[pos[l] ^ pos[r]];
//		cerr << d << ' ' << suf[d][l] << ' ' << pre[d][r] << '\n';
		return suf[d][l] < pre[d][r] ? suf[d][l] : pre[d][r];
	}
	inline void upd(register int id, register int v){
//		cerr << "cat upd: " << id << ' ' << v << ' ' << n << '\n';
		if(v < a[id]){
			a[id] = v;
			upd(1, 1, n, 1, id);
		}
	}
}
inline int query(register int l, register int r){
	register int x = A[l], y = A[r], ans = inf;
	if(x == y){
		for(register int i = l; i <= r; ++i)
			if(b[i] < ans)
				ans = b[i];
	}
	else{
		for(register int i = l; i <= R[x]; ++i)
			if(b[i] < ans)
				ans = b[i];
		for(register int i = L[y]; i <= r; ++i)
			if(b[i] < ans)
				ans = b[i];
		for(register int i = x + 1; i <= y - 1; ++i)
			if(mn[i] < ans)
				ans = mn[i];
	}
	return ans;
}
inline void upd(register int id, register int x){
//	cerr << "upd: " << id << ' ' << x << '\n';
	h[id] = min(h[id], x);
	if(pre[id] > x){
		pre[id] = x;
		for(register int i = id + 1; i <= R[A[id]]; ++i){
			if(pre[i] <= x)
				break;
			pre[i] = x;
		}
	}
	if(suf[id] > x){
		suf[id] = x;
		for(register int i = id - 1; i >= L[A[id]]; --i){
			if(suf[i] <= x)
				break;
			suf[i] = x;
		}
	}
	if(mn[A[id]] > x){
		mn[A[id]] = x;	
		CatTree::upd(A[id], mn[A[id]]);
	}
}
inline int ask(register int l, register int r){
	register int x = A[l], y = A[r];
	register int mn = suf[l] < pre[r] ? suf[l] : pre[r];
//	cerr << "ask: " << l << ' ' << r << ' ' << mn << '\n';
	if(x + 1 <= y - 1){
		int res = CatTree::ask(x + 1, y - 1);
		if(res < mn)
			return res;
	}
//	cerr << "ask: " << l << ' ' << r << ' ' << mn << '\n';
	return mn;
}
bool End;
signed main(){
//	open("A.in", "A.out");
	n = read(), m = read();
	t = sqrt(n), len = (n + t - 1) / t;
	for(register int i = 1; i <= n; ++i){
		h[i] = pre[i] = suf[i] = inf;
		a[i] = b[i] = read();
		P[a[i]].emplace_back(i);
		V = max(V, a[i]);
		A[i] = (i - 1) / t + 1;
	}
	B = sqrt(V);
//	cerr << "block: " << B << '\n';
	for(register int i = 1; i <= len; ++i){
		L[i] = R[i - 1] + 1;
		R[i] = i * t;
//		cerr << "block: " << L[i] << ' ' << R[i] << '\n';
	}
	R[len] = n;
	for(register int i = 1; i <= m; ++i){
		ans[i] = inf;
		l = read(), r = read(), k = read();
		if(k > V && !fk[k]){
			fk[k] = 1;
			D[0].emplace_back(k);
		}
		if(r - l + 1 <= t && k > B){
			for(register int x = l; x <= r; ++x){
				int res = a[x] % k;
				if(res < ans[i])
					ans[i] = res;
			}
			continue;
		}
//		cerr << "Yes\n";
		E[k].push_back({i, {l, r}});
	}
	for(register int k = 1; k <= B; ++k){
		if(E[k].empty())
			continue;
		for(int i = 1; i <= len; i += 4)
		  mn[i] = mn[i + 1] = mn[i + 2] = mn[i + 3] = inf;
		for(register int i = 1; i <= n; i += 3){
			b[i] = a[i] % k;
			if(b[i] < mn[A[i]])
				mn[A[i]] = b[i];
			b[i + 1] = a[i + 1] % k;
			if(b[i + 1] < mn[A[i + 1]])
				mn[A[i + 1]] = b[i + 1];
			b[i + 2] = a[i + 2] % k;
			if(b[i + 2] < mn[A[i + 2]])
				mn[A[i + 2]] = b[i + 2];
		}
		for(register auto t : E[k])
			ans[t.fi] = query(t.se.fi, t.se.se);
	}
//	cerr << "ask1: " << num1 << '\n';
//	return 0;
	for(register int k = B + 1; k <= V; ++k){
		if(E[k].empty())
			continue;
		for(register int i = 0; i <= V; i += k)
			D[i].emplace_back(k);
	}
//	cerr << len << '\n';
	CatTree::init(len);
//	cerr << "Yes\n";
	for(register int i = 1; i <= len; ++i)
		mn[i] = inf;
	for(register int x = V; x >= 0; --x){
//		cerr << "now: " << x << '\n';
		for(int id : P[x])
			upd(id, x);
		for(register int k : D[x]){
			for(register auto t : E[k]){
				register int res = ask(t.se.fi, t.se.se);
				if(res == inf)
					continue;
				res = res % k;
				if(res < ans[t.fi])
					ans[t.fi] = res;
			}
		}
	}
	for(register int i = 1; i <= m; ++i){
		write(ans[i]);
		pc('\n');
	}
	flush();
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
