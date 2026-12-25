唐龙题。

### 思路：

首先 $E^2 - O^2$ 转化成 $E + O$ 与 $E - O$ 的乘积；那么显然 $E + O$ 是所有合法的选择方案数，对于 $E - O$ 是偶数减去奇数，怎么组合意义一下？

经典的，对于一个奇数，将它拆分后必然是若干个偶数和奇数个奇数的和，于是想到，我选择一个偶数的权值为 $1$，选择一个奇数的权值为 $-1$，所有选择方案下选择的数的权值乘积的和就是 $E - O$。

现在的问题是合法性，即保证任意两个点之间不存在长度为奇数的路径，这是一个很经典的限制了，考虑对于每个连通块分别处理：

- 如果当前连通块是二分图，显然，左部到右部的路径长度一定是奇数，同部之间的路径长度一定是偶数；于是将该连通块划分为 $S, T$，那么在当前连通块选点时，要么都在 $S$ 中，要么都在 $T$。

- 否则该连通块不是二分图，说明存在奇环，则如果存在长度为偶数的路径，我再去奇环走一圈再原路返回，路径长度就是奇数了；于是该连通块中任意两点都存在长度为奇数的路径，则如果要选该连通块的点，只能选其中的一个点。

你发现问题转化为对于每个连通块选点有限制，带权，求最后恰好选 $k$ 的方案数，考虑 GF。

对于每个连通块：

- 若是二分图，设 $a = |S|, b = |T|$：
  - 那么对于 $E + O$ 来说，选其中一个部的 $k$ 个点方案是 $\binom{siz}{k}$，于是：

$$F_{E + O}(x) = (1 + x)^a + (1 + x)^b - 1$$

  - 对于 $E - O$ 来说，奇数权值点还带了个 $-1$ 的权值，设左右两边奇数权值点数分别为 $la, rb$，则：

  $$F_{E - O}(x) = (1 + x)^{a - la}(1 - x)^{la} + (1 + x)^{b - rb} (1 - x)^{rb} - 1$$

  - 这里面减一是因为不选时不需要区分选 $S$ 还是 $T$。

- 若不是二分图，设 $a$ 为连通块大小：

  - 那么对于 $E + O$ 来说：

    $$F_{E + O}(x) = 1 + ax$$

  - 对于 $E - O$ 来说，设 $b$ 为其中奇数权值点个数，则：
 
    $$F_{E - O}(x) = 1 + (a - b)x - bx = 1 + (a - 2b)x$$
 
于是将所有连通块的 GF 卷起来后的第 $k$ 项就是我们的答案，使用分治 NTT 卷即可，时间复杂度为 $O(n \log^2 n)$。

