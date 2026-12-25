**在这一篇文章中，不默认 $S=\{x\in\N:1\le x\le n\}$。**

## $n\le 20$
如果直接子集枚举，至少会有 $\mathcal{O}(2^n)$ 的复杂度，对于较大的 $n$ 会直接 TLE，接下来考虑怎么优化。

## $n\le 70$
设第 $i$ 个素数是 $p_i$，且 $\pi(n)=m$，考虑多少个集合 $T\subseteq\{1,\cdots,n\}$ 满足 $f(T)=p_i$。

对于集合 $T$，记 $M(T)=\{p\in\mathbb{P}:\exists x\in T,p|x\}$。那么满足 $f(T)=p_i$ 的 $T$，需要让 $1\le j<i$ 都满足 $T$ 中存在一个数是 $p_j$ 的倍数，且 $T$ 中任一个数都不是 $p_i$ 的倍数，也就是要 $p_1,\cdots,p_{i-1}\in M(T)$，$p_i\notin M(T)$。

考虑状压 DP，$\mathrm{dp}_{x,A}$ 表示元素不超过 $x$，且 $M(T)=A$ 的集合 $T$ 的个数，那么对于每一个 $\mathrm{dp}_{x,A}$，都会对 $\mathrm{dp}_{x+1,A}$ 和 $\mathrm{dp}_{x+1,A\cup M(x)}$ 有贡献。

这里 $A$ 在实现时可以使用素数编号的位掩码，例如 $\{2,5,7\}$ 对应掩码 $(1101)_2$，为了方便后面的计算，这里可以选择压掉 $\mathrm{dp}$ 的第一维，且 $A$ 按位掩码倒序枚举。（这就比较像背包 DP 的维度压缩）

所以满足 $f(T)=p_i$ 的集合 $T$ 个数是
$$\sum_{A\subseteq\{p_{i+1},\cdots,p_{m}\}}\mathrm{dp}_{\{p_1,\cdots,p_{i-1}\}\cup A}$$

因此答案是
$$\sum_{i=1}^m\sum_{A\subseteq\{p_{i+1},\cdots,p_{m}\}}\mathrm{dp}_{\{p_1,\cdots,p_{i-1}\}\cup A}+p_{m+1}\mathrm{dp}_{\{p_1,\cdots,p_m\}}$$

这样，时间复杂度是 ${\displaystyle\mathcal{O}\left(n\cdot2^{m}+\sum_{i=1}^{m}2^{m-i}\right)}=\mathcal{O}\left(n2^{\pi(n)}\right)$。

## $n\le 150$
对于大于 $n/2$ 的素数 $p$，集合 $S=\{1,\cdots,n\}$ 中只有元素 $p$ 是 $p$ 的倍数，利用这个性质，可以减少一些状压 DP 需要考虑的素数，具体地，对于状压 DP 中的 $A$，总是不包含任一大于 $n/2$ 的素数，且状压 DP 的贡献中不包括任何存在大于 $n/2$ 的素数的集合。

对于小于等于 $n/2$ 的素数 $p_i$，它的贡献集合需要包含 $p_1,\cdots,p_{i-1}$，但不包含 $p_i$，那么贡献集合形如 $\{p_1,\cdots,p_{i-1}\}\cup A\cup B$，其中 $A\subseteq\{p_{i+1},\cdots,p_{\pi(n/2)}\},B\subseteq\{p_{\pi(n/2)+1},\cdots,p_m\}$，由于当 $A$ 确定时 $B$ 的每一种选法不会影响小于 $n/2$ 的素数，所以贡献集合个数是 $\mathrm{dp}_{\{p_1,\cdots,p_{i-1}\}\cup A}\cdot2^{m-\pi(n/2)}$。

