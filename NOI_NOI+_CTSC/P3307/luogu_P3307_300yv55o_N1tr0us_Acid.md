是把很多东西全部揉到一起的题目，对于一次性想练习多种数数技巧的选手非常合胃口。


首先考虑能否求出本质不同的珠子个数，用式子表示就是


$$q = \sum_{x = 1}^a \sum_{y = x}^a \sum_{z = y}^a [\gcd(x, y, z) = 1]$$


发现后面是形如 $[x = 1]$ 的艾弗森括号，这启发我们使用**莫比乌斯反演**。


根据莫反，有 


$$\sum_{d | x} \mu(d) = [x = 1]$$


我们可以用这个方法拆式子得到


$$q = \sum_{x = 1}^a \sum_{y = x}^a \sum_{z = y}^a \sum_{d | \gcd(x, y, z)} \mu(d)$$


考虑利用求和的线性性得到


$$q = \sum_{d = 1} \mu(d) \sum_{x' = 1}^{\lfloor\frac{a}{d}\rfloor} \sum_{y' = x'}^{\lfloor\frac{a}{d}\rfloor} \sum_{z' = y'}^{\lfloor\frac{a}{d}\rfloor} 1$$


后面这个 $\sum_{x' = 1}^{\lfloor\frac{a}{d}\rfloor} \sum_{y' = x'}^{\lfloor\frac{a}{d}\rfloor} \sum_{z' = y'}^{\lfloor\frac{a}{d}\rfloor} 1$ 一看就是可以直接算的，考虑先拆后面两个，设 $t = \lfloor\frac{a}{d}\rfloor$，则


$$ \begin{aligned}
\sum_{x' = 1}^{t} \sum_{y' = x'}^{t} \sum_{z' = y'}^{t} 1 &= \sum_{x' = 1}^t \frac{1}{2}x'(x' + 1) \\
&= \frac{1}{2}\left(\sum_{x' = 1}^t(x')^2 + \sum_{x' = 1}^t x'\right) \\
\end{aligned}$$


直接平方和以及等差数列求和搞一下就好了。


外层还要枚举 $d$，发现内层的重点是 $t = \lfloor\frac{a}{d}\rfloor$，所以直接**数论分块**。


现在我们求出了 $q$。问题就变成了：


> 我们现在有一个 $n$ 元环，现在有 $q$ 种颜色，给环染色，相邻元素的颜色不能相同，两种方案经过旋转之后相同也称为一种方案，求本质不同的方案数。


想到了 $\mathrm{Polya}$ 定理。


有如下结论：


> 对于一个 $n$ 元环，如果一次操作是旋转 $k$ 个位置，那么会形成的轮换数目就是 $\gcd(n, k)$。每一个置换环的长度是 $\dfrac{n}{\gcd(n, k)}$。


显然我们的最终答案就是


$$ans = \dfrac{1}{n}\sum_{k = 1}^n F(\gcd(n, k))$$


其中 $F(x)$ 表示环长为 $x$ 的环的合法染色方案数。


为什么答案是这样表示的？思考一个置换环内的点有什么共同点，显然这要求它们的颜色必须相同，否则旋转后，环一定不和原来相同。画图后不难发现，除了 $gcd(n, k) = 1$，其他情况下，如果两个点相邻，必然属于不相同的置换环。对于 $\gcd(n, k) = 1$，这要求所有的点的颜色都相同，但是题目限制了 $n$ 元环的相邻元素颜色不同，所以 $\gcd(n, k) = 1$ 时没有合法的环，贡献为 $0$，不需要考虑。


对于 $\gcd(n, k) \not = 1$，这个时候，我们给每个置换环编号，发现将这 $\gcd(n, k)$ 个编号排成一个环，这个时候，相邻的两个编号，对应的两个置换环中，一定能找出一对在原来的 $n$ 元环上相邻的点。所以在 $\gcd(n, k)$ 个编号排成的环上，也要求相邻两个点的颜色不相同，这个环上的一个点的颜色，代表了该编号的置换环上的全体点的颜色。


我们现在需要求 $F(x)$。直接做是不行的。我们考虑先断环为链。


那么链上的合法方案数就是 $q(q - 1)^{x - 1}$。但是这并不是环上的，因为环要求首尾两个点的颜色也不同。


设 $A_x$ 和 $B_x$ 分别表示，长度为 $x$ 的链，首尾相同或不相同的方案数。


考虑扩展到 $x + 1$，我们先钦定第一位的颜色为 $1$，这个时候，总共只有 $(q - 1)^{x - 1}$ 种方案，也就是 $B_x + A_x = (q - 1)^{x - 1}$。而 $F(x) = qA_x$。


显然，$B_{x + 1} = A_x$，因为只能在这一位后面加上与第一位相同的颜色，而且还要求前一位不是跟第一位相同的颜色。


然后就是 $A_{x + 1}$，考虑怎么转移，得到 $A_{x + 1} = (q - 1)B_x + (q - 2)A_x$，系数比较显然，因为 $B_x$ 的时候，最后一位和第一位颜色相同，所以要想新加的一位和第一位不同，还有 $q - 1$ 种方案，后面的 $q - 2$ 类似得到。


发现 $B_x = (q - 1)^{x - 1} - A_x$，代入得到 


$$\begin{aligned}
A_{x + 1} &= (q - 1)^{x} - (q - 1)A_x + (q - 2)A_x\\
&= (q - 1)^{x} - A_x\\
&= \sum_{i = 1}^{x} (-1)^{x - i}(q - 1)^i
\end{aligned}$$


发现 $A$ 是一个公比为 $-(q - 1)$ 的等比数列，得到通项公式


$$A_i = \dfrac{(q - 1)^{i} + (-1)^i(q - 1)}{q}$$


所以 $F(x) = qA_x = (q - 1)^{i} + (-1)^i(q - 1)$，我们成功得到了 $F(x)$。


回到


$$ans = \dfrac{1}{n}\sum_{k = 1}^n F(\gcd(n, k))$$


显然我们不能枚举 $k$，因为太大了。但是我们可以枚举 $\gcd(n, k)$。


$$ans = \sum_{d | n，d \not = 1} \sum_{x = 1}^{\frac{n}{d}} F(d) [\gcd(x, \frac{n}{d}) = 1]$$


似乎这样不直观，我们令 $d \leftarrow \frac{n}{d}$ 看看。


$$ans = \sum_{d | n，d \not = 1} \sum_{x = 1}^{d} F(\frac{n}{d}) [\gcd(x, d) = 1]$$


而 $\sum_{i = 1}^d [\gcd(x, d) = 1] = \varphi(d)$。


所以


$$ans = \sum_{d | n，d \not = 1} \varphi(d) F(\frac{n}{d})$$


但是 $d$ 可以很大，并不能预处理 $\varphi$。


考虑直接对 $n$ 进行质因数分解，然后暴力 dfs 枚举 $\varphi$ 即可。


令 $n = p_1^{r_1}p_2^{r_2}...p_k^{r_k}$，设 $\pi = \prod_{i = 1}^k (r_i + 1)$，那么 dfs 的复杂度就是 $O(\pi)$ 的，显然 $\pi$ 不会特别大，直接做就好了。


到这里就结束了吗？


没有。


发现 $n \le 10^{14}$，也就是说 $n$ 可以是 $10^9 + 7$ 的倍数，这样的话，$n$ 在模 $10^9 + 7$ 的意义下没有逆元，怎么求 $\dfrac{1}{n}$ 呢？


这里使用一个比较厉害的技巧，我们在前面所有计算的时候，不要模 $P = 10^9 + 7$，改成模 $P^2$，因为 $n < P^2$。注意这个时候直接乘可能会爆 $\mathrm{long long}$，可以考虑转成 $\mathrm{int128}$ 再乘。


最后处理 $\dfrac{1}{n}$ 的时候，分情况讨论。


- $n$ 不能被 $P$ 整除。这个时候就直接求逆元就好了。
- $n$ 能被 $P$ 整除。这个时候，假设 $v = n \cdot ans$，则 $v$ 就是 dfs 出来的结果，而由于答案一定是整数，$v$ 也能被 $P$ 整除。模 $P ^ 2$ 不会让 $v$ 失去是 $P$ 倍数的性质，所以 $n$ 和 $v$ 同时除以 $P$ 再找逆元就好了。


一些细节就是，$P^2$ 不是质数，有一部分求逆元必须使用 $\mathrm{exgcd}$。


::::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define i128 __int128
#define endl '\n'
#define IO(s) freopen(s".in", "r", stdin), freopen(s".out", "w", stdout)
int tt;
ll n, a;
const ll N = 1e7 + 10, mod = 1e9 + 7, modd = mod * mod;
int pr[N], nop[N], cnt;
ll iv2, iv6;
ll qmul(ll x, ll y) {
	return (i128)x * y % modd;
}
ll qpow(ll x, ll a) {
	ll res = 1;
	while (a) {
		if(a & 1) res = qmul(res, x) % modd;
		x = qmul(x, x) % modd;
		a >>= 1; 
	} 
	return res % modd;
}
ll p1(ll x) {
	return qmul(qmul(x, x + 1) % modd, iv2) % modd;
}
ll p2(ll x) {
	return qmul(qmul(qmul(x, x + 1) % modd, (x * 2 % modd + 1)) % modd, iv6) % modd;
}
int mu[N];
int summ[N];
void euler() {
	nop[0] = nop[1] = 1;
	mu[1] = 1;
	for (ll i = 2; i <= N - 10; i ++) {
		if(!nop[i]) {
			pr[++ cnt] = i;
			mu[i] = -1;
		}
		for (int j = 1; j <= cnt && i * (ll)pr[j] <= N - 10; j ++) {
			nop[i * pr[j]] = 1;
			if(i % pr[j] == 0) {
				mu[i * pr[j]] = 0;
				break ;
			}
			else mu[i * pr[j]] = (- mu[i]);
		}
	}
	for (int i = 1; i <= N - 10; i ++) summ[i] = summ[i - 1] + mu[i];
}
typedef pair <ll, int> pii;
vector <pii> vec; 
ll q;
ll f(ll x) {
	ll t = (q - 1 + modd) % modd;
	ll res = qpow(t, x);
	if(x & 1) res = (res - t + modd) % modd;
	else res = (res + t) % modd;
	return res;
}
ll dfs(int now, ll v, ll phi) {
	if(now > vec.size()) {
		if(v == 1) return 0;
		return qmul(f(v), phi);
	}
	auto [npr, ct] = vec[now - 1];
	ll res = 0;
	res = (res + dfs(now + 1, qmul(v, qpow(npr, ct)), phi)) % modd;
	ll np = phi;
	for (int i = 1; i <= ct; i ++) {
		ll otv = qpow(npr, ct - i);
		if(i == 1) np = qmul(np, npr - 1);
		else np = qmul(np, npr);
		res = (res + dfs(now + 1, qmul(v, otv), np)) % modd;
	}
	return res;
}
void exgcd(ll &x, ll &y, ll a, ll b) {
	if(!b) {
		x = 1;
		y = 0;
		return ;
	}
	ll tx, ty;
	exgcd(tx, ty, b, a % b);
	x = ty;
	y = tx - (i128)a / b * ty;
}
ll inv(ll T) {
	ll x, y;
	exgcd(x, y, T, modd);
	x = (x % modd + modd) % modd;
	return x;
}
signed main(void) {
    // IO("");
    ios :: sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    iv2 = inv(2), iv6 = inv(6);
    // cout << iv2 << ' ' << iv6 << endl;
    euler();
    cin >> tt;
    while (tt --) {
    	cin >> n >> a;
    	q = 0;
    	int l = 1, r;
    	while (l <= a) {
    		r = (a / (a / l));
    		int d = a / l;
    		ll sm = p1(d) + p2(d);
    		sm %= modd;
    		sm = qmul(sm, iv2) % modd;
    		q = (q + qmul(sm, ((summ[r] - summ[l - 1] + modd) % modd)) % modd) % modd;
    		l = r + 1;
    	}
    	vec.clear();
    	ll mn = n;
    	for (int i = 1; i <= cnt; i ++) {
    		if(mn == 1) break ;
    		int t = 0;
    		while (mn % pr[i] == 0) {
    			mn /= pr[i];
    			t ++;
    		}
    		if(t) vec.push_back({pr[i], t});
    	}
    	if(mn > 1) vec.push_back({mn, 1});
    	ll v = dfs(1, 1, 1);
		if(n % mod) {
			v = qmul(v, inv(n)) % modd;
			v %= mod;
		}
		else {
			ll s = n / mod;
			v = qmul((v / mod) % mod, qpow(s, mod - 2)) % mod;
		}
    	cout << v << endl;
    	// cerr << "q = " << q << endl;
		// cerr << "vec = ";
		// for(auto [p, c] : vec) cerr << p << "^" << c << " ";
		// cerr << endl;
		// cerr << "S = " << v << endl;
    }
    return 0;
}
```
::::
