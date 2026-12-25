题意简述：给定一个 $m = p^k$，其中 $p$ 是一个奇素数。每次询问给定 $x, y$，保证 $\gcd(x, m) = 1, \gcd(y, m) = 1$，求是否存在 $a$，满足：
$$
x^a \equiv y \pmod m
$$

$$
 \ 
$$

**前置知识：Pollard-Rho**

### 阶与原根

**阶**：最小的使得 $a^k \equiv 1 \pmod m$ 成立的 $k$ 即为 $a$ 在模 $m$ 意义下的阶。记为 $\delta_m(a) = k$。

若 $a$ 与 $m$ 不互质，那么这个阶不存在；否则由**欧拉定理**不难得知 $\delta_m(a)$ 一定 $\leq \varphi(m)$，因为此时 $a^{\varphi(m)} \equiv 1 \pmod m$。

实际上这个 $\delta_m(a)$ 就是 $a$ 的幂的最小循环节。

**原根**： 若有 $\delta_m(a) = \varphi(m)$，我们称 $a$ 为 $m$ 的一个原根。

$$
 \ 
$$

说了阶和原根，那么和这道题有什么关系呢？

实际上，对于题目的条件，有这样一条性质：

- 若有 $\gcd(x, m) = 1$，则一定存在 $a$ 满足 $x \equiv g^a \pmod {m}$，其中 $g$ 是 $m$ 的一个原根。

也就是说比一个数小的，与它互质的数，一定能用它原根（如果有）的某个幂表示出来。

怎么去理解这一条呢？

首先由欧拉函数的定义，比 $m$ 小且与其互质的数一共有 $\varphi(m)$ 个。

然后 $g$ 是 $m$ 的一个原根，表明 $g^a$（$0 \leq a < \varphi(m)$）在模 $m$ 意义下一共有 $\varphi(m)$ 种不同的取值（因为此时 $g$ 幂的最小循环节达到上限 $\varphi(m)$）。

接下来，考虑有一个 $g^a$（$0 \leq a < \varphi(m)$），我们只要能证明 $\gcd(g^a, m) = 1$ 就行了。

这一点是很显然的，因为有 $g^a \times g^{\varphi(m)-a} \equiv 1 \pmod m$，也就是说 $g^a$ 在模 $m$ 意义下存在**逆元**，那么它们一定互质。

由于 $g^a$ 取值有 $\varphi(m)$ 种，且均与 $m$ 互质，因此这个性质成立。

$$
 \ 
$$

回到这道题，我们知道 $\gcd(x, m) = 1, \gcd(y, m) = 1$，所以一定存在 $b, c$，满足：
$$
\begin{aligned}
x \equiv g^b \pmod m \\
y \equiv g^c \pmod m \\
\end{aligned}
$$
其中 $g$ 是 $m$ 的一个原根。由于 $m = p^k$，所以原根一定存在。

因此题中的式子可以转换成：
$$
g^{ab} \equiv g^c \pmod m
$$
由于 $g^{\varphi(m)} \equiv 1 \pmod m$，所以 $g^p \equiv g^{p \bmod \varphi(m)} \pmod m$。

也就是说：
$$
ab \equiv c  \pmod {\varphi(m)}
$$
即：
$$
ab + \lambda \varphi(m) = c
$$


只要该方程有解，那么就符合题意。

$$
 \ 
$$


运用**裴蜀定理**，我们知道方程有解的条件是 $\gcd(b, \varphi(m)) | c$。

然后怎么转化这个条件呢，我们不妨考虑 $b$ 与 $\varphi(m)$ 之间的关系。

我们将 $g$ 的幂，这个长度为 $\varphi(m)$ 的循环节想象成一个环，那么每个 $g^b$ 就相当于在环上走长度为 $b$ 的一步。

那么这样一步一步地走，走多远能走到起点呢？不难想到应该是 ${\rm lcm}(b, \varphi(m))$。

此时走了多少步呢？因为每一步长度为 $b$，所以走的步数就是 $\frac{{\rm lcm}(b, \varphi(m))}{b}$。

$$
 \ 
$$


哎？等等，这不就是**阶**吗？

也就是说 $g^b$ 的幂的最小循环节，就是 $\frac{{\rm lcm}(b, \varphi(m))}{b}$，因为走了这些步之后，$g^b$ 回到了出发点。也就是说：
$$
(g^b)^{\frac{{\rm lcm}(b, \varphi(m))}{b}} \equiv 1 \pmod m
$$
所以 $\frac{{\rm lcm}(b, \varphi(m))}{b}$ 就是 $x = g^b$ 在模 $m$ 意义下的阶，即：
$$
\frac{{\rm lcm}(b, \varphi(m))}{b} = \delta_m(x)
$$
化一化这个 ${\rm lcm}$：
$$
\begin{aligned}
\frac{\frac{b \times \varphi(m)}{\gcd(b, \varphi(m))}}{b} & = \delta_m(x) \\
\frac{\varphi(m)}{\gcd(b, \varphi(m))} & = \delta_m(x) \\
\gcd(b, \varphi(m)) & = \frac{\varphi(m)}{\delta_m(x)} \\
\end{aligned}
$$
所以回到上面的条件：
$$
\gcd(b, \varphi(m)) | c \iff \frac{\varphi(m)}{\delta_m(x)} | \ c
$$
然后你发现右面这个 $c$ 太丑陋了，和左边的阶一点也不般配。实际上 $c$ 也可以化成与 $\varphi(m)$ 的 $\gcd$ 的形式，也就是说：
$$
\gcd(b, \varphi(m)) | c \iff \gcd(b, \varphi(m)) | \gcd(c, \varphi(m))
$$
这是因为，$\gcd(b, \varphi(m))$ 一定是 $\varphi(m)$ 的因数，所以他们之间是等价的。

