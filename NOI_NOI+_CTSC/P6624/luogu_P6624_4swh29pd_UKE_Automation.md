### P6624 [省选联考 2020 A 卷] 作业题

[$\text{Link}$](https://www.luogu.com.cn/problem/P6624)

首先看到题目中的 $\gcd$，想到欧拉反演：
$$
\begin{aligned}
ans=& \left(\sum w_{e_i} \right)\times \gcd(w_{e_i})\\
=& \left(\sum w_{e_i} \right)\times \sum_{d\mid w_{e_i}} \varphi(d)\\
=& \sum_{d=1}^{w} \varphi(d) \times \sum_{d\mid w_{e_i}} w_{e_i} 
\end{aligned}
$$
所以我们枚举一下 $\gcd$，然后保留所有是 $d$ 倍数的边，求出所有生成树边权和的和即可。这容易让我们联想到矩阵树定理，不过矩阵树定理求解的是生成树边权积之和，我们需要一些转化。最简单的想法是把边权放到指数上，构造 $x^{w_i}$，不过这样的话难以操作且复杂度过高。我们采用另一种方法，把边权记为 $w_ix+1$，这样我们只需要求出乘积的一次项系数就是边权和了。

那么这样的话我们做乘除法操作的时候就不用管二次项了，于是有如下运算规则：

- $(a+bx)(c+dx)=ac+(bc+ad)x$。
- $\dfrac{1}{a+bx}=\dfrac{b}{a}-\dfrac{b}{a^2} x$。

构造出矩阵后直接高斯消元求解行列式即可，复杂度是 $O(n^3 V)$ 的。直接跑比较紧张，我们可以用一点优化，显然只有 $d$ 的倍数出现了至少 $n-1$ 次时我们才需要求解，那么总的因子个数是 $\sum \sigma_0(w_i)$，所以我们至多跑 $\tfrac{\sum \sigma_0(w_i)}{n-1}$ 次，复杂度应该是 $O(n^2\sum \sigma_0(w_i))$ 的，上界是一个 $O(n^4\sqrt V)$，可以通过。


```cpp
#include <bits/stdc++.h>
#define il inline

using namespace std;

const int Maxn = 2e5 + 5;
const int Inf = 2e9;
const int Mod = 998244353;
il int Add(int x, int y) {return x + y >= Mod ? x + y - Mod: x + y;} il void pls(int &x, int y) {x = Add(x, y);}
il int Del(int x, int y) {return x - y < 0 ? x - y + Mod : x - y;} il void sub(int &x, int y) {x = Del(x, y);}
il int qpow(int a, int b) {int res = 1; for(; b; a = 1ll * a * a % Mod, b >>= 1) if(b & 1) res = 1ll * res * a % Mod; return res;}
il int Inv(int a) {return qpow(a, Mod - 2);}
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

int n, m;
int u[Maxn], v[Maxn], w[Maxn];
int tot[Maxn];

void divd(int x) {
	for(int i = 1; i <= x / i; i++) {
		if(x % i == 0) {
			tot[i]++;
			if(i * i != x) tot[x / i]++;
		}
	}
}
int phi[Maxn], prim[Maxn], cnt, vis[Maxn];
void init(int N) {
	phi[1] = 1;
	for(int i = 2; i <= N; i++) {
		if(!vis[i]) phi[i] = i - 1, prim[++cnt] = i;
		for(int j = 1, x; (x = prim[j] * i) <= N; j++) {
			vis[x] = 1;
			if(i % prim[j] == 0) {
				phi[x] = phi[i] * prim[j];
				break;
			}
			phi[x] = phi[i] * (prim[j] - 1);
		}
	}
}

struct Poly {
	int a, b;
	Poly operator + (Poly y) {return {Add(a, y.a), Add(b, y.b)};}
	Poly operator - (Poly y) {return {Del(a, y.a), Del(b, y.b)};}
	Poly operator * (Poly y) {return {1ll * a * y.a % Mod, Add(1ll * b * y.a % Mod, 1ll * a * y.b % Mod)};}
	Poly operator * (int y) {return {1ll * a * y % Mod, 1ll * b * y % Mod};}
	Poly inv(Poly y) {return {Inv(y.a), 1ll * (Mod - y.b) * Inv(1ll * y.a * y.a % Mod) % Mod};}
	Poly operator / (Poly y) {return *this * inv(y);}
}mat[40][40];

int Det() {
	Poly ret = {1, 0};
	for(int i = 1; i < n; i++) {
		for(int j = 1; j < n; j++) {
			if(j < i && (mat[j][j].a || mat[j][j].b)) continue;
			if(mat[j][i].a || mat[j][i].b) {
				swap(mat[i], mat[j]);
				if(i != j) ret = ret * (Mod - 1);
				break;
			}
		}
		for(int j = 1; j < n; j++) {
			if(i == j) continue;
			Poly inv = mat[j][i] / mat[i][i];
			for(int k = 1; k < n; k++) mat[j][k] = mat[j][k] - inv * mat[i][k];
		}
	}
	for(int i = 1; i < n; i++) ret = ret * mat[i][i];
	return ret.b;
}

int G(int d) {
	for(int i = 1; i <= n; i++) for(int j = 1; j <= n; j++) mat[i][j] = {0, 0};
	for(int i = 1; i <= m; i++) {
		if(w[i] % d) continue;
		mat[u[i]][v[i]] = mat[u[i]][v[i]] - (Poly){1, w[i]};
		mat[v[i]][u[i]] = mat[v[i]][u[i]] - (Poly){1, w[i]};
		mat[u[i]][u[i]] = mat[u[i]][u[i]] + (Poly){1, w[i]};
		mat[v[i]][v[i]] = mat[v[i]][v[i]] + (Poly){1, w[i]};
	}
	return Det();
}

bool End;
il void Usd() {cerr << (&Beg - &End) / 1024.0 / 1024.0 << "MB " << (double)clock() * 1000.0 / CLOCKS_PER_SEC << "ms\n"; }
int main() {
	read(n), read(m);
	int mx = 0;
	for(int i = 1; i <= m; i++) {
		cin >> u[i] >> v[i] >> w[i];
		divd(w[i]); chkmax(mx, w[i]);
	}
	init(mx);
	int ans = 0;
	for(int i = 1; i <= mx; i++) {
		if(tot[i] >= n - 1) {
			pls(ans, 1ll * phi[i] * G(i) % Mod);
		}
	}
	write(ans);
    Usd();
	return 0;
}

```
