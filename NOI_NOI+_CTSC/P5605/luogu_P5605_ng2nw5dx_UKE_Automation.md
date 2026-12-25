### P5605 小 A 与两位神仙

[$\text{Link}$](https://www.luogu.com.cn/problem/P5605)

题目就是让我们求一个离散对数，用 BSGS 直接求的话复杂度是 $O(n\sqrt m)$，显然过不了，我们需要寻找另外的办法。

发现题目中保证 $m=p^{\alpha}$，这让我们联想到原根，因为此时 $m$ 是必定有原根的。有原根对应就有了指标，所以我们对 $x^a\equiv y\pmod m$ 两边同时取指标可得 $a\gamma(x)\equiv \gamma(y)\pmod{\varphi(m)}$。那么这个同余方程有解当且仅当 $\gcd(\gamma(x),\varphi(m))\mid \gamma(y)$，它等价于 $\gcd(\gamma(x),\varphi(m))\mid \gcd(\gamma(y),\varphi(m))$。

接下来我们需要利用原根和阶的性质，根据阶的性质 $\delta_m(a^k)=\dfrac{\delta_m(a)}{\gcd(\delta_m(a),k)}$ 可知：
$$
\begin{aligned}
\delta_m(x)=\delta_m(g^{\gamma(x)})=\frac{\delta_m(g)}{\gcd(\delta_m(g),\gamma(x))}=\frac{\varphi(m)}{\gcd(\varphi(m),\gamma(x))}\\

\delta_m(y)=\delta_m(g^{\gamma(y)})=\frac{\delta_m(g)}{\gcd(\delta_m(g),\gamma(y))}=\frac{\varphi(m)}{\gcd(\varphi(m),\gamma(y))}
\end{aligned}
$$
那么由于 $\gcd(\gamma(x),\varphi(m))\mid \gcd(\gamma(y),\varphi(m))$，有 $\frac{\varphi(m)}{\gcd(\varphi(m),\gamma(y))}\mid \frac{\varphi(m)}{\gcd(\varphi(m),\gamma(x))}$，也就是 $\delta_m(y)\mid \delta_m(x)$。那么原方程有解就等价于这个条件，我们只需要求出这两个阶即可。

求阶的方法并不难，根据阶的性质可以知道，$\delta_m(x)\mid \varphi(m)$，而 $\varphi(m)=(p-1)p^{\alpha-1}$，所以我们用 Pollard-Rho 和 Miller-Rabin 分解质因数，然后利用试除法直接求出阶即可。

```cpp
#include <bits/stdc++.h>
#define il inline
#define int long long
#define ll __int128

using namespace std;

const int Maxn = 2e5 + 5;
const int Inf = 2e9;
const int Mod = 1e9 + 7;
il int qpow(int a, int b, int P = Mod) {int res = 1; for(; b; a = (ll)a * a % P, b >>= 1) if(b & 1) res = (ll)res * a % P; return res;}
template <typename T> il void chkmax(T &x, T y) {x = (x >= y ? x : y);}
template <typename T> il void chkmin(T &x, T y) {x = (x <= y ? x : y);}
template <typename T>
il void read(T &x) {
	x = 0; char ch = getchar(); bool flg = 0;
	for(; ch < '0' || ch > '9'; ch = getchar()) flg = (ch == '-');
	for(; ch >= '0' && ch <= '9'; ch = getchar()) x = (x << 1) + (x << 3) + (ch ^ 48);
	flg ? x = -x : 0;
}
template <typename T>
il void write(T x, bool typ = 1) {
	static short Stk[50], Top = 0;
	x < 0 ? putchar('-'), x = -x : 0;
	do Stk[++Top] = x % 10, x /= 10; while(x);
	while(Top) putchar(Stk[Top--] | 48);
	typ ? putchar('\n') : putchar(' ');
}
il void IOS() {ios::sync_with_stdio(0); cin.tie(0), cout.tie(0);}
il void File() {freopen("in.txt", "r", stdin); freopen("out.txt", "w", stdout);}
bool Beg;

int m, n, x, y;
int prim[15] = {0, 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41};

bool Miller_Rabin(int x) {
	if(x == 2) return 1;
	int t = x - 1, k = 0;
	while(!(t & 1)) t >>= 1, k++;
	for(int i = 1; i <= 13; i++) {
		if(x == prim[i]) return 1;
		int a = qpow(prim[i] % x, t, x), nxt;
		for(int j = 1; j <= k; j++) {
			nxt = (ll)a * a % x;
			if(nxt == 1 && a != 1 && a != x - 1) return 0;
			a = nxt;
		}
		if(a != 1) return 0;
	}
	return 1;
}

mt19937_64 rnd(time(0));
int F(int x, int c, int n) {
	return ((ll)x * x % n + c) % n;
}

int Pollard_Rho(int n, int c) {
	int a, b, i = 1, k = 2, val = 1;
	a = rnd() % (n - 1) + 1, b = a;
	while(1) {
		a = F(a, c, n);
		val = (ll)val * abs(a - b) % n;
		if(i % 127 == 0) {
			int d = __gcd(val, n);
			if(d > 1) return d;
		}
		if(a == b) return n;
		if(++i == k) {
			k <<= 1; b = a;
			int d = __gcd(val, n);
			if(d > 1) return d;
		}
	}
}

int fac[Maxn], tot;
void Div(int x) {
	if(x == 1) return ;
	if(Miller_Rabin(x)) {
		fac[++tot] = x;
		return ;
	}
	int p = x;
	while(p >= x) p = Pollard_Rho(x, rnd() % (x - 1) + 1);
	Div(p), Div(x / p);
}

bool End;
il void Usd() {cerr << (&Beg - &End) / 1024.0 / 1024.0 << "MB " << (double)clock() * 1000.0 / CLOCKS_PER_SEC << "ms\n"; }
signed main() {
	read(m), read(n);
	Div(m); int phi = (fac[1] - 1) * (m / fac[1]);
	tot = 0; Div(phi);
	sort(fac + 1, fac + tot + 1); tot = unique(fac + 1, fac + tot + 1) - fac - 1;
	while(n--) {
		int x, y;
		read(x), read(y);
		int px = phi, py = phi;
		for(int i = 1; i <= tot; i++) {
			while(px % fac[i] == 0 && qpow(x, px / fac[i], m) == 1) px /= fac[i];
			while(py % fac[i] == 0 && qpow(y, py / fac[i], m) == 1) py /= fac[i];
		}
		if(px % py) puts("No");
		else puts("Yes");
	}
    Usd();
	return 0;
}
```
