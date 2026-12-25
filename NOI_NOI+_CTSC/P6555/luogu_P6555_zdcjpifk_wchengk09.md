先考虑 $n=1$ 怎么做。我们发现题目要求的式子是一个 $\sum$ 套 $\sum$ 的形式，因此我们考虑拆贡献，对于每一个 $i\in [1,a_1]$ 统计 $i$ 在所有合法序列中的出现次数 $cnt_i$ 之和，然后乘以 $i$ 即可。再考虑一个经典的拆贡献：$cnt_i=\sum\limits_{j=1}^{+\infty}[cnt_i\geq j]$，也就是说我们只需要分别钦定 $i$ 这个元素在序列中出现了 $1,2,\dots$ 次，然后算出此时的合法序列数量，然后将其相加即可得到答案。这样不会算重，因为对于钦定的这些 $i$，我们只要强制让它们出现在别的 $i$ 之前即可。

考虑枚举最终序列的长度 $l$。根据上述思路，以及插板法，我们可以得到 $n=1$ 时的答案：

$$\sum_{l=1}^{b_1}\sum_{i=1}^{a_1}i\sum_{j=1}^{l}\binom{a_1-1+l-j}{a_1-1}$$

$$=\sum_{l=1}^{b_1}\sum_{j=1}^l \binom{a_1-1+l-j}{a_1-1}\sum_{i=1}^{a_1}i$$

$$=\binom{a_1+1}{2}\sum_{l=1}^{b_1}\binom{a_1+l-1}{a_1}$$

这个式子告诉我们一个结论：对于每一个 $i$，合法的序列数量都是相同的，因此我们只需要对对于任意一个 $i$ 求出合法的序列数量，然后乘以 $1\sim a_i$ 中所有整数的和就可以了。

这个式子还可以继续化简，不过已经没有必要了。

## 

然后再考虑 $n\gt 1$ 的情况。记 $s_i=\sum\limits_{j=1}^i a_j$。

继续沿用上述思路，考虑枚举每一段的长度 $l_1,l_2,\dots,l_n$。然后还是拆贡献，考虑对于第 $i$ 段，也就是 $(s_{i-1},s_i]$ 中的某个元素，统计它在所有合法序列中的出现次数和，然后利用上述结论，直接乘以第 $i$ 段所有元素的和，即 $\binom{s_i+1}{2} - \binom{s_{i-1}+1}{2}$ 即可。

于是我们得到了这个长长的式子：

$$\sum_{l_1\leq b_1,l_2\leq b_2,\dots,l_n\leq b_n}\binom{\sum l}{l_1\ l_2\ \dots\ l_n}\sum_{i=1}^n(\binom{s_i+1}{2} - \binom{s_{i-1}+1}{2})\binom{a_i+l_i-1}{a_i}\prod_{j\neq i} \binom{a_j+l_j-1}{a_j-1}$$

将 $i$ 移到最前面：

$$=\sum_{i=1}^n(\binom{s_i+1}{2} - \binom{s_{i-1}+1}{2})\sum_{l_1\leq b_1,l_2\leq b_2,\dots,l_n\leq b_n}\binom{\sum l}{l_1\ l_2\ \dots\ l_n}\binom{a_i+l_i-1}{a_i}\prod_{j\neq i} \binom{a_j+l_j-1}{a_j-1}$$

我们发现后面这个形式很像一个卷积，考虑构造 EGF：

$$F_i(x)=\sum_{l=0}^{b_i}\frac{\binom{a_i+l-1}{a_i-1}x^l}{l!}$$

$$G_i(x)=\sum_{l=0}^{b_i}\frac{\binom{a_i+l-1}{a_i}(\binom{s_i+1}{2} - \binom{s_{i-1}+1}{2})x^l}{l!}$$

则原问题相当于，对于每一个 $i\in [1,n]$，可以从  $F_i$ 和 $G_i$ 中选择一个，并且恰好有一个 $i$ 选择了 $G_i$，然后将选择的这些生成函数卷起来，并对每一种选择方案求和。

此时可以借鉴分治卷积的思路，对于一个区间 $[l,r]$ 我们只需要记录 $H_0$ 和 $H_1$ 表示该区间内是/否有一个 $i$ 选择了 $G_i$ 的答案，转移时将 $[l,mid]$ 和 $[mid+1,r]$ 的答案合并起来即可。

