# Description
给定 $T$ 组数据，每组数据给定 $n$，求：

$$\sum_{x=1}^n \bigg(\bigg\lfloor \frac{x^2}{n} \bigg\rfloor + \big\lfloor \sqrt{nx} \big\rfloor \bigg) \bmod 10^9 + 7$$

$T \le 10^3, n \le 10^{18}$。
# Solution
以下是我猜出结论的过程（赛时思路）：

首先打表，打完表扔到 OEIS ~~然后发现什么也没搜到~~。

**注意到**答案似乎和 $n^2$ 有关（甚至样例前五项都为 $n^2 + 1$），以及打出来的表求出的答案均比 $n^2$ 至少大 $1$。**合理猜测**，最终答案的大概是形如 $n^2 + k$ 的。

考虑这个 $k$ 怎么求。找到样例中答案与 $n^2$ 离得最远的数（第九个测试数据），然后发现这是个完全平方数。Sub 里有完全平方数，那就先打一张完全平方数的表。**注意到**正确答案与 $n^2$ 的差值（以下简称为“**差值**”）恰好为 $\sqrt{n}$，这样就有了 $25$ 分。

然后找到差值第二大的数字（第七个测试数据），差值为 $303$。写个质因数分解，得到 $1145141919810 = 2^1 \times 3 ^ 2 \times 5^1 \times 7^1 \times 101^2 \times 178187^1$，发现差值刚好是幂次为 $2$ 的质因子的乘积。

然后做出了**初步猜想**：难道 $k$ 是**指数至少为 $2$ 的质因子**的乘积吗？交了一发，WA 了。猜测这个结论应该还是不够的。

考虑将质因子的幂次增加。比如说，$2^{10} \times 3^1$，差值为 $32 = 2^5$；$2^{9} \times 3$ 和 $2^{8} \times 3$，差值都为 $2^4$；$2^4 \times 3^3$，差值为 $12 = 2^2 \times 3^1$。如此再列几个例子，就可以做出更近一步的猜想了。

**进一步猜想**：设 $n = \prod_{i=1}^c p_i^{\alpha_i}$，则 $k = \prod_{i=1}^c p_i^{\lfloor \frac{\alpha_i}{2}\rfloor}$，用人话讲，$k$ 就是 $n$ 最大的完全平方因子的算数平方根。质因数分解用 Pollard-Rho，然后就过了，时间复杂度 $\mathcal{O}(Tn^{\frac{1}{4}})$。

由于这是题解，一直用注意力不是很好，于是接下来是对结论的证明：
::::info[证明]
设 $n = \prod_{i=1}^c p_i^{\alpha_i}$，我们要证明下面这个式子：
$$\sum_{x=1}^n \bigg(\bigg\lfloor \frac{x^2}{n} \bigg\rfloor + \big\lfloor \sqrt{nx} \big\rfloor \bigg) = n^2 + \prod_{i=1}^c p_i^{\lfloor \frac{\alpha_i}{2}\rfloor}$$

对于 $\big \lfloor \frac{x^2}{n} \big \rfloor$，发现一般会有多个 $x$ 得到的值会相同。具体的，当 $x^2 \in \big[kn, (k + 1)n\big)$ 时，$\big \lfloor \frac{x^2}{n} \big \rfloor$ 计算结果都为 $k$。转化一下，$x \in \Big[\big\lceil\sqrt{kn}\big\rceil, \big\lceil\sqrt{(k + 1)n}\big\rceil\Big)$（如果不理解为何是“向上取整”，可以自己列几个例子去理解）。

但是要注意，$k$ 的取值只能在 $[1, n-1]$ 之间，因为 $\big \lfloor \frac{x^2}{n} \big \rfloor$ 取值为 $n$ 的情况，**有且只有一种**，即 $x = n$。此时对答案的贡献为 $1 \times n = n$，加上即可。

根据上述分析，考虑化简式子的第一部分，即：

$$\begin{aligned}\sum_{x=1}^n \bigg \lfloor \frac{x^2}{n} \bigg \rfloor &= n + \sum_{k=1}^{n-1} k\bigg(\Big\lceil\sqrt{(k + 1)n}\Big\rceil - \big\lceil\sqrt{kn}\big\rceil\bigg) \\ &= n + (n-1)n - \sum_{k=1}^{n-1} \big\lceil\sqrt{kn}\big\rceil \\ &= n^2 - \sum_{k=1}^{n-1} \big\lceil\sqrt{kn}\big\rceil \end{aligned}$$

随后引入式子的第二部分，继续化简：

$$\begin{aligned}\text{原式} &= n^2 - \sum_{k=1}^{n-1} \big\lceil\sqrt{kn}\big\rceil + \sum_{x=1}^n \big\lfloor \sqrt{nx} \big\rfloor \\ &= n^2 + n - \sum_{k=1}^{n-1} \Big(\big\lceil\sqrt{kn}\big\rceil - \big\lfloor \sqrt{kn} \big\rfloor \Big)\end{aligned}$$

现在考虑后面这一坨算的是什么东西。不难发现，对于 $\big\lceil\sqrt{kn}\big\rceil - \big\lfloor \sqrt{kn} \big\rfloor$ 这个式子而言，当且仅当 $kn$ 为完全平方数时取值才为 $0$，否则为 $1$。不难发现求和的范围可以改为 $[1,n]$，因为 $k=n$ 的结果是 $0$，对答案无影响。

