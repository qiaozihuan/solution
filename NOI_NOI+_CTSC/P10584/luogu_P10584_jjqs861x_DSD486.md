考虑莫反，那么先转化 $f(ij)$。

刻画下：若把 $i,j$ 中的平方因子均除掉，假设除后为 $x,y$，则 $ij$ 是完全平方数的充要条件为 $x=y$。

有啥用？现在 $x$ 和 $y$ 是一个数，直接枚举。则 $\frac{i}{x}$ 与 $\frac{j}{x}$ 均为完全平方数。

$n,m$ 中 $\frac{i}{x}$ 与 $\frac{j}{x}$ 的对数有 $\left \lfloor \frac{n}{x} \right \rfloor \left \lfloor \frac{m}{x} \right \rfloor$ 对。

满足条件的对数仅有 $\left \lfloor \sqrt{\frac{n}{x}} \right \rfloor \left \lfloor \sqrt{\frac{m}{x}} \right \rfloor$。

设 $n\le m$，原式转化为：

$$\sum_{x=1}^{n} \left \lfloor \sqrt{\frac{n}{x}} \right \rfloor \left \lfloor \sqrt{\frac{m}{x}} \right \rfloor  \times \mu^2(x)$$

后面要乘上一坨 $\mu^2(x)$。

因为我们还需要限制 $x$ 中无平方因子。注意到 $\mu(x)$ 对于 $x$ 中有平方因子时为 $0$，非常符合条件，同时其结果只能为 $0,\pm 1$，$\mu^2(x)$ 就能完全符合要求。

现在已经很符合正常莫反的格式了，一坨类似整除分快和一坨积性函数相乘，求和。

前面很好搞，先考虑继续求解 $\sum_{i=1}^{n} \mu^2(i)$。

一个重要性质：

$$\sum_{d^2|n} \mu(d) = \begin{cases} 1 & \text{if } \mu^2(n)=1 \\ 0 & \text{otherwise} \end{cases}$$

证明挺简单的，就不证了。

因此将原式重写为：

$$\sum_{i=1}^{n} \mu^2(i) = \sum_{i=1}^{n} \sum_{d^2|i} \mu(d) = \sum_{d=1}^{\lfloor\sqrt{n}\rfloor} \mu(d) \sum_{j=1}^{\lfloor n/d^2 \rfloor} 1 = \sum_{d=1}^{\lfloor\sqrt{n}\rfloor} \mu(d) \lfloor \frac{n}{d^2} \rfloor$$

这里正常做，再整除分块，对于单独的 $\mu$ 用杜教筛。

---

推一下杜教吧，主要是没自己推过。

求解 $S(n) = \sum_{i=1}^{n} \mu(i)$。

$$\epsilon = [n = 1] = \mu * 1$$

$$\sum_{i = 1}^{n} \mu * 1 = \sum_{i = 1}^{n} \sum_{d|i} \mu(\frac{n}{d}) = \sum_{d = 1}^{n} S( \left \lfloor  \frac{n}{d} \right \rfloor)$$

$$S_n=1-\sum_{d = 2}^{n} S( \left \lfloor  \frac{n}{d} \right \rfloor)$$

---

$\mu^2$ 推完了，来讲解下整除分块的部分。

对于这个 $\left \lfloor \sqrt{\frac{n}{x}} \right \rfloor$，

整除分块时有

$$\left \lfloor \sqrt{\frac{n}{r}} \right \rfloor \ge \left \lfloor \sqrt{\frac{n}{l}} \right \rfloor = k$$

则

$$\frac{n}{r} \ge k ^2$$

$$r \le \left \lfloor \frac{n}{k^2} \right \rfloor = \left \lfloor \frac{n}{\lfloor \sqrt{n/l} \rfloor^2} \right \rfloor$$

::::info[整除分块的块数]

### 一

我们要分析的是：当 $i$ 从 $1$ 遍历到 $n$ 时，$\lfloor \sqrt{n/x} \rfloor$ 共有多少个不同的取值。

设一个 $B$ 表示阈值。

+ 区间一：$i \le B$

在该区间内 $i$ 的取值个数为 $B$。

+ 区间二：$B < i \le n$

我们计算 $f(i) = \lfloor \sqrt{n/x} \rfloor$ 的值域范围。

显然函数单调递增，则所有的 $f(i)$ 都落在整数区间 $[1,\lfloor \sqrt{n/B} \rfloor]$ 内。

根据抽屉原理，该区间内不同的整数取值个数最多为 $\lfloor \sqrt{n/B} \rfloor$。

+ 那我们选取最优 $B$：

总块数 $T$ 满足：

$$T \le B + \sqrt{\frac{n}{B}}$$