对于大于 $n/2$ 且小于等于 $n$ 的素数 $p_i$，它的贡献集合一定包含一切小于 $p_i$ 的素数，不包含 $p_i$，而大于 $p_i$ 且小于等于 $n$ 的素数可以随意含有，因此状压 DP 对应的 $A$ 是包含一切小于等于 $n/2$ 的素数的集合，于是贡献集合个数是 $\mathrm{dp}_A\cdot 2^{m-i}$。

对于大于 $n$ 的最小素数 $p_{m+1}$，它的贡献集合必须含有小于等于 $n$ 的一切素数。这样就可以求出贡献集合个数是 $dp_{\{p_1,\cdots,p_{\pi(n/2)}\}}$。

至此，时间复杂度降到了 $\mathcal{O}\left(n2^{\pi(n/2)}\right)$。

## $n\le 2000$
我们还可以继续挖掘性质。对于含有大于 $\sqrt{n}$ 的素因子 $p$ 的整数 $a$，它的素因子只有 $p$ 是大于 $\sqrt{n}$ 的，所以还可以进一步减少状压 DP 考虑的全集范围。

对于小于等于 $\sqrt{n}$ 的素数，可以使用像 $n\le 70$ 那样的状压 DP（不能使用 $n\le 150$ 的，因为它舍弃了一些贡献集合），但是需要舍弃所有大于 $\sqrt{n}$ 的素因子的掩码。

下面考虑如何计算大于 $\sqrt{n}$ 的素数的贡献。

我们需要对每一个数贴上标签，这个标签是它的所有小于等于 $\sqrt{n}$ 的素因子组成的集合的掩码（关于素数的编号），然后对每一个数分组，其中这个数如果所有质因子都小于等于 $\sqrt{n}$，就分在第 $0$ 组，否则设最大质因子是 $p$，就会分在第 $\pi(p)-\pi\left(\sqrt{n}\right)$ 组。

为了便于描述，下面称小于等于 $\sqrt{n}$ 的素数是小素数，一个整数的小素数集合是整除这个整数的所有小素数组成的集合，一个集合 $S\subseteq\{1,2,\cdots,n\}$ 的小素数集合是 $S$ 中所有数的小素数集合的并集，小素数组成的集合记为 $P$。

然后需要计算对于每一组 $i$，小素数集合是 $S$ 的子集的数字个数 $f_{i,S}$，这个可以使用高维前缀和计算。令 $g_{i,S}=2^{f_{i,S}}$，就表示第 $i$ 组中满足小素数集合的并集是 $S$ 的子集的个数。

为了 $f(T)=p$，需要所有小于 $p$ 的素数整除 $T$ 中某一数字，$p$ 不整除 $T$ 中所有数字，而大于 $p$ 的素数是随便的。这里存在前缀和后缀的性质，所以可以考虑前缀乘积和后缀乘积。

令 $\operatorname{pre}_{i,S}$ 是前 $i\ (i\ne 0)$ 组数中，**每一组都需要选择数字**，选出的数字组成的集合的小素数集合是 $S$ 的选择方法数，那么因为每一组无交集，所以可以使用 $\operatorname{pre}_{i,S}=\operatorname{pre}_{i-1,S}(g_{i,S}-1)$ 递推计算，初始值是 $\operatorname{pre}_{0,S}=1$。

令 $\operatorname{suf}_{i,S}$ 是第 $i$ 组数到第 $m-\pi\left(\sqrt{n}\right)$ 组数中，**每一组都不要求有数字被选择**，选出的数字组成的集合的小素数集合是 $S$ 的选择方法数，那么 $\operatorname{suf}_{i,S}=\operatorname{suf}_{i+1,S}g_{i,S}$ 就是递推式，初始值是 $\operatorname{suf}_{j,S}=1$，其中 $j=m+1-\pi\left(\sqrt{n}\right)$。

