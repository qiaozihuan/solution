## 题意简述
给定 $N$ 对由 $[1,10^9]$ 间的正整数组成的键值对，保证键与键之间两两不同，压缩成一个 $\texttt{01}$ 串并能够解密。

解密时查询 $Q$ 次，令压缩后的 $\texttt{01}$ 串长度为 $K$，$1 \leq K 
\leq 3000$ 得满分。

- $1\le N,Q\le 100$。
## 做法
首先先考虑如何压缩，$2N$ 个整数如果直接转二进制显然 $K$ 是超出限制的，我们可以考虑把这 $2N$ 个整数转换为 $N$ 个整数。

由于键与键之间两两不同，考虑将其转换成一个 $f(x_i)=y_i$ 的形式，可以使用拉格朗日插值法。

于是，我们用 $N$ 个点构造出了一个 $N-1$ 次多项式，但是问题来了，拉格朗日插值法的系数有一点大，我们该如何压缩。

### 压缩方法1
直接取 $x=1,2,\dots,n$ 的点转二进制，解密的时候再做一次拉格朗日插值法即可。
### 压缩方法2
考虑使用中国剩余定理压缩。

---

记 $p_1,p_2,\dots,p_m$ 是两两互质的正整数，记乘积 $M=\prod_{i=1}^mp_i$。

则对于区间 $[1,M]$ 任意两个不同的整数，对 $p_1,p_2,\dots,p_m$ 分别取模所构成的余数组合一定不同，且任意一组余数一定对应 $[1,M]$ 中唯一的一个整数。

证明可以考虑反证，假设存在两个不同的数 $a,b \in [1,M],a>b$ 满足：
$$
\forall i \in [1,m],a \equiv b \pmod {p_i}
$$
则有：
$$
\forall i \in [1,m],p_i | (a - b)
$$
因为 $p_1,p_2,\dots,p_m$ 两两互质，所以：
$$
a-b=\prod_{i=1}^m p_i=M
$$
但 $a,b \in [1,M]$，这并不成立，与假设矛盾，得证。

---

选取 $p_1=1009,p_2=1013,p_3=1019$ 三个质数作为模数，在拉格朗日插值法后对每个系数分别取模并转换成二进制，解密时直接做中国剩余定理即可。

代码如下：
```cpp
//code by xuanxuanmeow
#include <bits/stdc++.h>
using namespace std;
const int N = 105;
const int mod = 1e9 + 7;
const int mod1 = 1009;
const int mod2 = 1013;
const int mod3 = 1019;
int n,k,op;
long long q,x,inv;
struct func{
    int n;
    long long v[N];
    inline func operator * (const func &b) const{
        func c;
        c.n = n + b.n - 1;
        memset(c.v,0,sizeof(c.v));
        for (int i = 0;i < n;++i) for (int j = 0;j < b.n;++j) c.v[i + j] = (c.v[i + j] + v[i] * b.v[j] % mod) % mod;
        return c;
    }
    inline func operator * (const long long &b) const{
        func c;
        c.n = n;
        for (int i = 0;i < n;++i) c.v[i] = v[i] * b % mod;
        return c;
    }
    inline func operator + (const func &b) const{
        func c;
        c.n = max(n,b.n);
        for (int i = 0;i < c.n;++i) c.v[i] = ((i < n? v[i]:0) + (i < b.n? b.v[i]:0)) % mod;
        return c;
    }
};
struct funcs{
    __int128 a,b;
};
struct point{
    long long x,y;
}points[N];
inline long long fastpow(long long a,long long b,long long modp){
	if (!a) return 0;
	long long num = 1,p = a;
	while (b){
		if (b & 1) num = num * p % modp;
		p = p * p % modp,b >>= 1;
	}
	return num;
}
inline func create(){
    func res,tmp,mul;
    long long tmper;
    res.n = 1,res.v[0] = 0;
    for (int i = 1;i <= n;++i){
        tmp.n = 1,tmp.v[0] = points[i].y % mod,tmper = 1;
        for (int j = 1;j <= n;++j){
            if (i == j) continue;
            mul.n = 2,mul.v[0] = (mod - (points[j].x % mod)) % mod,mul.v[1] = 1;
            tmper = (tmper * ((points[i].x - points[j].x) % mod + mod)) % mod;
            tmp = tmp * mul;
        }
        tmp = tmp * fastpow(tmper,mod - 2,mod),res = res + tmp;
    }
    return res;
}
inline void encode(){
    cin >> n;
    for (int i = 1;i <= n;++i) cin >> points[i].x >> points[i].y;
    func f = create();
    string res;
    for (int i = 0;i < n;++i){
        for (int j = 9;j >= 0;--j) if ((f.v[i] % mod1) & (1 << j)) res += '1'; else res += '0';
        for (int j = 9;j >= 0;--j) if ((f.v[i] % mod2) & (1 << j)) res += '1'; else res += '0';
        for (int j = 9;j >= 0;--j) if ((f.v[i] % mod3) & (1 << j)) res += '1'; else res += '0';
    }
    cout << res.size() << "\n" << res << "\n";
}
inline void exgcd(__int128 a,__int128 b,__int128 &x,__int128 &y){
    if (!b) x = 1,y = 0;
    else{
        exgcd(b,a % b,y,x);
        y -= (a / b) * x;
    }
}
#define lcm(a,b) (a / __gcd(a,b) * b)
inline __int128 inv_mod(__int128 a,__int128 m){
    __int128 x,y;
    exgcd(a,m,x,y);
    return (x % m + m) % m;
}
inline funcs merge(funcs a,funcs b){
    __int128 A = a.b,B = -b.b,C = b.a - a.a,gcds = __gcd(A,B),x,y,modu,modp;
    if (C % gcds) return {0,0};
    exgcd(A / gcds,B / gcds,x,y);
    modu = lcm(a.b,b.b),modp = b.b / gcds;
    return {((a.a + ((C / gcds * x) % modp + modp) % modp * a.b) % modu + modu) % modu,modu};
}
inline void decode(){
    long long v[N];
    string s;
    cin >> n >> q >> k >> s;
    for (int i = 0;i < n * 30;i += 30){
        long long num1 = 0,num2 = 0,num3 = 0;
        for (int j = 0;j < 10;++j) num1 = (num1 << 1) + (s[i + j] - '0');
        for (int j = 10;j < 20;++j) num2 = (num2 << 1) + (s[i + j] - '0');
        for (int j = 20;j < 30;++j) num3 = (num3 << 1) + (s[i + j] - '0');
        v[i / 30] = merge(merge({num1,mod1},{num2,mod2}),{num3,mod3}).a;
    }
    while (q--){
        cin >> x;
        long long tmp = 1,res = 0;
        for (int i = 0;i < n;++i) {
            res = (res + (v[i] * tmp % mod)) % mod;
            tmp = tmp * (x % mod) % mod;
        }
        cout << res << "\n";
    }
}
int main(){
    cin >> op;
    if (op == 1) encode();
    else decode();
}
```
