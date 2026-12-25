## Part 1 阶

若 $a,m$ 互质，满足同余式 $a^n \equiv 1 \pmod m$ 的最小的 $n$ 被称为模 $m$ 意义下的阶，记作 $\delta_m(a)$。

### 性质 1

$a,a^2,\dots,a^{\delta_m(a)}$ 两两不同余。

证明

考虑反证法，当有一对不同的数 $i,j$ 满足 $1 \leq i < j \leq \delta_m(a)$ 且 $a^i \equiv a^j \pmod m$，因为 $\gcd(a,m) = 1$，那么一定有 $a^{j - i} \equiv 1 \pmod m$。

显然 $j - i < \delta_m(a)$，不满足题设。

证毕！

### 性质 2

若 $a^n \equiv 1 \pmod m$，则 $\delta_m(a) \mid n$。

证明

对 $n$ 作除以 $\delta_m(a)$ 的带余除法，得：$n = k \times \delta_m(a) + r$。

若 $\delta_m(a) \nmid n$，则有 $r > 0$。显然有：

$$
a^r \equiv a^r \times (a^{\delta_m(a)})^k \equiv 1 \pmod m
$$

因为 $r < \delta_m(a)$，所以只有当 $r$ 取 $0$ 时条件成立。

证毕！

### 性质 3

若 $\gcd(a,m) = \gcd(b,m) = 1$，则 $\delta_m(ab) = \delta_m(a) \times \delta_m(b)$ 的充分必要条件是 $\gcd(\delta_m(a),\delta_m(b)) = 1$。

证明

必要性：

由 $a^{\delta_m(a)} \equiv b^{\delta_m(b)} \equiv 1$ 得：

$$
(ab)^{\operatorname{lcm}(\delta_m(a),\delta_m(b))} \equiv 1 \pmod m
$$

根据性质 2，得：

$$
\delta_m(ab) \mid \operatorname{lcm}(\delta_m(a),\delta_m(b))\\
\Rightarrow \delta_m(a) \times \delta_m(b) \mid \operatorname{lcm}(\delta_m(a),\delta_m(b))\\
\Rightarrow \gcd(\delta_m(a),\delta_m(b)) = 1
$$

---

充分性：

由 $(ab)^{\delta_m(ab)} \equiv 1 \pmod m$ 得:

$$
1 \equiv (ab)^{\delta_m(ab) \times \delta_m(b)} \equiv a^{\delta_m(ab) \times \delta_m(b)} \pmod m\\
\Rightarrow \delta_m(a) \mid \delta_m(ab) \times \delta_m(b)
$$

结合 $\gcd(\delta_m(a),\delta_m(b))$ 可得：$\delta_m(a) \mid \delta_m(ab)$。同理可得，$\delta_m(b) \mid \delta_m(ab)$。因此有：

$$
\delta_m(a) \times \delta_m(b) \mid \delta_m(ab)
$$

另一方面有：

$$
(ab)^{\delta_m(a) \times \delta_m(b)} \equiv (a^{\delta_m(a)})^{\delta_m(b)} \times (b^{\delta_m(b)})^{\delta_m(a)} \equiv 1 \pmod m\\
\Rightarrow \delta_m(ab) \mid \delta_m(a) \times \delta_m(b)
$$

结合上述结论，可得 $\delta_m(ab) = \delta_m(a) \times \delta_m(b)$。

证毕！

### 性质 4

若 $a,m$ 互质，则：

$$
\delta_m(a^k) = \frac{\delta_m(a)}{\gcd(\delta_m(a),k)}
$$

证明

注意到：

$$
a^{k \times \delta_m(a^k)} = (a^k)^{\delta_m(a^k)} \equiv 1 \pmod m\\
\Rightarrow \delta_{m}(a) \mid k \times \delta_m(a^k)\\
\Rightarrow \frac{\delta_m(a)}{\gcd(\delta_m(a),k)} \mid \delta_m(a^k)
$$

由 $a^{\delta_m(a)} \equiv 1 \pmod m$ 可得：

$$
(a^k)^{\frac{\delta_m(a)}{\gcd(\delta_m(a),k)}} \equiv (a^{\delta_m(a)})^{\frac{\delta_m(a)}{\gcd(\delta_m(a),k)}} \equiv 1 \pmod m\\
\Rightarrow \delta_m(a^k) \mid \frac{\delta_m(a)}{\gcd(\delta_m(a),k)}
$$

因此得证。

证毕！

## Part 2 原根

若 $\gcd(g,m) = 1$，且满足 $\delta_m(g) = \varphi(m)$，则称 $g$ 为模 $m$ 意义下的原根。

当 $m$ 为质数时，有 $g^i \bmod m,0 < i < m$ 的结果互不相同。

### 原根判别定理

若 $\gcd(g,m) = 1$，则 $g$ 为模 $m$ 意义下的原根的充要条件是：对于 $\varphi(m)$ 的每一个质因子 $p$ 都有 $g^{\frac{\varphi(m)}{p}} \not\equiv 1 \pmod m$。

