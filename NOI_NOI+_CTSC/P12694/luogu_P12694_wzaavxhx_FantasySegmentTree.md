今日由于质因数分解指数多了 $1$ 虚空调题 1d，因此特意写一篇题解造福后人。

### 题意

给定三个非负整数 $A,B,K$，求出满足：
- $X^A \equiv B \pmod{(2\times K + 1)}$ 
- $X$ 在范围 $[0, 2K]$ 内

的 $X$ 的个数。

### 做法

首先 $2K+1$ 不是质数的幂次，看着就很不爽，因此直接质因数分解，这样等会儿求解的时候有原根。最后的答案就是对应的 $X^A \equiv B\pmod {p_i^{c_i}}$ 的答案相乘，因为对于 $2K+1$ 的模数也是 $B$ 当且仅当对于每个质数幂次的模数都是 $B$。

设某个质数幂次为 $p^c$，考虑如何求解 $X^A \equiv B\pmod {p^c}$。

分三类讨论。以下设 $v_p(x)$ 表示 $x$ 中 $p$ 的幂次。难度由绿到红依次递增。

:::success[$p^c \mid B$]
这种情况应该是最简单的。

设 $v_p(X) = t$，则需满足 $ta \geq c$，那么有 $t \geq \left \lceil \dfrac{c}{a}\right \rceil$。故总共有 $p^{c -  \lceil \frac{c}{a}\rceil}$ 种情况。
:::

:::warning[$\gcd(p^c, B) = 1$]
首先由于 $p^c$ 是质数的幂次，因此有原根 $g$。

紧接着，设 $X \equiv g^s \pmod{p^c}, B \equiv g^t \pmod{p^c}$，则有

$$As \equiv t \pmod{\varphi(p^c)}$$

也就是

$$As + \varphi(p^c)w = t$$

那么这个方程有解的必要条件就是

$$\gcd(A, \varphi(p^c)) | t$$

否则直接返回无解即可。

接下来求

$$As \equiv t\pmod {\varphi(p^c)}$$

的解的个数。

不妨设 $d =\gcd(A, \varphi(p^c)), A' = \dfrac{A}{d}, t' = \dfrac{t}{d}, h = \dfrac{\varphi(p^c)}{d}$。

那么 

$$A's \equiv t'\pmod{h}$$

由于 $\gcd(A', h) = 1$，因此该方程在 $[0, h')$ 中只有一个解。

由于一开始把范围除以了 $\gcd(A, \varphi(p^c))$，因此最终解数要乘回去，也就是 $\gcd(A, \varphi(p^c))$。
:::

:::error[$\gcd(p^c, B) \ne 1 \land p^c \nmid B$]

显然应该要转化为 $\gcd(p^c, B) = 1$ 的情况。

不妨设 $v_p(B)=\alpha_1, v_p(X)=\alpha_2$，则有 $B = p^{\alpha_1} q_1, X = p^{\alpha_2} q_2$，其中 $p \nmid q_1, p \nmid q_2$。则

$$p^{\alpha_2A}q_2^A \equiv p^{\alpha_1}q_1\pmod {p^c}$$

故一定有 $\alpha_2A = \alpha_1$，若 $A \nmid \alpha_1$，则显然无解。

那么我们就把这个问题变成了一个子问题。

$$q_2^{A}\equiv q_1\pmod{ p^{c-\alpha_1}}$$

这个同余方程的解的数量可以通过上面的第二部分算出。

但是原方程和转化后的同余方程解的数量是不同的。

由于转化后的方程解的范围是 $[0, p^{c-\alpha_1})$，而转化前方程解的范围是 $[0， p^{c-\alpha_2})$，因此解的数量应当乘以 $p^{\alpha_1 -\alpha_2}$ 才是最终答案。
:::

于是这题就解决了。

```cpp
#include <iostream>
#include <vector>
#include <map>
#include <cmath>
#define inf 1000000000000000000ll
 
using namespace std;

long long A, B, K;

vector <pair <long long, long long> > fac;

long long gcd(long long x, long long y) {
	if(y == 0) return x;
	return gcd(y, x % y);
}

long long ksm(long long x, long long y, long long mod) {
	long long ans = 1;
	while(y) {
		if(y & 1) ans = ans * x % mod;
		x = x * x % mod, y >>= 1;
	}
	return ans;
}

void calc_pf(long long x) {
	for(long long i = 2; i * i <= x; i++) {
		if(x % i == 0) {
			long long t = 0;
			while(x % i == 0) x /= i, t++;
			fac.push_back(make_pair(i, t));
		}
	}
	if(x != 1) fac.push_back(make_pair(x, 1));
}

long long calc_phi(long long x) {
	long long pp = x;
	for(long long i = 2; i * i <= x; i++) {
		if(x % i == 0) {
			pp = pp / i * (i - 1);
			while(x % i == 0) x /= i;
		}
	}
	if(x > 1) pp = pp / x * (x - 1);
	return pp;
}

long long calc_pr(long long x) {
	if(x == 2) return 1;
	long long p = calc_phi(x), tmp = p;
	vector <long long> dd;
	for(long long i = 2; i * i <= tmp; i++) {
		if(tmp % i == 0) {
			long long t = 1;
			while(tmp % i == 0) tmp /= i, t++;
			dd.push_back(i);
		}
	}
	if(tmp != 1) dd.push_back(tmp);
	for(long long i = 2; ; i++) {
		if(ksm(i, p, x) != 1) continue;
		long long flag = 1;
		for(long long tt : dd) {
			if(ksm(i, p / tt, x) == 1) {
				flag = 0;
				break;
			}
		}
		if(flag) {
			return i;
		}
	}
}


long long BSGS(long long a, long long b, long long p) {
	map <long long, long long> mp;
	a %= p, b %= p;
	if(b == 0) return p;
	long long st = b, init = 1, T = sqrt(p) + 1;
	mp[st] = 0;
	for(long long i = 1; i <= T; i++) {
		st = st * a % p, mp[st] = i;
	}
	init = ksm(a, T, p);
	long long ts = 1;
	for(long long i = 1; i <= T; i++) {
		ts = ts * init % p;
		if(mp.count(ts)) {
			long long ttt = i * T - mp[ts];
			if(ttt >= 0) return ttt;
		}
	}
	return -1;
}

long long calc(long long a, long long b, long long p, long long po) {
	long long s = ksm(p, po, inf);
	b %= s;
	if(b == 0) {
		return ksm(p, po - (po + a - 1) / a, inf);
	} else {
		if(b % p == 0) {
			long long cnst = 0, pp = b;
			while(pp % p == 0) cnst++, pp /= p;
			if(cnst % a) return 0;
			long long npo = po - cnst;
			long long ptt = ksm(p, cnst - cnst / a, inf);
			return calc(a, pp, p, npo) * ptt;
		}
		long long g = calc_pr(s), t = calc_phi(s);
		long long q = BSGS(g, b, s);
		if(q == -1) return 0;
		if(q % gcd(a, t)) return 0;
		else return gcd(a, t);
	} 
}

void solve() {
	cin >> A >> B >> K;
	K = K << 1 | 1;
	calc_pf(K);
	long long ans = 1;
	for(auto s : fac) {
		ans *= calc(A, B, s.first, s.second);
		if(ans == 0) break;
	}
	cout << ans << endl;
}

void init() {
	fac.clear();
}

int main() {
//	cout << calc_phi(91);
//	cout << BSGS(5, 33, 58);
	long long T;
	cin >> T;
	while(T--) {
		init();
		solve();
	}
}
```
