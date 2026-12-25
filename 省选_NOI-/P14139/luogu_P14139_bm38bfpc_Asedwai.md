又学到了新的 trick。
## 思路
考虑对 $f(n):=\sum_{x=1}^n\left\lfloor\frac {x^2}n\right\rfloor+\lfloor \sqrt{nx}\rfloor$ 变形：
$$
f(n)=\sum_{x=1}^n\left\lfloor\frac{x^2}n\right\rfloor+\sum_{x=1}^n\left\lfloor \sqrt{nx}\right\rfloor
$$
考虑如何计算左半部分。不妨枚举 $\lfloor\frac{x^2}n\rfloor$ 的值，则有：
$$
\begin{align*}
f(n)&=\sum_{x=0}^n \left(\min\left(n,\left\lceil\sqrt{(x+1)n}\right\rceil-1\right)-\left\lceil\sqrt{xn}\,\right\rceil+1\right)x+\sum_{x=1}^n\left\lfloor \sqrt{nx}\right\rfloor\\
&=\sum_{x=1}^{n}{(n-\lceil \sqrt{xn}\rceil+1)}+\sum_{x=1}^n\lfloor \sqrt{nx}\rfloor\\
&=n(n+1)+\sum_{x=1}^n{\left(\left\lfloor\sqrt{nx}\right\rfloor-\left\lceil\sqrt{nx}\,\right\rceil\right)}
\end{align*}
$$
显然，对于 $\forall a\in\R$，满足 $\lfloor a\rfloor-\lceil a\rceil=\begin{cases}0 & a\in \Z\\-1 &a\notin\Z\end{cases}$。因此我们只需要计算满足 $\sqrt{nx}$ 为整数即 $nx$ 为完全平方数的 $x\in [1,n]$ 的个数 $cnt$，则 $f(n)=n^2+cnt$。

---

考虑如何计算 $cnt$。计算使 $\sqrt{nx}\in\Z$ 的最小整数 $k=x$，则显然任意满足 $\sqrt{nx}\in\Z$ 的整数 $x$ 均满足 $k\mid x$，那么此时需满足 $\frac{x}{k}$ 为完全平方数。不难得到 $cnt=\lfloor \sqrt{\frac{n}{k}}\rfloor$。$k$ 的 $O(\sqrt n)$ 计算方法不再阐述，详见 [P8754](https://www.luogu.com.cn/problem/P8754)。  

现在 $n\le 10^{18}$，根号复杂度不再适用。考虑处理出 $10^6$ 以内的质数（不超过 $10^5$ 个），先像根号复杂度算法一样暴力处理 $n$ 在 $10^6$ 以内的质因子。对于 $n$ 的大于 $10^6$ 的质因子，显然最多只有 $2$ 个。那么只需要判断暴力处理完后的 $n$ 是否是完全平方数即可。

## 实现
注意乘法过程中不要爆 `long long`。
```cpp
LL query(LL n) {
    LL k = 1; 
    fer(i, 1, tot) {
        int cnt = 0; 
        while(n % prime[i] == 0) {
            cnt ++; 
            n /= prime[i]; 
        }
        if(cnt & 1) k *= prime[i]; 
    }
/*
对于此时的 n：

1. 若 n=1，k 乘不乘 n 均不影响答案；
2. 若 n 还能被表示为 1 个质因数的乘积，需要让 k 乘上该质因数即 n；
3. 若 n 还能被表示为 2 个相同质因数的乘积，不用计入答案；
4. 若 n 还能被表示为 2 个不同质因数的乘积，则它们的次数都为 1，需要让 k 乘上这两个质因数的积即 n。

显然 2 和 4 均满足 n 不为完全平方数。1 和 3 均满足 n 为完全平方数。
*/
    if((LL)sqrt(n) != sqrt(n)) k *= n;
    return k; 
}
signed main() { 
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr); 
    init(1e6); 
    cin >> T; 
    while(T --) {
        cin >> n; 
        modint ans = n; 
        ans *= n; 
        ans += (LL)sqrtl(n / query(n)); 
        cout << ans << endl; 
    }
    return 0; 
}
```