对于计算 $f(T)=p_{i+\pi\left(\sqrt{n}\right)}$ 的 $T$ 的个数，当然需要小于 $p_{i+\pi\left(\sqrt{n}\right)}$ 的素数都存在一个 $T$ 中的数 $a$ 使得这个素数整除 $a$，关键在于如何确定小素数的情况，可以先让 $T$ 的小素数集合是 $S$ 的子集，然后大于 $\sqrt{n}$ 且小于 $p_{i+\pi\left(\sqrt{n}\right)}$ 的素数都存在一个 $T$ 中的数 $a$ 使得这个素数整除 $a$，这样的选择方案数是 $\operatorname{pre}_{i,S}\operatorname{suf}_{i+2,S}g_{0,S}$。接下来可以使用容斥原理，就能得到要求的个数了。

对于 $f(T)=p_{m+1}$，也是需要考虑小素数集合 $S$，只是容斥的式子从 $\operatorname{pre}_{i,S}\operatorname{suf}_{i+2,S}g_{0,S}$ 变为 $\operatorname{pre}_{u,S}g_{0,S}$，其中 $u=\pi(n)-\pi\left(\sqrt{n}\right)$。

这样，最终的时间复杂度就是 $\mathcal{O}\left(\pi(n)\pi\left(\sqrt{n}\right)2^{\pi\left(\sqrt{n}\right)}+n2^{\pi\left(\sqrt{n}\right)}\right)=\mathcal{O}\left(\frac{n\sqrt{n}}{(\ln n)^2}2^{\pi\left(\sqrt{n}\right)}\right)$。

## 代码
这一题涉及的素数不多，有 $\pi(2000)+1=304$ 个，你可以直接硬编码素数。