考虑将 $B = n^{1/3}$ 代入，得：

$$T = O(n^{1/3}) + O\left(\sqrt{\frac{n}{n^{1/3}}}\right) = O(n^{1/3}) + O(n^{1/3}) = O(n^{1/3})$$

### 二

我们要分析的是：当 $i$ 从 $1$ 遍历到 $\lfloor \sqrt{n} \rfloor$ 时，$\lfloor \frac{n}{i^2} \rfloor$ 共有多少个不同的取值。

设一个 $B$ 表示阈值。

+ 区间一：$i \le B$

在该区间内 $i$ 的取值个数为 $B$。

+ 区间二：$B < i \le \sqrt{n}$

我们计算 $f(i) = \lfloor \frac{n}{i^2} \rfloor$ 的值域范围。

显然函数单调递减，则所有的 $\lfloor \frac{n}{i^2} \rfloor$ 都落在整数区间 $[0, \frac{n}{B^2}]$ 内。

根据抽屉原理，该区间内不同整数的个数最多为 $\lfloor \frac{n}{B^2} \rfloor$。

+ 那我们选取最优 $B$：

总块数 $T$ 满足：

$$T \le B + \frac{n}{B^2}$$

我不会证，但考虑将 $B = \sqrt[3]{2n} = \Theta(n^{1/3})$ 代入，得：

$$T \le (2n)^{1/3} + \frac{n}{(2n)^{2/3}} = 2^{1/3} n^{1/3} + \frac{1}{2^{2/3}} n^{1/3} = \frac{3}{\sqrt[3]{4}} n^{1/3} = O(n^{1/3})$$

::::

经过上面的推导，可以发现：

不考虑杜教筛，总复杂度约为：

$$O(n^{1/3} \cdot (n^{1/3})^{1/3}) = \bm{O(n^{4/9})} \approx 1.5 \times 10^7$$

所以杜教筛需要尽可能的预处理使得快速求得 $\mu$。

在满足空间限制的情况下，我的预处理范围到了 $2.88 \times 10^7$，此时空间约为 $255$ MB。

~~喜提空间最劣解~~

代码放这儿：

```cpp
#include <bits/stdc++.h>
// #define int long long
#define ull unsigned long long
#define ll int64_t
#define lowbit(x) ((x) & -(x))
#define PII pair < int , int >
#define x first
#define y second
using namespace std ; 
const int N = 2.88e7 + 5 ; 
bool isp[N] ; int mu[N] , mu2[N] ; 
vector < int > p ; 
void init(int n){
    mu[1] = 1 ; 
    for(int i = 2 ; i <= n ; i++){
        if(!isp[i]) p.push_back(i) , mu[i] = -1 ; 
        for(int j : p){
            int k = i * j ; 
            if(k > n) break ; 
            isp[k] = 1 ; 
            if(i % j == 0) break ; 
            mu[k] = -mu[i] ; 
        }
    }
    for(int i = 1 ; i <= n ; i++)
        mu2[i] = mu2[i - 1] + mu[i] * mu[i] , 
        mu[i] += mu[i - 1] ; 
}
unordered_map < ull , ull > smu ; 
ull Smu(ull n){
    if(n <= N - 5) return mu[n] ; 
    if(smu.count(n)) return smu[n] ; 
    ull res = 1 ; 
    for(ull l = 2 , r ; l <= n ; l = r + 1){
        r = n / (n / l) ; 
        res -= (r - l + 1) * Smu(n / l) ; 
    }
    return smu[n] = res ; 
}
ull Smu2(ull n){
    if(n <= N - 5) return mu2[n] ; 
    ull res = 0 ; 
    for(ull l = 1 , r ; l * l <= n ; l = r + 1){
        ull v = n / (l * l) ; 
        r = sqrt(n / v) ; 
        res += v * (Smu(r) - Smu(l - 1)) ; 
    }
    return res ; 
}
signed main(){
//  freopen(".in" , "r" , stdin) ; 
//  freopen(".out" , "w" , stdout) ; 
    ios::sync_with_stdio(0) ; 
    cin.tie(0) ; cout.tie(0) ; 
    init(N - 5) ; 
    ull n , m ; cin >> n >> m ; 
    if(n > m) swap(n , m) ; 
    ull ans = 0 ; 
    for(ull l = 1 , r ; l <= n ; l = r + 1){
        ull v1 = sqrt(n / l) , v2 = sqrt(m / l) ; 
        r = min(n / (v1 * v1) , m / (v2 * v2)) ; 
        ans += v1 * v2 * (Smu2(r) - Smu2(l - 1)) ; 
    }
    cout << ans << '\n' ; 
    return 0 ; 
}
/*

*/
```
