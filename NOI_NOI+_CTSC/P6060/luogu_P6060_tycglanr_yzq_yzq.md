因为 $n\leq 10^7$ ，所以每个数不会有超过 $8$ 个不同的质因子。

$i=∏p_i^{a_i},D(i)=∏(a_i+1),D(i^k)=∏(ka_i+1)$ 

答案是个关于 $k$ 的 $8$ 次多项式，用欧拉筛先把多项式求出来然后带值就行了。

这个做法很简单，而且支持 $T\leq10^7$ 。

---

但是官方题解的做法更为 educational 些，简单复述一下做法。

定义 $g(d)=∏p_j^{\lfloor\frac{a_j}{k}\rfloor}$ ，然后考虑对 $d|i^k$ 计数，答案 $ans=\sum_{d=1}^{n^k}\lfloor \frac n {g(d)}\rfloor$

这样还是不可做，考虑固定 $g(d)=x$ ，满足 $g(d)=x$ 的 $d$ 是 $k^{w(x)}$ 个。

然后答案变成 $\sum_{i=1}^n k^{w(i)} \lfloor\frac n i\rfloor$ ，整除分块即可，复杂度是 $O(10\sqrt n)$ ， $10$ 是最大质因子个数。

---

实现写的第一种。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define i16 short
#define u16 unsigned i16
#define rep(i, x, y) for(int i = (x); i <= (y); ++i)
#define drep(i, x, y) for(int i = (x); i >= (y); --i)
#define ull unsigned ll
#define pb push_back
#define pii pair<int, int>
#define fi first
#define se second
#define mem(a, b) memset((a), b, sizeof (a))
#define ALL(a) (a).begin(), (a).end()
#define fastio ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
using namespace std;
template<typename T> inline void cmin(T &x, T y) { if(x > y) x = y; }
template<typename T> inline void cmax(T &x, T y) { if(x < y) x = y; }
template<typename T> struct LSH {
	vector<T> b; LSH() { b.clear(); } 
	inline void ins(T x) { b.pb(x); }
	inline void build() { sort(ALL(b)), b.erase(unique(ALL(b)), b.end()); }
	inline int q(T x) { return lower_bound(ALL(b), x) - b.begin(); }
	inline T operator [](int x) { return b[x]; }
};
// \Mul (k * x + 1)
const int N = 1e7, mod = 998244353;
int s[N + 5][9], T, n, k, mi[N + 5], p[N + 5], cnt; 
i16 f[N + 5], lim[N + 5]; bool vis[N + 5];
inline void add(int &x, int y) {
	x += y; if(x >= mod) x -= mod;
}
inline void Prime(int n = N) {
	vis[1] = 1;
	rep(i, 2, n) {
		if(!vis[i]) mi[i] = i, p[++cnt] = i, f[i] = 1;
		rep(j, 1, cnt) {
			int x = p[j] * i;
			if(x > n) break;
			vis[x] = 1, mi[x] = p[j];
			if(i % p[j] == 0) { f[x] = f[i] + 1, mi[x] = mi[i] * p[j]; break; }
			else f[x] = 1;
		}
	}
	s[1][0] = 1;
	rep(i, 2, n) {
		int x = i / mi[i];
		lim[i] = lim[x] + 1;
		rep(j, 0, lim[x])
			add(s[i][j], s[x][j]);
		rep(j, 1, lim[i])
			s[i][j] = (s[i][j] + 1ll * s[x][j - 1] * f[i]) % mod;
	}
	rep(i, 2, n) rep(j, 0, 8) add(s[i][j], s[i - 1][j]);
}
int main() {
	Prime(); fastio;
	int T; cin >> T;
	while(T--) {
		int n, k; cin >> n >> k;
		int res = 0;
		drep(i, 8, 0) res = (1ll * res * k + s[n][i]) % mod;
		cout << res << '\n';
	}
	return 0;
}
```