```cpp line-numbers
#include<iostream>
using namespace std;
typedef long long ll;
const int N = 2001, T = 310, M = 1<<14;
const ll mod = 998244353;
int n, m, f[T][M], msk[N], big[N];
int prime[]={2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 251, 257, 263, 269, 271, 277, 281, 283, 293, 307, 311, 313, 317, 331, 337, 347, 349, 353, 359, 367, 373, 379, 383, 389, 397, 401, 409, 419, 421, 431, 433, 439, 443, 449, 457, 461, 463, 467, 479, 487, 491, 499, 503, 509, 521, 523, 541, 547, 557, 563, 569, 571, 577, 587, 593, 599, 601, 607, 613, 617, 619, 631, 641, 643, 647, 653, 659, 661, 673, 677, 683, 691, 701, 709, 719, 727, 733, 739, 743, 751, 757, 761, 769, 773, 787, 797, 809, 811, 821, 823, 827, 829, 839, 853, 857, 859, 863, 877, 881, 883, 887, 907, 911, 919, 929, 937, 941, 947, 953, 967, 971, 977, 983, 991, 997, 1009, 1013, 1019, 1021, 1031, 1033, 1039, 1049, 1051, 1061, 1063, 1069, 1087, 1091, 1093, 1097, 1103, 1109, 1117, 1123, 1129, 1151, 1153, 1163, 1171, 1181, 1187, 1193, 1201, 1213, 1217, 1223, 1229, 1231, 1237, 1249, 1259, 1277, 1279, 1283, 1289, 1291, 1297, 1301, 1303, 1307, 1319, 1321, 1327, 1361, 1367, 1373, 1381, 1399, 1409, 1423, 1427, 1429, 1433, 1439, 1447, 1451, 1453, 1459, 1471, 1481, 1483, 1487, 1489, 1493, 1499, 1511, 1523, 1531, 1543, 1549, 1553, 1559, 1567, 1571, 1579, 1583, 1597, 1601, 1607, 1609, 1613, 1619, 1621, 1627, 1637, 1657, 1663, 1667, 1669, 1693, 1697, 1699, 1709, 1721, 1723, 1733, 1741, 1747, 1753, 1759, 1777, 1783, 1787, 1789, 1801, 1811, 1823, 1831, 1847, 1861, 1867, 1871, 1873, 1877, 1879, 1889, 1901, 1907, 1913, 1931, 1933, 1949, 1951, 1973, 1979, 1987, 1993, 1997, 1999, 2003};
struct modint{
    ll a;
    modint(){}
    modint(int a):a(a%mod){}
    modint(ll a):a(a%mod){}
    modint operator+(const modint &b) const {return modint(a+b.a);}
    modint operator-(const int &b) const {return modint(a-b+mod);}
    modint operator*(const modint &b) const {return modint(a*b.a);}
    modint operator*(const int &b) const {return modint(a*b);}
    modint& operator+=(const modint &b) {a+=b.a;if(a>=mod)a-=mod;return *this;}
    modint& operator-=(const modint &b) {a+=mod-b.a;if(a>=mod)a-=mod;return *this;}
    friend ostream& operator<<(ostream &os, const modint &a) {return os<<a.a;}
} pow2[M], dp[M], g[T][M], pre[T][M], suf[T][M], ans;

int main(){
    pow2[0] = 1;
    for(int i=1;i<M;++i) pow2[i] = pow2[i-1] * 2;
    cin>>n;
    while(prime[m]*prime[m]<=n){
        int p = prime[m];
        for(int i=p;i<=n;i+=p) msk[i] += 1<<m;
        ++m;
    }
    // primepi & big factor
    int pi = m;
    while(prime[pi] <= n){
        int p = prime[pi];
        for(int i=p;i<=n;i+=p) big[i] = pi - m + 1;
        ++pi;
    }
    // DP O(pi(sqrt(n))*2^pi(sqrt(n)))
    for(int x=1;x<=n;++x) ++f[big[x]][msk[x]], dp[msk[x]]+=1;
    for(int i=0;i<m;++i)
        for(int j=0;j<(1<<m);++j)
            if (j & (1 << i))
                dp[j] += dp[j^(1<<i)];
    for(int i=0;i<(1<<m);++i) dp[i] = pow2[dp[i].a];
    for(int i=0;i<=m;++i)
        for(int j=0;j<(1<<m);++j)
            if (j & (1<<i))
                dp[j] -= dp[j^(1<<i)];
    // SOS DP O((pi(n)-pi(sqrt(n)))*pi(sqrt(n))*2^pi(sqrt(n)))
    for(int j=0;j<=pi-m;++j){
        for(int x=0;x<m;++x)
            for(int i=0;i<(1<<m);++i)
                if (i & (1<<x))
                    f[j][i] += f[j][i^(1<<x)];
        for(int i=0;i<(1<<m);++i)
            g[j][i] = pow2[f[j][i]];
    }
    // calculate pre & suf
    for(int i=0;i<(1<<m);++i){
        pre[0][i] = 1;
        for(int j=1;j<=pi-m;++j)
            pre[j][i] = pre[j-1][i] * (g[j][i] - 1);
    }
    for(int i=0;i<(1<<m);++i){
        suf[pi-m+1][i] = 1;
        for(int j=pi-m;j;--j)
            suf[j][i] = suf[j+1][i] * g[j][i];
    }
    // calculate small prime
    for(int i=0;i<m;++i)
        for(int ms=0;ms<(1<<m-i-1);++ms)
            ans += dp[((ms<<1|1)<<i)-1] * prime[i];
    // big prime
    for(int i=m;i<pi;++i){
        modint cnt = 0;
        for(int ms=0;ms<(1<<m);++ms){
            modint dcnt = pre[i-m][ms] * suf[i-m+2][ms] * g[0][ms];
            if ((m ^ __builtin_popcount(ms)) & 1) cnt -= dcnt;
            else cnt += dcnt;
        }
        ans += cnt * prime[i];
    }
    // prime which is greater than n
    modint cnt = 0;
    for(int ms=0;ms<(1<<m);++ms){
        modint dcnt = pre[pi-m][ms] * g[0][ms];
        if ((m ^ __builtin_popcount(ms)) & 1) cnt -= dcnt;
        else cnt += dcnt;
    }
    ans += cnt * prime[pi];
    cout << ans;
}
```
