## [P10186 [YDOI R1] Lattice](https://www.luogu.com.cn/problem/P10186)
### 题目大意
对于直线 $y=kx,k\in(0,\infty)$，其贡献为该直线经过的所有坐标为 $(x,y),x,y\in\{x|x\leq n,x\in\mathbb Z_+\}$ 的点的个数的平方。计算总贡献和对 $10^9+7$ 取模的值。

### 数据范围
$1\leq n\leq2^{31}-1$。

___
首先转化为纯数学问题。我们知道当 $\gcd(x,y)\neq1$ 时，点 $(x,y)$ 一定与一个切比雪夫距离比自己小的点在同一条题中给出的直线上。故所有直线的数量为
$$\sum^n_{i=1}\sum^n_{j=1}\varepsilon[\gcd(i,j)]$$
而该式中过点 $(i,j)$ 的直线经过的点的个数为 $\min\left(\left\lfloor \frac{n}{i}\right\rfloor,\left\lfloor \frac{n}{j}\right\rfloor\right)$。则我们要求的值即为
$$
\sum^n_{i=1}\sum^n_{j=1}\min\left(\left\lfloor \frac{n}{i}\right\rfloor,\left\lfloor \frac{n}{j}\right\rfloor\right)^2\cdot\varepsilon[\gcd(i,j)]
$$
用莫比乌斯反演化式子即可。
$$
\begin{array}{cl}
&\sum^n_{i=1}\sum^n_{j=1}\min\left(\left\lfloor \frac{n}{i}\right\rfloor,\left\lfloor \frac{n}{j}\right\rfloor\right)^2\cdot\varepsilon[\gcd(i,j)]\\
=&\sum^n_{i=1}\sum^n_{j=1}\min\left(\left\lfloor \frac{n}{i}\right\rfloor,\left\lfloor \frac{n}{j}\right\rfloor\right)^2\sum_{d|\gcd(i,j)}\mu(d)\\
=&\sum^n_{d=1}\sum^{\lfloor n/d\rfloor}_{i=1}\sum^{\lfloor n/d\rfloor}_{j=1}\min\left(\left\lfloor \frac{n}{id}\right\rfloor,\left\lfloor \frac{n}{jd}\right\rfloor\right)^2\mu(d)\\
=&\sum^n_{d=1}\mu(d)\left(2\sum^{\lfloor n/d\rfloor}_{i=1}\sum^{i}_{j=1}\left\lfloor \frac{n}{id}\right\rfloor^2-\sum_{i=1}^{\lfloor n/d\rfloor}\left\lfloor \frac{n}{id}\right\rfloor^2\right)\\
=&\sum^n_{d=1}\mu(d)\sum^{\lfloor n/d\rfloor}_{i=1}(2i-1)\left\lfloor \frac{n}{id}\right\rfloor^2\\
=&\sum^n_{T=1}\left\lfloor \frac{n}{T}\right\rfloor^2\sum_{d|T}\mu(d)(2\times\frac{T}{d}-1)\\
=&\sum^n_{T=1}\left\lfloor \frac{n}{T}\right\rfloor^2\left(2\sum_{d|T}\mu(d)\times\frac{T}{d}-\sum_{d|T}\mu(d)\right)\\
=&\sum^n_{T=1}\left\lfloor \frac{n}{T}\right\rfloor^2\left(2N\circ\mu(T)-u\circ\mu(T)\right)\\
=&\sum^n_{T=1}\left\lfloor \frac{n}{T}\right\rfloor^2\left(2\varphi(T)-\varepsilon(T)\right)\\
\end{array}
$$
这样的话我们在外层使用数论分块，外层时间复杂度为 $\mathcal O(\sqrt n)$。内层中 $\varepsilon(T)$ 可以 $\mathcal O(1)$ 求得区间和。 

如果我们预处理 $\varphi(T)$ 以及其前缀和，时间复杂度为 $\mathcal O(n)$，显然只能拿到 50pts。

由于是求数论函数前缀和，想到运用杜教筛求：

由杜教筛可以得到
$$g(1)S_\varphi(n)=\sum_{i=1}^{n}g\circ\varphi(i)-\sum_{i=2}^{n}g(i)S_\varphi\left(\left\lfloor\frac{n}{i}\right\rfloor\right)$$
取 $g=u$，则
$$S_\varphi(n)=\frac{n(n+1)}{2}-\sum_{i=2}^{n}S_\varphi\left(\left\lfloor\frac{n}{i}\right\rfloor\right)$$

预处理 $\mathcal O(n^{\frac{2}{3}})$ 的 $S_\varphi$，则最终的时间复杂度为 $\mathcal O(n^{\frac{2}{3}})$。

参考代码：
```cpp
#include <iostream>
#include <map>
#include <bitset>
#include <vector>

#define ll long long
#define il inline
#define re register
#define rep(i, s, t) for(re ll i=s; i<=t; ++i)
const ll MAXK=1664510, P=1e9+7;

namespace hel {
    std::map<ll, ll> m;
    ll S_mem[MAXK+3];
    std::bitset<MAXK+3> vis;
    std::vector<ll> Pri;

    void init() {
        S_mem[1] = 1;
        rep(i, 2, MAXK) {
            if(!vis[i]) {
                Pri.push_back(i);
                S_mem[i] = i-1;
            }
            for(ll p:Pri) {
                if(i*p>MAXK) break;
                vis[i*p] = 1;
                if(i%p==0) {
                    S_mem[i*p] = S_mem[i]*p%P;
                    break;
                }
                S_mem[i*p] = S_mem[i]*S_mem[p]%P;
            }
        }
        rep(i, 2, MAXK) S_mem[i] = (S_mem[i-1]+S_mem[i])%P;
        return;
    }

    il ll S(re ll n) {
        if(n<=MAXK) return S_mem[n];
        if(m.count(n)) return m[n];
        re ll l, r;
        re ll ans=0;
        for(l=2, r=0; l<=n; l=r+1) {
            r = n/(n/l);
            ans = (ans+(r-l+1)*S(n/l)%P)%P;
        }
        return m[n]=((n*(n+1)/2%P-ans)%P+P)%P;
    }

    il ll S(re ll l, re ll r) {
        return ((S(r)-S(l-1))%P+P)%P;
    }

    void main() {
        re ll n, l, r, ans=0;
        std::ios::sync_with_stdio(false);
        std::cin.tie(nullptr);
        std::cin >> n;
        init();
        for(l=1, r=0; l<=n; l=r+1) {
            r = n/(n/l);
            ans = (ans+(n/l)*(n/l)%P*(2*S(l, r)%P+(P-(l==1))%P)%P)%P;
        }
        std::cout << ans << '\n';
        return;
    }
}

int main() {
    hel::main();
    return 0;
}
```
