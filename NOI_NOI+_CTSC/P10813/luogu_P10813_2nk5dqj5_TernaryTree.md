区分了做过 ARC160F 和没做过的选手，还好我做过。

经典的 trick 是，将原序列看做 $n$ 个 $01$ 序列，如果每个 $01$ 序列都满足条件那么原序列满足条件。$01$ 序列只有 $2^n$ 个，暴力处理出来满足条件的。

然后我们就得到了一个路径计数状物。具体地，我们要计算全集 $U$ 到 $0$ 的某个长度 $i$ 的路径数，其中一个合法集合向一个合法真子集连边，然后乘上 $\dbinom{V}i$ 的系数求和即可。有显然的 dp：

$$f_{i,S}=[S \text{ is valid}]\sum_{T\subsetneq S} f_{i-1, T}$$

这就是高维前缀和板子了，总复杂度 $\Theta((n^2+m)2^n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define fs first
#define sc second
#define ls (u << 1)
#define rs (u << 1 | 1)
#define mid ((l + r) >> 1)
#define lc ls, l, mid
#define rc rs, mid + 1, r
#define rep(i, l, r) for (int i = (l); i <= (r); ++i)
#define per(i, r, l) for (int i = (r); i >= (l); --i)
#define gc getchar
#define pc putchar

using namespace std;
using pii = pair<int, int>;
using vi = vector<int>;

const int maxn = 18;
const int maxm = 5e2 + 10;
const int mod = 1e9 + 7;
const bool multidata = 0;

template<typename T = int>
T read() {
	T x = 0, f = 1; char c = gc();
	while (c < '0' || c > '9') { if (c == '-') f = -f; c = gc(); }
	while (c >= '0' && c <= '9') x = x * 10 + c - '0', c = gc();
	return x * f;
}

template<typename T = int>
void write(T x) {
	if (x < 0) pc('-'), x = -x;
	if (x < 10) return void (pc(x + '0'));
	write<T>(x / 10), pc(x % 10 + '0');
}

int n, V, m, ans;
pii e[maxm];
int v[1 << maxn];
int f[maxn + 1][1 << maxn], g[maxn + 1][1 << maxn];
int C[maxn + 1];

int power(int a, int b, int p = mod) {
	int t = 1; a %= p;
	while (b) {
		if (b & 1) t = t * a % p;
		a = a * a % p, b >>= 1;
	}
	return t;
}

void fake_main() {
	n = read(), V = read(), m = read();
	rep(i, 1, m) e[i].fs = read() - 1, e[i].sc = read() - 1;
	C[0] = 1; 
	rep(i, 1, n) C[i] = C[i - 1] * (V - i + 1) % mod * power(i, mod - 2) % mod;
	rep(i, 0, (1 << n) - 1) {
		int s = i;
		rep(j, 1, m) {
			int u = e[j].fs, v = e[j].sc;
			if ((s >> u & 1) && !(s >> v & 1)) s ^= (1 << u) ^ (1 << v); 
		}
		if (!s || (s + (s & -s)) == (1 << n)) v[i] = 1;
	}
	f[0][0] = 1;
	rep(i, 1, n) {
		rep(s, 0, (1 << n) - 1) g[i - 1][s] = f[i - 1][s];
		rep(j, 0, n - 1) rep(s, 0, (1 << n) - 1) if (s >> j & 1) (g[i - 1][s] += g[i - 1][s ^ (1 << j)]) %= mod;
		rep(s, 0, (1 << n) - 1) f[i][s] = v[s] * (g[i - 1][s] - f[i - 1][s] + mod) % mod;
		(ans += f[i][(1 << n) - 1] * C[i] % mod) %= mod;
	}
	write(ans);
}

signed main() {
	int T = multidata ? read() : 1;
	while (T--) fake_main();
	return 0;
}
```