最终的时间复杂度与分治卷积的复杂度相同，为 $O(n\log n\log k)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using PO = vector<int>;
const int MAXN = 1e5 + 5;
const int MAXV = 2e6 + 5;
const int MOD = 998244353;
const int G = 3;
int n;
int a[MAXN],b[MAXN];
int fac[MAXV],invfac[MAXV];
PO f[MAXN],g[MAXN];

inline void add_eq(int &x,int d){x += d; if (x >= MOD)x -= MOD;}
inline int add(int a,int b){add_eq(a,b); return a;}
inline int sub(int a,int b){return add(a,MOD - b);}

int qpow(int a,ll b){
    int ans = 1;
    while (b){
        if (b & 1)ans = (ll)ans * a % MOD;
        b >>= 1;
        a = (ll)a * a % MOD;
    }
    return ans;
}

int find_mi(int len){
    int ret = 1;
    while (ret < len)ret <<= 1;
    return ret;
}

PO ntt(PO p,int len,bool r){
    p.resize(len,0);
    PO rev(len);
    rev[0] = 0;
    for (int i = 0;i < len;i ++)rev[i] = rev[i >> 1] >> 1 | (i & 1 ? len >> 1 : 0);
    for (int i = 0;i < len;i ++)if (i < rev[i])swap(p[i],p[rev[i]]);
    for (int i = 2;i <= len;i <<= 1){
        int omega = qpow(G,(MOD - 1) / i);
        if (r)omega = qpow(omega,MOD - 2);
        for (int j = 0;j < len;j += i){
            for (int k = j,pw = 1;k < j + (i >> 1);k ++,pw = (ll)pw * omega % MOD){
                int x = p[k],y = p[k + (i >> 1)];
                p[k] = add(x,(ll)y * pw % MOD);
                p[k + (i >> 1)] = sub(x,(ll)y * pw % MOD);
            }
        }
    }
    if (r){
        int inv = qpow(len,MOD - 2);
        for (int i = 0;i < len;i ++)p[i] = (ll)p[i] * inv % MOD;
    }
    return p;
}

PO operator + (PO a,PO b){
    assert(a.size() == b.size());
    for (size_t i = 0;i < a.size();i ++)add_eq(a[i],b[i]);
    return a;
}

PO operator * (PO a,PO b){
    int len = a.size() + b.size() - 1;
    int mi = find_mi(len);
    a = ntt(a,mi,false);
    b = ntt(b,mi,false);
    for (int i = 0;i < mi;i ++)a[i] = (ll)a[i] * b[i] % MOD;
    a = ntt(a,mi,true);
    a.resize(len);
    return a;
}

inline int C(int n,int m){
    if (m < 0 || m > n)return 0;
    return (ll)fac[n] * invfac[n - m] % MOD * invfac[m] % MOD;
}

inline int S2(int x){return ((ll)x * (x + 1) >> 1) % MOD;}

pair<PO,PO> solve(int l,int r){
    if (l == r)return {f[r],g[r]};
    int mid = (l + r) >> 1;
    auto L = solve(l,mid);
    auto R = solve(mid + 1,r);
    return {L.first * R.first,L.first * R.second + L.second * R.first};
}

int main(){
    fac[0] = 1;
    for (int i = 1;i < MAXV;i ++)fac[i] = (ll)fac[i - 1] * i % MOD;
    invfac[MAXV - 1] = qpow(fac[MAXV - 1],MOD - 2);
    for (int i = MAXV - 2;i >= 0;i --)invfac[i] = (ll)invfac[i + 1] * (i + 1) % MOD;

    scanf("%d",&n);
    int k = 0;
    for (int i = 1;i <= n;i ++)scanf("%d%d",a + i,b + i),k += b[i];

    int suma = 0;

    for (int i = 1;i <= n;i ++){
        f[i].resize(b[i] + 1);
        g[i].resize(b[i] + 1);
        int c = (ll)sub(S2(add(suma,a[i])),S2(suma)) * qpow(a[i],MOD - 2) % MOD;
        add_eq(suma,a[i]);
        for (int j = 0;j <= b[i];j ++){
            f[i][j] = (ll)invfac[j] * C(a[i] + j - 1,a[i] - 1) % MOD;
            g[i][j] = (ll)f[i][j] * j % MOD * c % MOD;
        }
    }
    
    auto XC = solve(1,n);
    int ans = 0;
    for (int i = 1;i <= k;i ++)
        add_eq(ans,(ll)fac[i] * XC.second[i] % MOD);
    
    printf("%d\n",ans);
    return 0;
}
```

如果有任何问题欢迎指正。