那么对于 $n - \sum_{k=1}^n \Big(\big\lceil\sqrt{kn}\big\rceil - \big\lfloor \sqrt{kn} \big\rfloor \Big) = \sum_{k=1}^n \Big[\big\lceil\sqrt{kn}\big\rceil - \big\lfloor \sqrt{kn} \big\rfloor  = 0\Big]$ 而言，实际上求的就是：对于 $k \in [1,n]$，有多少个 $k$ 满足 $kn$ 是完全平方数。下面考虑求解这个问题：
:::info[求解 $k$ 的个数]{open}
设 $n = a^2b$，其中 $a^2$ 为 $n$ 的最大完全平方因子，那么，$b$ 就为质因数分解后指数为奇数的质因数乘积。

由此，$kn = a^2bk$，此时就要满足 $bk$ 为完全平方数。但是 $b$ 的质因数的指数都为 $1$，由此我们需要让其能在 $k$ 里**至少**拆出一个 $b$ 给到 $n$，然后 $k$ 剩下的部分也要是个完全平方数。因此，$k$ 一定要能拆成 $d^2b$ 的形式，其中 $d^2$ 为 $k$ 最大的完全平方因子。

由于 $k \in [1,n]$，显然 $d\ge 1$，又因 $k \le n$，即 $d^2b \le a^2b$，那么 $d \le a$，由此，$d$ 可以取 $[1,a]$ 中所有的整数，那么 $k$ 的个数就为 $a$。

根据 $a$ 的定义，不难得出，$a = \prod_{i=1}^c p_i^{\lfloor \frac{\alpha_i}{2}\rfloor}$。
:::

综上，$\sum_{k=1}^n \Big[\big\lceil\sqrt{kn}\big\rceil - \big\lfloor \sqrt{kn} \big\rfloor  = 0\Big] = \prod_{i=1}^c p_i^{\lfloor \frac{\alpha_i}{2}\rfloor}$。原式 $= n ^ 2 + \prod_{i=1}^c p_i^{\lfloor \frac{\alpha_i}{2}\rfloor}$。证毕。
::::
# Code
```cpp
#define int long long
int primes[13] = {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41};
int mxp;
inline int gcd(int a, int b) { return b ? gcd(b, a % b) : a; }
inline int mul(int a, int b, int p) { return (__int128)a * b % p; }
inline int qmi(int a, int b, int p) {
    int res = 1;
    while (b) {
        if (b & 1) res = mul(res, a, p);
        b >>= 1; a = mul(a, a, p);
    }
    return res;
}
inline bool MR(int a, int n) {
    if (n < 3 || n % 2 == 0) return n == 2;
    int d = n - 1, r = 0;
    while (!(d & 1)) d >>= 1, r ++;
    int t = qmi(a, d, n); if (t == 1) return true;
    for (ri i = 0; i < r; i ++) {
        if (t == n - 1) return true;
        t = mul(t, t, n); 
    }
    return false;
}
inline bool isP(int n) {
    if (n < 3 || n % 2 == 0) return n == 2;
    for (ri i = 0; i < 13; i ++) {
        if (n == primes[i]) return true;
        if (n % primes[i] == 0) return false;
        if (!MR(primes[i], n)) return false;
    }
    return true;
}
inline int PR(int n) {
    static mt19937_64 sj(chrono::steady_clock::now().time_since_epoch().count());
    uniform_int_distribution<int> u0(1, n - 1);
    int c = u0(sj); 
    auto f = [&](int x) { return (mul(x, x, n) + c) % n; };
    int x = 0, y = 0, s = 1;
    for (ri k = 1; ; k <<= 1, y = x, s = 1) {
        for (ri i = 1; i <= k; i ++) {
            x = f(x); s = mul(s, abs(x - y), n);
            if (i % 127 == 0) {
                int d = gcd(s, n); 
                if (d > 1) return d;
            }
        }
        int d = gcd(s, n); 
        if (d > 1) return d;
    } 
    return n;
}
inline void work(int n) {
    if (n <= 1) return;
    if (n == 4) { mxp = max(mxp, 2ll); return; }
    if (isP(n)) { mxp = max(mxp, n); return; }
    int x = n;
    while (x == n) x = PR(n); 
    work(x); work(n / x);
}
// 以上是 Pollard-Rho 模板


const int mod = 1e9 + 7;
inline int ksm(int a, int b){
	int ret = 1;
	a %= mod;
	while(b){
		if(b & 1) ret = (ret * a) % mod;
		a = (a * a) % mod;
		b >>= 1;
	}
	return ret;
}
int ofs;
inline void calc(int x){
	while(x > 1){
		mxp = 0;
		work(x);
		int cnt = 0;
		for(; x % mxp == 0; x /= mxp) ++cnt;
		ofs = ofs * ksm(mxp, cnt / 2) % mod;
	}
}
inline void solve(){
	int n = R(); ofs = 1;
	int kn = n % mod;
	int ans = kn * kn % mod;		
	if(n == (int)sqrt(n) * (int)sqrt(n)) return ans = (ans + (int)sqrt(n)) % mod, out(ans, '\n'); //可以省略
	work(n);
	if(mxp == n) return out((ans + 1) % mod, '\n'), void(); //可以省略
	calc(n);
	out((ans + ofs) % mod, '\n');
}
signed main(){
    int T = 1;
    T = R();
	while(T--) solve();
	return 0;
}
```
