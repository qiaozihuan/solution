这篇题解使用了  
+ `gcd` 容斥
+ 欧拉反演
+ 倍数卷积优化

将各个部分分都讲完，并且造了一道加强版的题目 [U523479 P7496 干杯！再会！（加强版）](https://www.luogu.com.cn/problem/U523479)。

借鉴了第一篇 [wolfind](https://www.luogu.com.cn/article/5y7vfo0o) 的题解。
## $n\le 8$
时间复杂度： $\Theta(n!n)$

直接枚举排列 $p$。
```cpp
int n;
int a[N], b[N], p[N];
ModInt ans;

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    
    cin >> n;
    fup(i, 1, n) cin >> a[i];
    fup(i, 1, n) cin >> b[i];

    iota(p, p+N, 0);
    do {
        ModInt F, G;
        fup(i, 1, n) {
            ModInt x = __gcd(a[i], b[p[i]]);
            F += x * x;
            G += x;
        }
        ans += F / n - (G / n) * (G / n);
    } while(next_permutation(p+1, p+n+1));

    cout << ans << endl;
}
```

## $n\le 100$
时间复杂度： $\Theta(n^4)$

方差 $c(a) = \bar {a^2}-{\bar a}^2$。

对答案推导：
$$
\begin{aligned}
\sum_p\sigma(c) &= \sum_p\left\{ \frac{\sum_i a_i^2}{n} - \left(\frac{\sum_ia_i}{n}\right)^2 \right\}\\
&= \frac{\sum_p\sum_i a_i^2}{n} - \sum_p\left(\frac{\sum_ia_i}{n}\right)^2\\
&= \frac{\sum_i\sum_p (n-1)!\gcd^2(a_i,b_{p_i})}{n} - \frac{\sum_p(\sum_ia_i)^2}{n^2}\\
S^2&=\sum_ia_i^2+\sum_i\sum_j[i\neq j]a_ia_j
\end{aligned}
$$
$S^2$ 可以直接枚举求出来。

```cpp
int n;
int a[N], b[N], p[N];
ModInt g[N][N];
ModInt F, G;

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    
    cin >> n;
    fup(i, 1, n) cin >> a[i];
    fup(i, 1, n) cin >> b[i];
    fup(i, 1, n) fup(j, 1, n) g[i][j] = __gcd(a[i], b[j]);

    fup(i, 1, n) fup(j, 1, n) F += g[i][j] * g[i][j]; 
    fup(i, 1, n-1) F *= i;

    fup(i1, 1, n) fup(i2, 1, n) fup(j1, 1, n) fup(j2, 1, n) 
	    if(i1 != i2) if(j1 != j2) {
	        G += g[i1][j1] * g[i2][j2];
	    }
    fup(i, 1, n-2) G *= i;  

    cout << (F - (F + G) / n) / n << endl;
}
```
## $W\le 10^3$
时间复杂度： $\Theta(W^2\log W)$ 

把 
```cpp
fup(i1, 1, n) fup(i2, 1, n) fup(j1, 1, n) fup(j2, 1, n) 
	if(i1 != i2) if(j1 != j2) {
		G += g[i1][j1] * g[i2][j2];
	}
```
展开
```cpp
ModInt S = 0;
fup(i, 1, 1000) fup(j, 1, 1000) S += g[i][j] * c[i][j];
G += S * S;

fup(i, 1, 1000) {
	S = 0;
	fup(j, 1, 1000) S += g[i][j] * c[i][j];
	G -= S * S / cnt[0][i]; 
}
fup(j, 1, 1000) {
	S = 0;
	fup(i, 1, 1000) S += g[i][j] * c[i][j];
	G -= S * S / cnt[1][j];
}
fup(i, 1, 1000) fup(j, 1, 1000) {
	G += g[i][j] * g[i][j] * c[i][j];
}
```
枚举 $n$ 变成枚举值域。
```cpp
int n;
int a[N], b[N];
ModInt g[W][W];
int c[W][W];
int cnt[2][N];
ModInt F, G, S;

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    
    cin >> n;
    fup(i, 1, n) cin >> a[i], cnt[0][a[i]]++;
    fup(i, 1, n) cin >> b[i], cnt[1][b[i]]++;
    fup(i, 1, 1000) fup(j, 1, 1000) g[i][j] = __gcd(i, j);
    fup(i, 1, 1000) fup(j, 1, 1000) c[i][j] = cnt[0][i] * cnt[1][j];

    fup(i, 1, 1000) fup(j, 1, 1000) F += g[i][j] * g[i][j] * c[i][j]; 
    fup(i, 1, n-1) F *= i;

    fup(i, 1, 1000) fup(j, 1, 1000) S += g[i][j] * c[i][j];
    G += S * S;
    fup(i, 1, 1000) {
        S = 0;
        fup(j, 1, 1000) S += g[i][j] * c[i][j];
        G -= S * S / cnt[0][i]; 
    }
    fup(j, 1, 1000) {
        S = 0;
        fup(i, 1, 1000) S += g[i][j] * c[i][j];
        G -= S * S / cnt[1][j];
    }
    fup(i, 1, 1000) fup(j, 1, 1000) {
        G += g[i][j] * g[i][j] * c[i][j];
    }
    fup(i, 1, n-2) G *= i;  

    cout << (F - (F + G) / n) / n << endl;
}
```
## $n\le 10^6$
时间复杂度： $\Theta(n\log n)$
### $F$
$$
\begin{aligned}
F &= \sum_{i=1}^n\sum_{j=1}^n {\gcd}^2(a_i,b_j) \\
F_x&=\sum_{i=1}^n\sum_{j=1}^n[\gcd(a_i,b_j)=x] \\
f_x&=\sum_{i=1}^n\sum_{j=1}^n[x|\gcd(a_i,b_j)] \\
&= \sum_{i=1}^n\sum_{j=1}^n[x|a_i][x|b_j]\\
&= \sum_{i=1}^n[x|a_i]\sum_{i=1}^n[x|b_i]\\
f_x &= \sum_{i=1}^{\left\lfloor \frac nx \right\rfloor} F_{ix} \\
F_x &= f_x-\sum_{i=2}^{\left\lfloor \frac nx \right\rfloor} F_{ix} \\
F &= \sum_{x=1}^n F_x\times x^2
\end{aligned}
$$
复杂度为： $\Theta\left( \sum\limits_{i=1}^n \left\lfloor \dfrac ni \right\rfloor \right) = \Theta(n\log n)$ 
### $G$
考虑之前 $\Theta(W^2\log W)$ 的优化。

设 
$$
G=tot_1-tot_2-tot_3+tot_4
$$
#### $tot_1$
$$
\begin{aligned}
tot_1 &= \left(\sum_{i=1}^n\sum_{j=1}^n\gcd(a_i,b_j)\right)^2 \\
&= \left(\sum_{x=1}^n F_x\times x\right)^2
\end{aligned}
$$
#### $tot_{2/3}$
$$
\begin{aligned}
tot_2 &= \sum_{i=1}^n\sum_{j_1=1}^n\sum_{j_2=1}^n \gcd(a_i,b_{j_1})\times\gcd(a_i,b_{j_2}) \\
&= \sum_{i=1}^n \left( \sum_{j=1}^n\gcd(a_i, b_j) \right)^2 \\
&= \sum_{i=1}^n \left( \sum_{j=1}^n \sum_{d|\gcd(a_i,b_j)} \varphi(d)  \right)^2 \\
&= \sum_{i=1}^n \left( \sum_{j=1}^n \sum_{d|a_i\land d|b_j} \varphi(d)  \right)^2 \\
&= \sum_{i=1}^n \left( \sum_{j=1}^n \sum_d [d|a_i][d|b_j] \varphi(d)  \right)^2 \\
&= \sum_{i=1}^n \left( \sum_d [d|a_i]\sum_{j=1}^n[d|b_j] \varphi(d)  \right)^2 \\
G_x &=\sum_{j=1}^n[x|b_j]\varphi(x) \\
tot_2 &=  \sum_{i=1}^n \left( \sum_{d|a_i} G_d  \right)^2 \\
\end{aligned}
$$
#### $tot_4$
$$tot4=F$$
```cpp

int n;
int a[N], b[N];
int ca[N], cb[N];
ModInt F[N], f[N], sa[N], sb[N];
ModInt S[N], G[N];
ModInt res[3], tot[5];
int phi[N];

namespace Sieve {
    vector<int> pri;
    bool npr[N];

    void sieve() {
        phi[1] = 1;
        for (int i = 2; i < N; i++) {
            if (!npr[i]) {
                pri.push_back(i);
                phi[i] = i - 1;
            }
            for (int j : pri) {
                if (i * j >= N) break;
                npr[i * j] = true;
                if (i % j == 0) {
                    phi[i * j] = phi[i] * j;
                    break;
                }
                phi[i * j] = phi[i] * phi[j];
            }
        }
    }
}

signed main() {
    Sieve::sieve();
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    
    cin >> n;
    fup(i, 1, n) cin >> a[i], ca[a[i]]++;
    fup(i, 1, n) cin >> b[i], cb[b[i]]++;

    /* F_x / f_x */
    fup(i, 1, W) for(int j = i; j <= W; j += i) {
        sa[i] += ca[j];
        sb[i] += cb[j];
    }
    fup(i, 1, W) f[i] = sa[i] * sb[i];
    fdn(i, W, 1) {
        F[i] = f[i];
        for(int j = i + i; j <= W; j += i) F[i] -= F[j];
    }
    
    /* res 1 */
    fup(i, 1, W) res[1] += F[i] * i * i;


    /* res 2 */
    /*   tot 1   */
    fup(i, 1, W) tot[1] += F[i] * i; tot[1] = tot[1] * tot[1];
    /*   tot 2   */
    mms(G, 0); mms(S, 0);
    fup(i, 1, W) for(int j = i; j <= W; j += i) G[i] += cb[j] * phi[i];
    fup(i, 1, W) for(int j = i; j <= W; j += i) S[j] += G[i];
    fup(i, 1, n) tot[2] += S[a[i]] * S[a[i]];
    /*   tot 3   */
    mms(G, 0); mms(S, 0);
    fup(i, 1, W) for(int j = i; j <= W; j += i) G[i] += ca[j] * phi[i];
    fup(i, 1, W) for(int j = i; j <= W; j += i) S[j] += G[i];
    fup(i, 1, n) tot[3] += S[b[i]] * S[b[i]];
    /*   tot 4   */
    tot[4] = res[1];
    res[2] = tot[1] - tot[2] - tot[3] + tot[4];

    fup(i, 1, n-1) res[1] *= i;
    fup(i, 1, n-2) res[2] *= i;

    cout << (res[1] - (res[1] + res[2]) / n) / n << endl;
}
```
## $n\le 5\times 10^6$
### 倍数卷积
对于这一类的式子
#### 一
$$
\begin{aligned}
f_i&=\sum_{i|d} g_d
\end{aligned}
$$
```cpp
for(int i=1;i<=n;i++)f[i]=g[i];

for(int i=1;i<=(*p);i++)
	for(int j=n/p[i];j>=1;j--)
			f[j]+=f[j*p[i]];
```
#### 二
$$f_i=\sum_{d|i}g_d$$
```cpp
for(int i=1;i<=n;i++)f[i]=g[i];

for(int i=1;i<=(*p);i++)
	for(int j=1;j<=n/p[i];j++)
			f[j*p[i]]+=f[j];
```
时间复杂度： $\Theta(n\log\log n)$ 

所以 
+ $sa,sb,S_2,S_3$ 都可以优化至 $\Theta(n\log\log n)$。
+ $\varphi$ 是 $\Theta(n)$
+ $F$ 是自卷积，复杂度 $\Theta (n\log n)$

**$F$ 是经典 $\gcd$ 容斥，改为欧拉反演**
$$
\begin{aligned}
tot_1&=\left(\sum_{i=1}^n\sum_{j=1}^n \gcd(a_i,b_j)\right)^2\\
&=\left(\sum_{i=1}^n\sum_{d|\gcd(a_i,b_j)}\varphi(d)\right)^2\\
&=\left(\sum_{d=1}^n sa_dsb_d\varphi(d)\right)^2 \\
\end{aligned}
$$
$$
\begin{aligned}
res_1=\sum_{i=1}^n\sum_{j=1}^n{\gcd}^2(a_i,b_j)
\end{aligned}
$$
考虑设 $n^2=\sum\limits_{d|n}\tau(d)$。
狄利克雷卷积形式：
$$
id_2=\tau*\mathbb 1 \Longrightarrow id_2*\mathbb 1^{-1}=\tau
$$
所以 $\tau$ 是积性函数，直接上线性筛。
$$
\begin{aligned}
\tau(p^k)&=\sum_{i=0}^k id_2(p^i)\mu(p^{k-i})\\
&=id_2(p^k)-id_2(p^{k-1})
\end{aligned}
$$
结束了。{ }
# 代码
```cpp
// clang-format off
/*
Time: 
lable []
Wrong Answer:
    1. 
*/
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define fup(i, bg, ed) for(int i = (bg); i <= (ed); ++i)
#define fdn(i, bg, ed) for(int i = (bg); i >= (ed); --i)
#define mms(f, x) memset(f, x, sizeof f)
#ifdef cDebug
FILE* dbg_stream = fopen("dbg.log", "w");
#define pdbg(...) fprintf(dbg_stream, __VA_ARGS__), fflush(dbg_stream)
#else 
#define pdbg(...) 1
#endif

typedef long long lld;
const int N = 1e6+10;
const int W = 1e6;
using namespace std;

const int P = 1e9 + 7;

lld qpow(lld x, lld p=P-2){
    lld res=1;
    for(;p;p>>=1,x=x*x%P)if(p&1)res=res*x%P;
    return res;
}
struct ModInt {
    int x;
    ModInt(lld _x) : x(_x) {}
    ModInt() : x(0) {}
    friend ModInt operator * (const ModInt& l,const ModInt& r){
        return {1ll * l.x * r.x % P };
    }
    friend ModInt operator ^ (const ModInt& l,const int& r){
        return {qpow(l.x,r)};
    }
    friend ModInt operator ^ (const ModInt& l,const ModInt& r){
        return {qpow(l.x,r.x)};
    }
    friend ModInt operator / (const ModInt& l,const ModInt& r){
        return {1ll * l.x * qpow(r.x) % P};
    }
    friend ModInt operator + (const ModInt& l,const ModInt& r){
        return {(l.x + r.x) % P};
    }
    friend ModInt operator - (const ModInt& l,const ModInt& r){
        return {(l.x - r.x + P) % P};
    }
    friend ModInt& operator += (ModInt& l,const ModInt& r){
        return l=l+r;
    }
    friend ModInt& operator *= (ModInt& l,const ModInt& r){
        return l=l*r;
    }
    friend ModInt& operator -= (ModInt& l,const ModInt& r){
        return l=l-r;
    }
    friend ModInt& operator /= (ModInt& l,const ModInt& r){
        return l=l/r;
    }
    ModInt& operator= (const int& r){
        return *this=ModInt(r);
    }
};

ostream& operator<<(ostream& os, ModInt&& r) {
    os << r.x;
    return os;
}
ostream& operator<<(ostream& os, ModInt& r) {
    os << r.x;
    return os;
}

int n;
int a[N], b[N];
int ca[N], cb[N];
ModInt F[N], f[N];
ModInt sa[N], sb[N];
ModInt S[N], G[N];
ModInt res[3], tot[5];
ModInt phi[N], tau[N];
vector<int> prs;

namespace Sieve {
    bool npr[N];

    void sieve() {
        phi[1] = 1; tau[1] = 1;
        for (int i = 2; i < N; i++) {
            if (!npr[i]) {
                prs.push_back(i);
                phi[i] = i - 1;
                tau[i] = ModInt(i) * i - 1;
            }
            for (int j : prs) {
                if (i * j >= N) break;
                npr[i * j] = true;
                if (i % j == 0) {
                    phi[i * j] = phi[i] * j;
                    tau[i * j] = tau[i] * j * j;
                    break;
                }
                phi[i * j] = phi[i] * phi[j];
                tau[i * j] = tau[i] * tau[j];
            }
        }
    }
}

signed main() {
    Sieve::sieve();
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    
    cin >> n;
    fup(i, 1, n) cin >> a[i], ca[a[i]]++;
    fup(i, 1, n) cin >> b[i], cb[b[i]]++;

    /* F_x / f_x */
    // fup(i, 1, W) for(int j = i; j <= W; j += i) {
    //     sa[i] += ca[j];
    //     sb[i] += cb[j];
    // }
    fup(i, 1, W) sa[i] = ca[i];
    fup(i, 1, W) sb[i] = cb[i];
    for(int pr: prs) for(int j = W / pr; j >= 1; j--) sa[j] += sa[j * pr], sb[j] += sb[j * pr];

    // fup(i, 1, W) f[i] = sa[i] * sb[i];
    // fdn(i, W, 1) {
    //     F[i] = f[i];
    //     for(int j = i + i; j <= W; j += i) F[i] -= F[j];
    // }
    
    /* res 1 */
    // fup(i, 1, W) res[1] += F[i] * i * i;
    fup(i, 1, W) res[1] += sa[i] * sb[i] * tau[i];



    /* res 2 */
    /*   tot 1   */
    // fup(i, 1, W) tot[1] += F[i] * i; tot[1] = tot[1] * tot[1];
    fup(i, 1, W) tot[1] += sa[i] * sb[i] * phi[i]; tot[1] = tot[1] * tot[1];
    /*   tot 2   */
    mms(G, 0); mms(S, 0);
    fup(i, 1, W) G[i] = sb[i] * phi[i];
    // fup(i, 1, W) for(int j = i; j <= W; j += i) S[j] += G[i];
    fup(i, 1, W) S[i] = G[i]; 
    for(int pr: prs) for(int j = 1; j <= W / pr; j++) S[j * pr] += S[j];
    fup(i, 1, n) tot[2] += S[a[i]] * S[a[i]];
    /*   tot 3   */
    mms(G, 0); mms(S, 0);
    fup(i, 1, W) G[i] = sa[i] * phi[i];
    // fup(i, 1, W) for(int j = i; j <= W; j += i) S[j] += G[i];
    fup(i, 1, W) S[i] = G[i]; 
    for(int pr: prs) for(int j = 1; j <= W / pr; j++) S[j * pr] += S[j];
    fup(i, 1, n) tot[3] += S[b[i]] * S[b[i]];
    /*   tot 4   */
    tot[4] = res[1];
    res[2] = tot[1] - tot[2] - tot[3] + tot[4];

    fup(i, 1, n-1) res[1] *= i;
    fup(i, 1, n-2) res[2] *= i;

    cout << (res[1] - (res[1] + res[2]) / n) / n << endl;
}
```