轻微卡常。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned int uint;
typedef unsigned long long ull;
typedef long long ll;
#define re register
const int N = 524288 + 10;
const int mod = 998244353, g = 3;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
inline void getadd(re int &x, re int y){
	x = (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline int add(re int x, re int y){
	return (x + y >= mod) ? (x + y - mod) : (x + y);
}
inline void getdec(re int &x, re int y){
	x = (x < y) ? (x - y + mod) : (x - y);
}
inline int dec(re int x, re int y){
	return (x < y) ? (x - y + mod) : (x - y);
}
int n, m, cnt, k, u, v, point, rpoint;
namespace NTT{
	int F[N], G[N], ans[N], R[N], poww[N];
	inline int qpow(re int a, re int b){
		int ans = 1;
		while(b){
			if(b & 1)
			  ans = 1ll * ans * a % mod;
			a = 1ll * a * a % mod;
			b >>= 1;
		}
		return ans;
	}
	inline void NTT(re int* A, re int n){
		for(re int i = 0; i < n; ++i)
		  if(i < R[i])
		    swap(A[i], A[R[i]]);
		for(re int siz = 1; siz < n; siz <<= 1){
			re int base = poww[siz << 1];
			for(re int l = 0; l < n; l += (siz << 1)){
				re int now = 1;
				for(re int i = 0; i < siz; ++i){
					re int x = A[l + i], y = 1ll * A[l + i + siz] * now % mod;
					A[l + i] = add(x, y);
					A[l + i + siz] = dec(x, y);
					now = 1ll * now * base % mod;
				}
			}
		}
	}
	inline void INTT(re int *A, re int n){
		NTT(A, n);
		reverse(A + 1, A + n);
		re int inv = qpow(n, mod - 2);
		for(re int i = 0; i < n; i++)
		  A[i] = 1ll * A[i] * inv % mod;	
	}
	inline vector<int> solve(re vector<int> A, re vector<int> B){
		re int n = min((int)A.size() - 1, k), m = min((int)B.size() - 1, k);
		re int lim = 1;
		while(lim <= n + m){
			lim <<= 1;
			poww[lim] = qpow(g, (mod - 1) / lim);
		}
		for(re int i = 0; i < lim; ++i)
		  R[i] = (R[i >> 1] >> 1) + (i & 1) * (lim >> 1);
		for(re int i = 0; i < lim; ++i)
		  F[i] = (i <= n) ? A[i] : 0;
		for(re int i = 0; i < lim; ++i)
		  G[i] = (i <= m) ? B[i] : 0;
		NTT(F, lim);
		NTT(G, lim);
		for(re int i = 0; i < lim; ++i)
		  ans[i] = 1ll * F[i] * G[i] % mod;
		INTT(ans, lim);
		vector<int> C;
		for(re int i = 0; i <= min(n + m, k); ++i)
		  C.push_back(ans[i]);
		return C;
	}
};
bool flag;
int a[N], num[2], siz[2];
int fac[N], ifac[N];
vector<int> EO[N], E_O[N];
bool vis[N], col[N];
vector<int> E[N];
inline void adde(re int u, re int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
inline void dfs(re int u){
	++point;
	rpoint += (a[u] & 1);
	vis[u] = 1;
	++siz[col[u]];
	num[col[u]] += (a[u] & 1);
	for(auto v : E[u]){
		if(vis[v]){
			if(col[v] ^ col[u] ^ 1)
			  flag = 0;
		}
		else{
			col[v] = col[u] ^ 1;
			dfs(v);
		}
	}
}
inline void init(re int LIM){
	fac[0] = 1;
	for(re int i = 1; i <= LIM; ++i)
	  fac[i] = 1ll * i * fac[i - 1] % mod;
	ifac[LIM] = NTT::qpow(fac[LIM], mod - 2);
	for(re int i = LIM - 1; i >= 0; --i)
	  ifac[i] = 1ll * (i + 1) * ifac[i + 1] % mod;
}
inline int binom(re int n, re int m){
	return 1ll * fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}
inline vector<int> solve(re vector<int> *X, re int l, re int r){
	if(l == r)
	  return X[l];
	re int mid = (l + r) >> 1;
	return NTT::solve(solve(X, l, mid), solve(X, mid + 1, r));
}
int main(){
	n = read(), m = read(), k = read();
	init(n);
	for(re int i = 1; i <= n; ++i)
	  a[i] = read();
	while(m--){
		u = read(), v = read();
		adde(u, v);
	}
	re int sum = 0;
	for(re int u = 1; u <= n; ++u){
		if(vis[u])
		  continue;
		++cnt;
		flag = 1;
		siz[0] = siz[1] = num[0] = num[1] = point = rpoint = 0;
		dfs(u);
		if(flag){
			re int a = siz[0], b = siz[1], la = num[0], rb = num[1];
			sum += max(a, b);
			re vector<int> V;
			for(int i = 0; i <= max(a, b); ++i){
				int now = 0;
				if(i <= a)
				  getadd(now, binom(a, i));
				if(i <= b)
				  getadd(now, binom(b, i));
				if(!i)
				  now = 1;
				V.push_back(now);
			}
			EO[cnt] = V;
			V.clear();
			re vector<int> f, g;
			for(int i = 0; i <= a - la; ++i)
			  f.push_back(binom(a - la, i));
			for(int i = 0; i <= la; ++i){
				if(i & 1)
				  g.push_back(mod - binom(la, i));
				else
				  g.push_back(binom(la, i));
			}
			re auto h1 = NTT::solve(f, g);
			f.clear(), g.clear();
			for(int i = 0; i <= b - rb; ++i)
			  f.push_back(binom(b - rb, i));
			for(int i = 0; i <= rb; ++i){
				if(i & 1)
				  g.push_back(mod - binom(rb, i));
				else
				  g.push_back(binom(rb, i));
			}
			re auto h2 = NTT::solve(f, g);
			for(int i = 0; i <= max(a, b); ++i){
				int now = 0;
				if(i <= a)
				  getadd(now, h1[i]);
				if(i <= b)
				  getadd(now, h2[i]);
				if(!i)
				  now = 1;
				V.push_back(now);
			}
			E_O[cnt] = V;
		}
		else{
			++sum;
			re int a = point, b = rpoint;
			EO[cnt] = {1, a};
			E_O[cnt] = {1, (a - 2 * b + mod) % mod};
			// assert((a - 2 * b + mod) % mod >= 0);
		}
	}
	if(sum < k){
		puts("0");
		return 0;
	}
	re auto Y = solve(E_O, 1, cnt);
	if(!Y[k]){
		puts("0");
		return 0;
	}
	re auto X = solve(EO, 1, cnt);
	write(1ll * X[k] * Y[k] % mod);
	// cerr << "E + O: \n";
	// for(int i = 1; i <= cnt; ++i){
	// 	for(auto v : EO[i])
	// 	  cerr << v << ' ';
	// 	cerr << '\n';
	// }
	// cerr << "E - O: \n";
	// for(int i = 1; i <= cnt; ++i){
	// 	for(auto v : E_O[i])
	// 	  cerr << v << ' ';
	// 	cerr << '\n';
	// }
	return 0;
}
```
