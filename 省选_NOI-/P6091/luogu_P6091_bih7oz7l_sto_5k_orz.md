当 $a^b\equiv 1\pmod p$ 时，且此时 $b$ 是满足这一条件的最小正整数解，我们称 $a$ 膜 $p$ 的阶为 $b$。记作 $\delta_p(a)$。

四个性质：

1. $a,a^2\cdots a^{\delta_p(a)}$ 膜 $p$ 后互不相同。

考虑反证法，设 $a^i\equiv a^j\pmod p,i,j\le \delta_p(a)$，则 $a^{j-i}\equiv 1\pmod p$，$j-i<\delta_p(a)$，与最小性矛盾。

2. 若 $a^x\equiv 1\pmod p$，则 $\delta_p(a)\mid x$。

令 $y=\delta_p(a)$。

继续考虑反证法，令 $x=ky+b,b<y$。

则 $a^b\equiv a^{ky}\times a^b\equiv 1\pmod p$，与阶的最小性矛盾。

3. 若 $\gcd(a,p)=\gcd(b,p)=1$，则 $\delta_p(a)\delta_p(b)=\delta_p(ab)$ 的充要条件是 $\gcd(\delta_p(a),\delta_p(b))=1$。

必要性：

显然 $a^{\delta_p(a)}\equiv b^{\delta_p(b)}\equiv 1\pmod p$。

所以 $ab^{\operatorname{lcm}(\delta_p(a),\delta_p(b))}\equiv 1\pmod p$。

由性质二得 $\delta_p(ab)\mid \operatorname{lcm}(\delta_p(a),\delta_p(b))$。

即 $\delta_p(a)\delta_p(b)\mid \operatorname{lcm}(\delta_p(a),\delta_p(b))$。

又因为 $\delta_p(a)\delta_p(b)=\operatorname{lcm}(\delta_p(a),\delta_p(b))\times \gcd(\delta_p(a),\delta_p(b))$，

所以 $\gcd(\delta_p(a),\delta_p(b))=1$。

充分性：
$$
(ab)^{\delta_p(ab)}\equiv 1\pmod p
$$

$$
(ab)^{\delta_p(ab)\delta_p(b)}\equiv 1\pmod p
$$

$$
a^{\delta_p(ab)\delta_p(b)}\equiv 1\pmod p
$$

$$
\delta_p(a)\mid \delta_p(ab)\delta_p(b)
$$

又因为 $\gcd(\delta_p(a),\delta_p(b))=1$，得 $\delta_p(a)\mid \delta_p(ab)$。

同理可得 $\delta_p(b)\mid \delta_p(ab)$。

由于 $\gcd(\delta_p(a),\delta_p(b))=1$，则 $\delta_p(a)\delta_p(b)=\delta_p(ab)$。

重新推一遍：

$$
(ab)^{\delta_p(ab)}\equiv 1\pmod p
$$

$$
(ab)^{\delta_p(a)\delta_p(b)}\equiv 1\pmod p
$$

$$
(a^{\delta_{p}(a)})^{\delta_p(b)} (b^{\delta_p(b)})^{\delta_p(a)}\equiv 1\pmod p
$$

得 $\delta_p(ab)\mid \delta_p(a)\delta_p(b)$。

结合上式，得 $\delta_p(a)\delta_p(b)=\delta_p(ab)$。

性质 $4$：

若 $\gcd(a,p)=1$，则 $\delta_p(a^k)=\dfrac{\delta_p(a)}{\gcd(\delta_p(a),k)}$。

证明：
$$
a^{k\delta_p(a^k)}=(a^k)^{\delta_p(m)\delta_p(a^k)}\equiv 1\pmod p\\
\delta_p(a)\mid k\delta_p(a^k)\\
\dfrac{\delta_p(a)}{\gcd(\delta_p(a),k)}\mid \delta_p(a^k)
$$
又有
$$
(a^k)^{\frac{\delta_p(a)}{\gcd(\delta_p(a),k)}}=(a^{\delta_p(a)})^{\frac{k}{\gcd(\delta_p(a),k)}}\equiv 1\pmod p
$$

$$
\delta_p(a^k)\mid \dfrac{\delta_p(a)}{\gcd(\delta_p(a),k)}
$$

综上，$\delta_p(a^k)=\dfrac{\delta_p(a)}{\gcd(\delta_p(a),k)}$。

