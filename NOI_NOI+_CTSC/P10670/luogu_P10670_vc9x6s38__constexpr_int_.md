@[Genius_Star](https://www.luogu.com.cn/user/979266) 给出的爆标做法，好像还能爆（？）

注意到 $\left \lfloor \dfrac ab \right \rfloor=\dfrac{a-a \bmod b}b$，那么 $\sum\limits_{n=1}^N \sum\limits_{m=1}^M \sum\limits_{k=0}^{m-1} \left \lfloor \dfrac{nk+x}m \right \rfloor=\sum\limits_{n=1}^N \sum\limits_{m=1}^M \sum\limits_{k=0}^{m-1} \dfrac{nk+x-(nk+x) \bmod m}m$，显然 $m$ 在这个式子里权重比较大，考虑把 $m$ 的求和移到外面并提一个 $\dfrac 1m$ 出来，变成 $\sum\limits_{m=1}^M \dfrac 1m \left(\sum\limits_{n=1}^N \sum\limits_{k=0}^{m-1}(nk+x)-\sum\limits_{n=1}^N \sum\limits_{k=0}^{m-1} (nk+x) \bmod m\right )$。

然后注意到前半部分是可以 $\mathcal O(1)$ 算的，即 $\sum\limits_{n=1}^N \sum\limits_{k=0}^{m-1} (nk+x)=\sum\limits_{n=1}^N \left( n\sum\limits_{k=0}^{m-1}k+mx \right)=\sum\limits_{n=1}^N \left(\dfrac{nm(m-1)}2+mx\right)=m\left(\dfrac{N(N+1)(m-1)}4+Nx \right)$，然后外面的 $m$ 和 $\dfrac 1m$ 抵了，前面整个部分变成 $\sum \limits_{m=1}^M \left( \dfrac{N(N+1)(m-1)}4 +Nx \right)$。

考虑后面的部分，注意到 $k$ 取遍模 $m$ 的完系，那么 $nk$ 取遍模 $m$ 的完系当且仅当 $\gcd(n,m)=1$，然而这里并不保证这一点，记 $d=\gcd(n,m)$，那么 $\gcd\left(\dfrac nd,m\right)=1$，于是 $\dfrac ndk$ 取遍模 $m$ 的完系，那么 $nk \bmod m \in \left\{ sd \mid s \in [0,\dfrac md) \right\}$，加上 $x$ 后 $(nk+x) \bmod m \in \left\{ sd+(x \bmod m) \mid s \in [0,\dfrac md) \right\}$，那么这里的总贡献就是 $\dfrac 1m\left( xm+d^2 \dfrac{\frac md(\frac md-1)}m \right)=x+\dfrac{m-d}2$。

从而后面的式子可以写成 $\sum\limits_{m=1}^M\sum\limits_{n=1}^N \left( x \bmod \gcd(n,m)+\dfrac{m-\gcd(n,m)}2 \right)$。

用到一个经典的问题，注意到 $\gcd(n,m)=\sum\limits_{d \mid \gcd(n,m)} \varphi(d)$，那么 $\sum\limits_{n=1}^N \sum\limits_{m=1}^M \gcd(n,m)=\sum\limits_{n=1}^N \sum\limits_{m=1}^M \sum\limits_{d \mid \gcd(n,m)} \varphi(d)$，然后把 $d$ 提到外面去，变成 $\sum\limits_{d=1}^{\min(N,M)} \left \lfloor \dfrac Nd \right \rfloor \left \lfloor \dfrac Md \right \rfloor \varphi(d)$。那么后半部分就是 $\dfrac{M(M+1)}4-\dfrac 12 \sum\limits_{d=1}^{\min(N,M)} \left \lfloor \dfrac Nd \right \rfloor \left \lfloor \dfrac Md \right \rfloor \varphi(d)$，杜教筛求 $\varphi(d)$ 前缀和然后整除分块即可。

对于前半部分，枚举 $g=\gcd(n,m)$，式子变成 $\sum\limits_{g=1}^{\min(N,M)} (x \bmod g) \cdot \sum\limits_{n=1}^N \sum\limits_{m=1}^M [\gcd(n,m)=g]$，后半部分又是一个经典的问题，可以转化成 $\sum\limits_{d=1}^{\min\left(\lfloor \frac Ng \rfloor,\lfloor \frac Mg \rfloor \right)} \mu(d) \left \lfloor \dfrac N{gd} \right \rfloor \left \lfloor \dfrac M{gd} \right \rfloor$，套路地，枚举 $gd$ 转成 $\sum\limits_{t=1}^{\min(N,M)} \left \lfloor \dfrac Nt \right \rfloor \left \lfloor \dfrac Mt \right \rfloor \sum\limits_{d \mid t} \mu\left( \dfrac td \right) \cdot (x \bmod d)$，注意到 $f(t)=\sum\limits_{d \mid t} \mu \left( \dfrac td \right) \cdot (x \bmod d)$ 可以 $\mathcal O(N \ln N)$ 预处理。

整合一下，最终答案为 $NMx+ \dfrac {N(N+1)M(M-1)}8-\dfrac{NM(M+1)}4+\sum\limits_{t=1}^{\min(N,M)} \left \lfloor \dfrac Nt \right \rfloor \left \lfloor \dfrac Mt \right \rfloor(\dfrac 12 \varphi(t)-f(t))$，直接做到 $\mathcal O(N \ln N+\sqrt N)$。

注意到求 $f(t)$ 的过程可以继续优化，不妨把 $x \bmod d$ 拆成 $x-d \cdot \left \lfloor \dfrac xd \right \rfloor$，从而 $f(t)=\sum\limits_{d \mid t} \mu\left( \dfrac td \right) \cdot (x - d \cdot \left \lfloor \dfrac xd \right \rfloor)$，注意到 $\sum\limits_{d \mid t} x\mu\left( \dfrac td \right)=x[t=1]$，那么 $f(t)=x[t=1]-\sum\limits_{d \mid t} d \left \lfloor \dfrac xd \right \rfloor \mu\left( \dfrac td \right)$，那么 $\sum\limits_{t=1}^{\min(N, M)} \left \lfloor \dfrac Nt \right \rfloor \left \lfloor \dfrac Mt \right \rfloor f(t)=NMx-\sum\limits_{d=1}^{\min(N, M)}d \left \lfloor \dfrac xd \right \rfloor \sum\limits_{t=1}^{\min(\lfloor \frac Nd \rfloor,\lfloor \frac Md \rfloor)} \left \lfloor \dfrac N{td} \right \rfloor \left \lfloor \dfrac M{td} \right \rfloor \mu(t)$，使用杜教筛预处理 $\varphi(d)$ 和 $\mu(d)$ 的前缀和然后整除分块套整除分块可以做到优秀的 $\mathcal O(n^{\frac 34})$。

```cpp
#include <bits/stdc++.h>
constexpr int N = 5e5 + 5;
constexpr int Lim = 5e6;
constexpr int Mod = 998244353;

void Add(int &x, int y){ x += y; if (x >= Mod) x -= Mod; }

int binpow(int a, int b){
  int res = 1;
  while (b){
    if (b & 1) res = 1ll * res * a % Mod;
    a = 1ll * a * a % Mod; b >>= 1;
  }
  return res;
}

int phi[Lim + 1], mu[Lim + 1];
int cnt, prime[Lim + 1];
bool vis[Lim + 1];

std::unordered_map <int, int> Map_M;

int Mu(int x){
  if (x <= Lim) return mu[x];
  if (Map_M.count(x)) return Map_M[x];

  int res = 1;
  for (int l = 2, r; l <= x; l = r + 1) r = x / (x / l), Add(res, Mod - 1ll * (r - l + 1) * Mu(x / l) % Mod); 
  
  return Map_M[x] = res;
}

int inv2;
std::unordered_map <int, int> Map_P;

int Phi(int x){
  if (x <= Lim) return phi[x];
  if (Map_P.count(x)) return Map_P[x];

  int res = 1ll * x * (x + 1) % Mod * inv2 % Mod;
  for (int l = 2, r; l <= x; l = r + 1) r = x / (x / l), Add(res, Mod - 1ll * (r - l + 1) * Phi(x / l) % Mod);

  return Map_P[x] = res;
}

int n, m, x;

int main(){
  std::ios::sync_with_stdio(false), std::cin.tie(nullptr);
  std::cin >> n >> m >> x;

  int ans = 0;
  Add(ans, 1ll * n * (n + 1) % Mod * m % Mod * (m - 1) % Mod * binpow(8, Mod - 2) % Mod);
  Add(ans, (Mod - 1ll * n * m % Mod * (m + 1) % Mod * binpow(4, Mod - 2) % Mod) % Mod);

  phi[1] = mu[1] = 1; vis[1] = true; inv2 = binpow(2, Mod - 2);
  for (int i = 2; i <= Lim; i++){
    if (!vis[i]) prime[++cnt] = i, phi[i] = i - 1, mu[i] = -1;
    for (int j = 1; j <= cnt && i * prime[j] <= Lim; j++){
      vis[i * prime[j]] = true;
      if (i % prime[j]) phi[i * prime[j]] = phi[i] * phi[prime[j]], mu[i * prime[j]] = -mu[i];
      else { phi[i * prime[j]] = phi[i] * prime[j], mu[i * prime[j]] = 0; break; }
    }
  }

  for (int i = 1; i <= Lim; i++) mu[i] = (mu[i] + mu[i - 1] + Mod) % Mod;
  for (int i = 1; i <= Lim; i++) phi[i] = (phi[i] + phi[i - 1] + Mod) % Mod;
  
  for (int l = 1, r; l <= std::min(n, m); l = r + 1){
    r = std::min(n / (n / l), m / (m / l));
    Add(ans, 1ll * (n / l) * (m / l) % Mod * inv2 % Mod * (Phi(r) - Phi(l - 1) + Mod) % Mod);
  }

  if (!x) return std::cout << ans << '\n', 0;
  for (int l = 1, r; l <= std::min({n, m, x}); l = r + 1){
    r = std::min({n / (n / l), m / (m / l), x / (x / l), std::min(n, m)});
    int a = n / l, b = m / l, c = x / l, cur = 0;
    for (int ul = 1, ur; ul <= std::min(a, b); ul = ur + 1){
      ur = std::min(a / (a / ul), b / (b / ul));
      Add(cur, 1ll * (a / ul) * (b / ul) % Mod * (Mu(ur) - Mu(ul - 1) + Mod) % Mod);
    }
    Add(ans, 1ll * c * (l + r) % Mod * (r - l + 1) % Mod * inv2 % Mod * cur % Mod);
  }

  std::cout << ans << '\n';

  return 0;
}
```
