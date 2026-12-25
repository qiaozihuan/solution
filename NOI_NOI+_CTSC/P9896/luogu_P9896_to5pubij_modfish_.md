## 思路
首先特判一些特殊情况，$m>n$ 答案为 $0$，$m=n$ 答案为环排列数量 $\displaystyle\frac{(n-1)!}{2}$，$m=0$ 答案为 $1$。

剩下的问题就是：求出将 $n$ 个不同元素划分为 $n-m$ 个排列的方案数。注意此处的排列翻转后算同一种。即 $\{1,2,3\}$ 与 $\{3,2,1\}$ 是一样的。

首先让我们考虑这种排列如何计数。很明显长为 $x$ 的排列数量即为 $\displaystyle\frac{x!}{2}$，除以 $2$ 就把翻转造成的重复去掉了。不过 $x=1$ 时，答案不能这么算。

既然长为 $1$ 的排列要另行考虑，那么我们不妨就枚举有多少个元素在长大于 $1$ 的排列内，设为 $i$ 个。

考虑令 $f_{i,x,y}$ 表示总共 $i$ 个元素中，将 $x$ 个元素划分为 $y$ 个**长度大于 $1$** 的排列中的方案数（此处 $y$ 个排列之间有顺序）。很明显有转移：

$$f_{i,x,y}=\sum_{j=0}^{x-2}f_{i,j,y-1}\times\binom{i-j}{x-j}\times\frac{(x-j)!}{2}$$

边界为 $f_{i,0,0}=1$，将 $\displaystyle\binom{i-j}{x-j}$ 展开并化简，有：

$$(i-x)!f_{i,x,y}=\sum_{j=0}^{x-2}\frac{(i-j)!}{2}f_{i,j,y-1}$$

可以记 $g_{i,x,y}=\displaystyle\frac{2^y(i-x)!}{i!}f_{i,x,y}$。除以 $i!$ 是为了让边界仍为 $g_{i,0,0}=1$。得到转移式：

$$g_{i,x,y}=\sum_{j=0}^{x-2}g_{i,j,y-1}$$

$g_{i,x,y}$ 有一个很清晰的组合意义：在数轴上从 $0$ 开始跳跃，一次至少跳过距离 $2$，求有多少种方案跳 $y$ 步到达 $x$。

至少跳过距离 $2$ 不是很好做。考虑将跳过的每一步中抽出来距离 $1$，这样就可以算每一步至少跳距离 $1$ 的方案。即跳 $y$ 步到达 $x-y$，共有：

$$\binom{x-y-1}{y-1}$$

种方案。这是容易说明的，其实就是要在中间 $x-y-1$ 个点中选择 $y-1$ 个途径点，答案自然如上。

故 $g_{i,x,y}=\displaystyle\binom{x-y-1}{y-1}$。进而 $f_{i,x,y}=\displaystyle\frac{i!}{2^y(i-x)!}\binom{x-y-1}{y-1}$。

我们要求的是 $f_{i,i,i-m}=\displaystyle \frac{i!}{2^{i-m}}\binom{m-1}{i-m-1}$。

注意，我们设的 $f_{i,x,y}$ 是计入各个排列之间的顺序的，所以真实的答案应为：

$$\frac{i!}{2^{i-m}(i-m)!}\binom{m-1}{i-m-1}$$

最后把答案求和：

$$\sum_{i=m+1}^{\min(2m,n)}\frac{i!}{2^{i-m}(i-m)!}\binom{m-1}{i-m-1}\times\binom{n}{i}$$

整理得：

$$n!(m-1)!\sum_{i=m+1}^{\min(2m,n)}\frac{1}{2^{i-m}(i-m)!(n-i)!(i-m-1)!(2m-i)!}$$

直接计算即可。时间复杂度 $O(\sum n)$。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 1e5 + 5, p = 1e9 + 7;

ll fac[maxn], infa[maxn], pw[maxn];

ll qpow(ll a, ll x){
    ll res = 1;
    while(x){
        if(x & 1) res = res * a % p;
        a = a * a % p;
        x >>= 1;
    }
    return res;
}

int main(){
    fac[0] = pw[0] = 1;
    ll _2 = qpow(2, p - 2);
    for(int i = 1; i <= 1e5; i ++) fac[i] = fac[i - 1] * i % p, pw[i] = pw[i - 1] * _2 % p;
    infa[(int)1e5] = qpow(fac[(int)1e5], p - 2), pw[(int)1e5] = qpow(pw[(int)1e5], p - 2);
    for(int i = 1e5; i >= 1; i --) infa[i - 1] = infa[i] * i % p;
    int T;
    scanf("%d", &T);
    while(T --){
        int n;
        ll m;
        scanf("%d %lld", &n, &m);
        if(m > n) printf("0\n");
        else if(m == n) printf("%lld\n", fac[n - 1] * _2 % p);
        else if(m == 0) printf("1\n");
        else{
            ll ans = 0;
            for(int i = m + 1; i <= min((int)m * 2, n); i ++){
                ans = (ans + infa[i - m] * infa[n - i] % p * infa[i - m - 1] % p * infa[m * 2 - i] % p * pw[i - m] % p) % p;
            }
            printf("%lld\n", ans * fac[n] % p * fac[m - 1] % p);
        }
    }
    return 0;
}
```