原根：若 $\varphi(m)=\delta_m(a)$ 且 $\gcd(a,m)=1$，则我们称 $m$ 是 $a$ 的原根。

一个数 $x$ 存在原根当且仅当 $x\in \{2,4,p^k,2p^k\}$，其中 $k$ 为正整数。

显然若一个数 $g$ 为 $m$ 的原根，则 $g,g^2,\cdots g^{\varphi(m)}$构成模 $m$ 意义下的既约剩余系，由于 $\gcd(g,m)=1$，所以 $\gcd(g^x,m)=1$，且剩余系各个数互不相等。

由于性质一，原根一定在 $g,g^2,g^3\cdots g^{\varphi(m)}$ 之间。

王元于 $1959$ 年证明了，若 $m$ 有原根，则最小原根是 $m^{0.25}$ 级别的，所以我们可以直接枚举最小原根 $g$。

线性筛 $\varphi$，然后枚举 $k$，排个序输出即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N = 1000010;
int phi[N], cnt, p[N / 10];
bool isp[N]; int n;
#define ctz __builtin_ctz
inline int gcd(int a, int b) {
    int az = ctz(a), bz = ctz(b), z = (az > bz) ? bz : az, t; b >>= bz;
    while(a) a >>= az, t = a - b, az = ctz(t), b = min(a, b), a = t < 0ll ? -t : t;
    return b << z;
}
void init(const int n = 1000000) {
	for(int i = 2; i <= n; i++) {
//		cout << i << '\n';
		if(!isp[i]) {
			phi[i] = i - 1;
			p[++cnt] = i;
		}
		for(int j = 1; i * p[j] <= n; j++) {
//			cout << j << '\n';
			isp[i * p[j]] = 1;
			if(i % p[j] == 0) {
				phi[i * p[j]] = phi[i] * p[j];
				break;
			}
			phi[i * p[j]] = phi[i] * phi[p[j]];
		}
	}
}
int Pow(int a, int b, int p) {
	int ans = 1;
	while(b) {
		if(b & 1) ans = 1ll * ans * a % p;
		a = 1ll * a * a % p;
		b >>= 1;
	}
	return ans;
}
vector<int> d, g;
bool check(int x) {
	if(Pow(x, phi[n], n) != 1) return 0;
	for(int y: d) {
		if(Pow(x, y, n) == 1) return 0;
	}
	return 1;
}
signed main() {
	
	ios::sync_with_stdio(0);
	int D, T; cin >> T;
	init();
	while(T--) {
		cin >> n >> D;
//		cout << n << ' ' << D << '\n';
		d.clear();
		int P = phi[n];
//		exit(0);
		for(int i = 1; p[i] * p[i] <= P; i++) {
			if(P % p[i] == 0) {
				d.push_back(phi[n] / p[i]);
				while(P % p[i] == 0) P /= p[i];
			}
		}
//		exit(0);
		if(P > 1) d.push_back(phi[n] / P);
		g.clear();
		for(int i = 1; i <= n; i++) {
			if(check(i)) {
				g.push_back(i);
				break;
			}
		}
		if(g.empty()) {
			cout << "0\n\n";
			continue;
		}
		int mul = g[0];
//		cout << "lim = " << phi[phi[n]] << ' ' << phi[n] << '\n';
//		cout << "g = " << g[0] << '\n'; 
		for(int i = 2; i <= n && g.size() < phi[phi[n]]; i++) {
			mul = 1ll * mul * g[0] % n;
//			cout << "i = " << i << " mul = " << mul << '\n';
			if(gcd(i, phi[n]) == 1) g.push_back(mul);
		}
		stable_sort(g.begin(), g.end());
//		cout << "size = ";
		cout << g.size() << '\n';
//		for(int x: g) cout << x << '\n';
		for(int i = D - 1; i < g.size(); i += D) cout << g[i] << ' ';
		cout << '\n';
	}
	return 0;
}
```

后记：

是时候退役了。

OIer 在学校过得很难受，也许成为 whker 会好些。

2024 年 qzez 自主招生结束后，我将~~强势~~回归。

如果没考上，中考。

以后每周一下午会上线，晚上可能会上线几分钟。

这大概是我最后一篇题解了。

申请禁言了，有事私信。

祝大家学好 OI，学好 whk。

一点数据：

不算上这篇题解，我在洛谷一共通过了 75 篇题解，这也许是我对洛谷最后的回报了吧。