然后把 $\gcd$ 都换一下：
$$
\frac{\varphi(m)}{\delta_m(x)} | \frac{\varphi(m)}{\delta_m(y)}
$$
 也就是：
$$
\delta_m(y) | \delta_m(x)
$$
条件就转化完了。
$$
 \ 
$$
所以只要能快速求出阶即可解决问题。

现在我们只要求出 $\varphi(m)$ 以及它所有的质因数就可以了。这个可以用 `Pollard-Rho`。

`Pollard-Rho` 的时间复杂度为 $\mathcal{O}(\sqrt[4]{m})$，一共 $T$ 组数，单次求阶复杂度为 $\mathcal{O}(\omega(m) \log m)$。

总时间复杂度 $\mathcal{O}(\sqrt[4]{m} + T\omega(m) \log m)$。

$$
 \ 
$$


Code:

```cpp
#include <iostream>
#include <cstdio>
#include <cstdlib>
#include <ctime>
#include <algorithm>
using namespace std;
typedef long long ll;

int n, tot;
int test[] = { 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37 } ;
ll m, phi;
ll p[105];

//这里是 Pollard_Rho 板子

ll gcd(ll a, ll b) {
	if(!b) return a;
	return gcd(b, a%b);
}

inline ll f(ll a, ll c, ll mod) { return ((__int128)a * a + c) % mod; }

inline ll fpm(ll a, ll k, ll mod) {
	ll res = 1;
	while(k) {
		if(k&1) res = (__int128)res * a % mod;
		a = (__int128)a * a % mod;
		k >>= 1;
	}
	return res;
}

inline bool check(ll a, ll p) {
	ll d = p-1, g = fpm(a, d, p);
	if(g != 1) return false;
	while((d&1)^1) {
		d >>= 1;
		if((g = fpm(a, d, p)) == p-1) return true;
		else if(g != 1) return false;
	}
	return true;
}

inline bool isp(ll x) {
	if(x > 40) {
		for(int i = 0; i < 12; i++)
			if(!check(test[i], x)) return false;
		return true;
	}
	for(int i = 0; i < 12; i++)
		if(test[i] == x) return true;
	return false;
}

inline ll pollard_rho(ll x) {
	ll val = 1, s = 0, t = 0, c = 1ll * rand() % (x-1) + 1;
	for(int goal = 1; ; goal <<= 1, s = t, val = 1) {
		for(int stop = 1; stop <= goal; stop++) {
			t = f(t, c, x);
			val = (__int128) val * abs(s-t) % x;
			if(stop % 127 == 0) {
				ll d = gcd(val, x);
				if(d > 1) return d;
			}
		}
		ll d = gcd(val, x);
		if(d > 1) return d;
	}
}

void frac(ll x) {
	if(x == 1) return;
	//max log
	if(isp(x)) { p[++tot] = x; return; }
	ll p = x;
	while(p == x) p = pollard_rho(x);
	while(x%p == 0) x /= p;
	frac(p); frac(x);
}

inline ll del(ll a) {
	int cnt;
	ll ans = 1, pm;
	for(int i = 1; i <= tot; i++) {
		cnt = 0; pm = phi;
		while(pm%p[i] == 0) pm /= p[i], cnt++;
		//for 循环枚举阶在这个质因数上最小的次数
		for(ll px = 1; cnt; px *= p[i], cnt--)
			if(fpm(a, pm*px, m) > 1)
				ans *= p[i];
	}
	return ans;
}

int main() {
	srand(time(NULL));

	scanf("%lld %d", &m, &n);
	frac(m);
	//先找到 m 唯一的那个质因数

	phi = m / p[1] * (p[1] - 1);
	//然后算出 phi 值
	tot = 0;
	frac(phi);
	sort(p+1, p+1+tot);
	tot = unique(p+1, p+1+tot) - p - 1;
	//给 phi 分解质因数，用来求阶
	//get phi factors

    ll x, y;
	for(int i = 1; i <= n; i++) {
		scanf("%lld %lld", &x, &y);
		y = del(y), x = del(x);
		if(x%y) printf("No\n");
		else printf("Yes\n");
	}
	return 0;
}
```

$$
 \ 
$$

在写这道题的时候还没有学过原根和 Pollard-Rho 算法，在看了许多大佬的讲解后才看懂，所以来写这篇题解做一个总结与细节的分析，使用了尽可能简单的语言。希望可以帮到你。

感谢阅读！有不到之处敬请指正。