证明

因为如果有一个数 $x < \varphi(m)$，满足 $g^x \equiv 1 \pmod m$，则一定有 $x \mid \varphi(m)$。

又因为，$\varphi(m)$ 的因子都是由一些质因子累乘起来的，因此可以被质因子表示。

因此考虑枚举 $\varphi(m)$ 质因子的方式是正确的。

证毕！

### 原根个数

若一个数 $m$ 有原根，则它原根的数量为 $\varphi(\varphi(m))$。

证明

由上文的性质可得：

$$
\delta_m(g^k) = \frac{\delta_m(g)}{\gcd(\delta_m(g),k)} = \frac{\varphi(m)}{\gcd(\varphi(m),k)}
$$

所以，当 $\gcd(\varphi(m),k) = 1$ 时，有 $\delta_m(g^k) = \varphi(m)$。而满足条件的数的数量显然就是 $\varphi(\varphi(m))$。

证毕！

### 原根存在定理

一个数 $m$ 存在原根，当且仅当 $m = 2,4,p^k,2p^k$，其中 $p$ 是奇质数。

~~证明过于困难，笔者也不会。~~

### 最小原根范围估计

大约是在 $O(p^{0.25})$。

~~证明笔者还是不会/kk~~

## Part 3 找原根

现在你要找 $m$ 的原根，显然 $m$ 的所有原根都能由其最小原根 $g$ 累乘若干次得到。

因此考虑先找出 $m$ 的最小原根。首先根据上述结论，判断 $m$ 是否有原根，如果有就去找最小原根。

又根据上述最小原根的范围大约在 $O(p^{0.25})$，因此考虑枚举最小原根 $g$。

如果当前的 $g$ 满足 $\gcd(g,m) = 1$ 且满足 $\forall i \mid \varphi(m),g^{\frac{\varphi(m)}{i}} \not\equiv 1 \pmod m$，说明 $g$ 就是 $m$ 的最小原根。

接下来，根据上述性质，当 $g^k$ 是 $m$ 的原根时，当且仅当 $\gcd(k,\varphi(m)) = 1$，你直接枚举即可。

# Code


```cpp
#include <bits/stdc++.h>
#define re register
#define int long long

using namespace std;

const int N = 1e6 + 10;
int m,d,g;
int num,p[N],phi[N];
bool vis[N];

inline int read(){
    int r = 0,w = 1;
    char c = getchar();
    while (c < '0' || c > '9'){
        if (c == '-') w = -1;
        c = getchar();
    }
    while (c >= '0' && c <= '9'){
        r = (r << 3) + (r << 1) + (c ^ 48);
        c = getchar();
    }
    return r * w;
}

inline void init(){
    phi[1] = 1;
    vis[1] = true;
    for (re int i = 2;i <= 1e6;i++){
        if (!vis[i]){
            p[++num] = i;
            phi[i] = i - 1;
        }
        for (re int j = 1;j <= num && i * p[j] <= 1e6;j++){
            vis[i * p[j]] = true;
            if (i % p[j]) phi[i * p[j]] = phi[i] * (p[j] - 1);
            else{
                phi[i * p[j]] = phi[i] * p[j];
                break;
            }
        }
    }
}

inline int gcd(int a,int b){
    if (!b) return a;
    return gcd(b,a % b);
}

inline int qmi(int a,int b,int p){
    int res = 1;
    while (b){
        if (b & 1) res = res * a % p;
        a = a * a % p;
        b >>= 1;
    }
    return res;
}

inline bool check(int x){
    if (x == 2 || x == 4) return true;
    if (!(x & 1)) x >>= 1;
    if (!(x & 1)) return false;
    for (re int i = 2;i * i <= x;i++){
        if (x % i == 0){
            while (x % i == 0) x /= i;
            return (x == 1);
        }
    }
    return true;
}

inline void solve(){
    m = read(),d = read();
    if (!check(m)) return puts("0\n"),void();
    vector<int> pm;
    int t = phi[m];
    for (re int i = 2;i * i <= t;i++){
        if (t % i == 0){
            pm.push_back(i);
            while (t % i == 0) t /= i;
        }
    }
    if (t != 1) pm.push_back(t);
    for (re int x = 1;;x++){
        if (gcd(x,m) != 1) continue;
        bool falg = true;
        for (auto it:pm){
            if (qmi(x,phi[m] / it,m) == 1){
                falg = false;
                break;
            }
        }
        if (falg){
            g = x;
            break;
        }
    }
    vector<int> v;
    for (re int i = 1,mul = g;(int)v.size() < phi[phi[m]];i++,mul = mul * g % m){
        if (gcd(i,phi[m]) == 1) v.push_back(mul);
    }
    sort(v.begin(),v.end());
    printf("%lld\n",(int)v.size());
    for (re int i = d - 1;i < (int)v.size();i += d) printf("%lld ",v[i]);
    puts("");
}

signed main(){
    init();
    int T;
    T = read();
    while (T--) solve();
    return 0;
}
```
