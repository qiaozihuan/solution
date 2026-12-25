居然是我的一血吗，好题啊，来写篇题解

----

首先大力打表，观察一下发现形如 $p^e$ 的数都合法，其次有三个及以上质因数的都不合法，所以先大力猜测合法的数形如 $p^e$ 或 $pq$，其中 $p,q$ 为质数，接下来挖掘一下性质。

设 $q=\left\lfloor\frac{m}{a}\right\rfloor,r=m\bmod a$，若递归调用 `inv(r,m)` 能正确得到 $r^{-1}\bmod m$，则返回值 $(m-q)\cdot r^{-1} \equiv -qr^{-1} \pmod m$，显然有 $-aq\equiv r\pmod m$，则 $a\cdot (m-q) \cdot r^{-1} \equiv 1\pmod m$，因此递归公式的正确性取决于 $r$ 与 $m$ 是否互质。

刻画出来，充要条件即为：对于所有 $a\in [1,m-1]$ 且 $\gcd(a,m)=1$，递归序列 $x_0=a,x_{i+1}=m\bmod x_i(x_i\ge 2)$ 中的所有 $x_i$ 均与 $m$ 互质。

有了这个之后，你考虑对于满足 $\gcd(m,x)=1$ 的 $x$，显然要满足对于任意质因子 $p\mid m$，都有 $p\nmid (m\bmod x)$，若不满足，则有 $p\mid (x\left\lfloor\frac{m}{x}\right\rfloor)$，所以不合法条件等价于存在 $\gcd(m,x)=1$ 的 $x$，使得 $p\mid \left\lfloor\frac{m}{x}\right\rfloor$.

但是你考虑区间 $I_p=(\frac{m}{p+1},\frac{m}{p}]$，在这个区间内 $p= \left\lfloor\frac{m}{x}\right\rfloor$，所以有必要条件：对于 $m$ 的质因子 $p$，区间 $I_p$ 内不能有满足 $\gcd(m,x)=1$ 的 $x$.

按照打表的观察分类讨论：

1. $m=p^k$

   - $k=2$，即 $m=p^2$，显然对于任意 $\gcd(p,x)=1$ 的 $x$，有 $\gcd(p,p^2\bmod x)=1$.考虑反证法，若 $p\mid (p^2\bmod x)$，则 $p^2=qx+pt$，有 $p\mid q$，进而 $\left\lfloor\frac{p^2}{x}\right\rfloor\ge p$，即 $x\le p$，则 $p^2\bmod x<x<p$，矛盾。由此可得这类 $m$ 满足条件。
   - $k\ge 3$，显然有反例 $x=p^{k-1}-1$.
2. $m=pq$，其中 $p,q$ 均为质数且 $p<q$

   对于质因子 $q$，区间 $I_q=(\frac{pq}{q+1},p]=\{p\}$，而 $p\mid m$，所以 $I_q$ 满足条件。

   对于质因子 $p$，区间 $I_p=(q-\frac{q}{p+1},q]$，若区间长度 $d=\frac{q}{p+1}\ge 2$，则该区间内除 $q$ 以外至少有两个连续整数，显然不可能都被 $p$ 整除，所以至少有一个与 $m$ 互质，不满足条件，因此必有 $d<2$ 即 $q<2q+2$，对此进一步分析：

   - 若 $d\le1$，即 $q\le p+1$，显然只可能 $p=2,q=3,m=6$.
   - 若 $1<d<2$，$I_p=\{q-1,q\}$，则 $q-1$ 必须不与 $m$ 互质，即 $q\equiv 1\pmod p$，有 $q=p+1$ 或 $2p+1$.若 $q=p+1$ 则 $m=6$，否则 $m=p(2p+1)$，其中 $p$ 和 $2p+1$ 均为质数，验证发现符合条件。
     
3. $m$ 有三个及以上质因子

   设 $p$ 为 $m$ 的最小质因子，有 $p^3\le m$，考虑 $x=\frac{m}{p}-1$，显然 $x\in I_p$ 且 $\gcd(x,m)=1$，由于 $\frac{m}{p}-1>\frac{m}{p+1}$ 等价于 $m>p(p+1)$，而 $m\ge p^3>p(p+1)$ 对 $p\ge2$ 成立，因此 $\left\lfloor\frac{m}{x}\right\rfloor=p$，即 $p\mid (m\bmod x)$，不满足条件。

因此结论是 $m=6$ 或 $p^2$ 或 $p(2p+1)$，把 $[1,\operatorname{Mx}]$ 中的素数筛出来即可，其中 $\operatorname{Mx}$ 取 $14142140$，这个数是 $p(2p+1)\le 10^{14}$ 时 $2p+1$ 的上界。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int Mx=14142140; vector<ll> p; ll n,ans;
int T,pcnt[10000005]; bool vis[14142145];
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    vis[0]=vis[1]=1;
    for(int i=2;(ll)i*i<=Mx;i++)
        if(!vis[i]) for(ll j=i*i;j<=Mx;j+=i) vis[j]=1;
    for(int i=1;i<=10000000;i++) pcnt[i]=pcnt[i-1]+(!vis[i]);
    for(int i=2;i<=7071068;i++) if(!vis[i] && 2*i+1<=Mx && !vis[2*i+1])
        if((ll)i*(2*i+1)<=1e14) p.push_back((ll)i*(2*i+1));
    cin >> T; while(T--){
        cin >> n,ans=0;
        ll s=sqrt((long double)n);
        while((s+1)*(s+1)<=n) s++; while(s*s>n) s--;
        s=min(s,10000000ll);
        cout << (n>=6)+pcnt[s]+upper_bound(p.begin(),p.end(),n)-p.begin() << '\n';
    } return 0;
}
```
