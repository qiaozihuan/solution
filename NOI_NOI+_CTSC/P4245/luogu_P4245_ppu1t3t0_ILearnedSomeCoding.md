上博客获得更好观感：[博客](https://www.cnblogs.com/yizhioier/articles/19389250/p4245tj)。

本题解使用特别大模的 NTT 来去解的。  
前置内容：普通 NTT。  
首先可以发现最终最大系数也就 $10^9\times10^9\times10^5=10^{23}$。所以考虑一个特别大模的 NTT，因为传统三模 NTT 常数特别大。

我用 Python 写了个程序枚举 $k\times2^m+1$ 这样的质数，发现了特别好的一个数：$127\times2^{72}+1$，原因后面来讲。  
高高兴兴做了 NTT 模板之后发现：TLE，70 分。为什么呢？因为我模乘法是这个代码：
```
typedef uint64_t ll;
typedef __uint128_t lll;
inline lll shf(lll a, int n){
    a <<= n;
    a %= MOD;
    return a;
}
lll mul(lll a, lll b){
    ll ah = a >> 64, al = a;
    ll bh = b >> 64, bl = b;
    lll l = (lll)al * bl % MOD;
    lll m = (lll)al * bh % MOD;
    m = (m + (lll)ah * bl) % MOD;
    m = shf(m, 32);
    m = shf(m, 32);
    lll h = (lll)ah * bh % MOD;
    h = shf(h, 40);
    h = shf(h, 40);
    h = shf(h, 48);
    return (l + m + h) % MOD;
}
```
这个是使用把 `__uint128_t` 拆成两个 `uint64_t`，然后再计算。
$$(a_l+a_h\times2^{64})(b_l+b_h\times2^{64})=a_lb_l+(a_lb_h+a_hb_l)\times2^{64}+a_hb_h\times2^{128}$$
然后把 $2^{64}$ 和 $2^{128}$ 给拆成更小的二的次方，否则乘法会爆 `__uint128_t`。  

我发现编译器自带的模函数实在太慢了，然后会超时。  
但是我选了一个很接近 $2^{79}$ 的模，所以我们可以计算商，然后再算余数。商和 `a >> 79` 差不多，所以可以得出近似的商，然后再求精确的商。
```
lll MOD = ((lll)127 << 72) + 1;
lll MM = (lll)1 << 79;
inline lll div(lll a){
    lll res = 0;
    while(a >= MOD){
        lll k = a >> 79;
        res += k;
        a -= k * MOD;
        if(a > MOD && a < MM){  // 不加会出问题
            res++;
            a -= MOD;
        }
    }
    return res;
}
inline lll mod(lll a){
    return a - MOD * div(a);
}
```
最后这样优化就可以过了，最大的的测试点 1.7 秒。  
https://www.luogu.com.cn/record/254764830
```
#include<iostream>
#include<algorithm>
#include<vector>

using namespace std;
typedef unsigned long long ll;
typedef unsigned __int128 lll;
// MOD = (127 << 72) + 1
constexpr lll MOD = ((lll)127 << 72) + 1, MM = ((lll)1 << 79);
constexpr lll G = 3;
// Gi = 199913514441481647379798
constexpr lll Gi = ((lll)10837 << 64) | 6148914691236517206ULL;
// R128 = 2^128 % MOD = 4722365915487014993791
constexpr lll R128 = ((lll)255 << 64) | 18446176691079331711ULL;

lll a[1048576], b[1048576], c[1048576], tmp[1048576];
int rev[1048576];

inline lll div(lll a){
    lll res = 0;
    while(a >= MOD){
        lll k = a >> 79;
        res += k;
        a -= k * MOD;
        if(a > MOD && a < MM){
            res++;
            a -= MOD;
        }
    }
    return res;
}
inline lll mod(lll a){
    return a - MOD * div(a);
}
inline lll smod(lll a){
    if(a < MOD)return a;
    if(a < 2 * MOD)return a - MOD;
    return a - MOD * 2;
}
inline lll shf(lll a, int n){
    a <<= n;
    return mod(a);
}
lll mul(lll a, lll b){
    ll ah = a >> 64, al = a;
    ll bh = b >> 64, bl = b;
    lll l = mod((lll)al * bl);
    lll m = mod((lll)al * bh);
    m = mod(m + (lll)ah * bl);
    m = shf(m, 32);
    m = shf(m, 32);
    lll h = mod((lll)ah * bh);
    h = shf(h, 40);
    h = shf(h, 40);
    h = shf(h, 48);
    return smod(l + m + h);
}

lll qpow(lll a, lll b){
    lll res = 1;
    while(b){
        if(b & 1) res = mul(res, a);
        a = mul(a, a);
        b >>= 1;
    }
    return res;
}
__attribute__((target("avx2")))
void ntt(lll a[], int n, int inv){
    for(int i = 0;i < n;i++){
        if (i < rev[i]) swap(a[i], a[rev[i]]);
    }
    for(int mid = 1;mid < n;mid <<= 1){
        lll wn = qpow(inv == 1 ? G : Gi, (MOD - 1) / (mid << 1));
        for(int i = 0;i < n;i += (mid << 1)){
            lll w = 1;
            #pragma GCC unroll 4
            for(int j = 0;j < mid;j++, w = mul(w, wn)){
                lll x = a[i + j], y = mul(w, a[i + j + mid]);
                a[i + j] = (x + y) % MOD;
                a[i + j + mid] = (x - y + MOD) % MOD;
            }
        }
    }
    if(inv == -1){
        lll inv_n = qpow(n, MOD - 2);
        for(int i = 0;i < n;i++) a[i] = mul(a[i], inv_n);
    }
}

void init_rev(int n){
    int l = 0;
    while ((1 << l) < n) l++;
    for(int i = 0;i < n;i++){
        rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (l - 1));
    }
}

int main(){
    int n, m;
    ll p;
    cin >> n >> m >> p;
    for(int i = 0;i <= n;i++){
        ll x;
        cin >> x;
        a[i] = x;
    }
    for(int i = 0;i <= m;i++){
        ll x;
        cin >> x;
        b[i] = x;
    }
    int lim = 1;
    while(lim <= n + m)lim <<= 1;
    init_rev(lim);
    ntt(a, lim, 1);
    ntt(b, lim, 1);
    for(int i = 0;i < lim;i++){
        a[i] = mul(a[i], b[i]);
    }
    ntt(a, lim, -1);
    for(int i = 0;i <= n + m;i++){
        cout << (ll)(a[i] % p) << (i == n + m ? "" : " ");
    }
}
```
