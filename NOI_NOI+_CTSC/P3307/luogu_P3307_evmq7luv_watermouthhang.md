# 前言

本题极度恶心，如果你是不小心开到了这道题并且有着开题必过的觉悟，建议远离此题。

当然，你也可以接着做这道题，代价是，你需要学会以下前置知识。

# 前置知识

## 可自行查阅部分

- [Burnside 引理](https://oiwiki.org/math/combinatorics/polya/#burnside-%E5%BC%95%E7%90%86)；
- [莫比乌斯反演](https://oiwiki.org/math/number-theory/mobius/)；
- [数论分块](https://oiwiki.org/math/number-theory/sqrt-decomposition/)；
- [线性筛](https://www.luogu.com.cn/problem/P3383)。

## 扩大模数法

考虑这种问题

> 给定 $n,m,f(x),h$，保证 $n<m^2$，$n\mid f(h)$ 且 $p$ 为质数，求
> $$\dfrac{f(h)}{n}\bmod m$$

如果 $n\perp m$，一切好说，求一个逆元就可以了。

那么，$n=km,k\in\mathbb{Z},k\perp m$ 时呢？

有一种人类智慧：

计算 $t\gets f(h)\bmod{m^2}$，$u\gets \dfrac{t}{m}$，则答案 $x$ 满足

$$
kx\equiv u\pmod m 
$$

证明：原问题转化一下，就等价于先除以 $m$，再除以 $k$。于是最后一部分是正确的。

考虑 $\dfrac{f(h)}{m}\equiv g\pmod m$，其等价于 $\exists q\in \mathbb{Z},\dfrac{f(h)}{m}=g+qm$，即 

$$
\exists q\in \mathbb{Z},f(h)=gm+qm^2
$$

那么，$t=f(h)\bmod{m^2}=m\cdot(g\bmod m)$，$u=\dfrac{t}{m}=g\bmod m$

也就是说，$u\equiv  g\pmod m$，又由 $\dfrac{f(h)}{m}\equiv g\pmod m$，知 $\dfrac{f(h)}{m}=u\pmod m$！

证毕！

# 解

显然需要分成两部分解答，第一部分是求珠子的种类数，第二部分是求项链的种类数。

## 珠子

直接使用 Burnside 引理。

$|G|=3!=6$ 是显然的，不信可以手动构造。

我们分别看一下：

### 恒等变换

这种变换只有一种，在这种置换下，所有方案都是不动点。

方案总数为

$$
\sum_{i=1}^a\sum_{j=1}^a\sum_{k=1}^a[\gcd(i,j,k)=1]
$$

一眼莫比乌斯反演。


$$
\sum_{i=1}^a\sum_{j=1}^a\sum_{k=1}^a\sum_{d\mid\gcd(i,j,k)}\mu(d)
$$

$$
\sum_{d=1}^a\mu(d)\sum_{i=1}^{\lfloor\frac{a}{d}\rfloor}\sum_{j=1}^{\lfloor\frac{a}{d}\rfloor}\sum_{k=1}^{\lfloor\frac{a}{d}\rfloor}1
$$

$$
\sum_{d=1}^a\mu(d){\left\lfloor\frac{a}{d}\right\rfloor}^3
$$

可以线性筛预处理 $\mu(i)$ 之后前缀和预处理，然后整除分块，即可单次 $O(\sqrt{a})$ 解决。

### 交换变换

这里指只交换两个数的置换，共 $3$ 种。

不动点的需求是被交换的两项相同，这样相当于捆绑一个，再和另一个组合。但是，当被捆绑的两个和未被捆绑的一个数不相同时，需要算两边。

答案显然是

$$
\sum_{i=1}^a\sum_{j=1}^a[\gcd(i,j)=1]
$$

和前文一样的套路，可以变换为

$$
\sum_{d=1}^a\mu(d){\left\lfloor\frac{a}{d}\right\rfloor}^2
$$

不过，在本文中，我们采用下面这一种

$$
-1+2\sum_{i=1}^a\varphi(i)
$$

在本题，两种都可以通过，都可以使用数论分块 $O(\sqrt{a})$ 计算。

### 轮换变换

共两种，显然都只有 $(1,1,1)$ 满足不动点要求。

至此，我们得到了答案

$$
\dfrac{-1+6\sum_{i=1}^a\varphi(i)+\sum_{d=1}^a\mu(d){\left\lfloor\frac{a}{d}\right\rfloor}^3}{6}
$$

后文将珠子数量改记为 $m$。

## 项链

通过 Burnside 引理，转变为求各转动格数下不动点的数量。

先让我们想一下如何计算恒等变换下的情况。

现在的问题等价于求 $m$ 染色长度为 $n$ 的环中相邻格子颜色不相同的方案数。

我们设长度为 $i$ 时的答案为 $f_i$，那么我们枚举编号为 $i-1$ 和 $1$ 的格子颜色状态。

- 当 $i-1$ 和 $1$ 相同时，$i$ 号格子可以染 $m-1$ 种颜色，而 $i-2$ 必须不能染和 $i-1$ 相同的颜色，这就相当于让 $i-2$ 直接和 $1$ 相连的结果。所以这一部分的贡献是 $(m-1)f_{i-2}$；
- 当 $i-1$ 和 $1$ 不同时，$i$ 号格子只能染 $m-2$ 种颜色。而这里我们强制 $i-1$ 和 $1$ 颜色不同，其相当于让 $i-1$ 直接和 $1$ 相连。故贡献 $(m-2)f_{i-1}$。

得到递推式

$$
f_i=(m-2)f_{i-1}+(m-1)f_{i-2}
$$

可以使用矩阵快速幂等 $O(\log n)$ 计算。在本题解附录中将会介绍其通项公式及其求法。

我们考虑偏移 $d$ 格时的情况，将格子的置换分解为循环，每一个循环中，谁会和编号为 $j$ 的格子最接近呢？

$$
j+kd\equiv t\pmod n
$$

$$
\exists q\in\mathbb{Z},j+kd=t+qn
$$

$$
\exists q\in\mathbb{Z},j-t=qn-kd
$$

由裴蜀定理，方程有解当且仅当 $\gcd(n,d)\mid (j-t)$，也就是说，和它距离为 $k\cdot\gcd(n,d)$ 的位置与之共处一个循环。

于是，我们把下标按照模 $\gcd(d,n)$ 剩余系划分，那么，相邻 $\gcd(d,n)$ 个格子均处于不同的状态下。记它们分别为 $1,2,\dots,\gcd(n,d)$，那么 $1$ 和 $2$ 不同，$2$ 和 $3$ 不同，……$\gcd(n,d)$ 和 $1$ 不同（因为 $\gcd(n,d)$ 的下一位属于 $1$ 剩余系，而剩余系内部必须相同）。它的方案数，正好就是 $f(\gcd(n,d))$。

故答案为 
$$
\dfrac{1}{n}\sum_{i=1}^{n}f_{\gcd(i,n)}
$$

这样计算复杂度是 $\Omega(n)$ 的，不够优。考虑枚举 $\gcd(i,n)$，容易发现一定有 $\gcd(i,n)\mid n$，则原式变为

$$
\dfrac{1}{n}\sum_{d\mid n}f_d\sum_{i=1}^{n}[\gcd(i,n)=d]
$$

$$
\dfrac{1}{n}\sum_{d\mid n}f_d\sum_{i=1}^{\frac{n}{d}}\left[\gcd\left(i,\frac{n}{d}\right)=1\right]
$$

$$
\dfrac{1}{n}\sum_{d\mid n}f_d\cdot\varphi\left(\dfrac{n}{d}\right)
$$

在这个时候，我们将 $n$ 质因数分解（$O(\sqrt{n})$ 的试除法即可），然后 DFS 枚举所有质因数的组合，这样可以做到 $O(\sigma(n)\log n)$ 完成。

## 计算

我们需要在计算结果乘一个 $\dfrac{1}{n}$，看起来似乎没有事情。

但是，当 $(10^9+7)\mid n$ 呢？

这个时候，端上【前置知识】的扩大模数法，留作习题！（或者看看我的代码）

## 附录

关于递推式 

$$
f_1=0\\
f_2=m(m-1)\\
f_i=(m-2)f_{i-1}+(m-1)f_{i-2},i\le 3
$$

假设存在 $q\in \mathbb{C}-\{0\}$，数列 $\{a_i\}$ 满足 $a_k=q^k$ 且 $a_i=(m-2)f_{i-1}+(m-1)f_{i-2}$，那么有

$$
q^k=(m-2)q^{k-1}+(m-1)q^{k-2}
$$

$$
q^2=(m-2)q+(m-1)
$$

解得 $q=m-1$ 或 $q=-1$。

则递推式可以被表示成 $f_i=k_1{(m-1)}^i+k_2(-1)^k$ 的形式（原因是整个递推式在递推关系确定后，值只取决于 $f_1,f_2$ 的值，又因为将两个合法的满足递推关系的数列按照位置依次相加依然合法，数乘亦合法，故所有满足递推关系的递推式构成一个线性空间，维数为 $2$，即可以只由两个不共线的递推式线性组合而成）。

代入 $f_1=0,f_2=m(m-1)$，得

$$
f_i=(m-1)^i+(m-1)(-1)^i
$$

# 代码实现（伪）

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const ll hmod=1e9+7;
ll mod=hmod;
ll nxp=mod-2;
int T;
long long n,a;
ll m;
ll ksm(ll a,ll b)
{
    a%=mod;
    ll r=1ll;
    while(b)
    {
        if(b&1)r=(__int128)r*a%mod;
        a=(__int128)a*a%mod;
        b>>=1;
    }
    return r;
}
vector<pair<ll,int> > vc;
ll tans;
ll f(ll x)
{
    return (ksm((m+mod-1)%mod,x)+(x&1?(1-m+mod)%mod:(m-1+mod)%mod))%mod;
}
void dfs(int p,ll d,ll phid)
{
//    printf("%d %lld %lld\n",p,d,phid);
    if(p==(int)vc.size())
    {
        tans+=(__int128)phid%mod*f(n/d)%mod;
        tans%=mod;
        return ;
    }
    for(int i=0;i<=vc[p].second;++i)
    {
        dfs(p+1,d,phid);
        d*=vc[p].first;
        phid*=vc[p].first;
        if(!i)phid=phid/vc[p].first*(vc[p].first-1);
    }
}
const int maxn=1e7+10;
int Prime[maxn];
int pcnt;
bool bs[maxn];
int phi[maxn],mu[maxn];
ll sp[maxn],sm[maxn];
ll solve(ll a)
{
    ll ans=mod-1ll;
    int l=1,r=0;
    while(l<=a)
    {
        r=a/(a/l);
        ans+=(sm[r]-sm[l-1])%mod*(__int128)(a/l)%mod*(a/l)%mod*(a/l)%mod;
        ans+=(sp[r]-sp[l-1])%mod*6%mod;
        ans%=mod;
        l=r+1;
    }
    ans=ans*(__int128)ksm(6,nxp)%mod;
    return ans;
}
void divn()
{
    if(mod<1e10)
    {
        tans=tans*(__int128)ksm(n,mod-2);
    }
    else
    {
        ll y=n/hmod;
        tans=tans/hmod;
        tans=tans*(__int128)ksm(y,hmod-2)%hmod;
        
    }
}
int main()
{
    scanf("%d",&T);
    phi[1]=mu[1]=1;
    for(int i=2;i<=1e7;++i)
    {
        if(!bs[i])
        {
            Prime[++pcnt]=i;
            mu[i]=-1;
            phi[i]=i-1;
        }
        for(int j=1;j<=pcnt&&i*(long long)Prime[j]<=1e7;++j)
        {
            bs[i*Prime[j]]=1;
            if(i%Prime[j]==0)
            {
                mu[i*Prime[j]]=0;
                phi[i*Prime[j]]=phi[i]*Prime[j];
                break;
            }
            mu[i*Prime[j]]=(-mu[i]);
            phi[i*Prime[j]]=phi[i]*(Prime[j]-1);
        }
    }
    for(int i=1;i<=1e7;++i)
    {
        sm[i]=sm[i-1]+mu[i];
        sp[i]=sp[i-1]+phi[i];
    }
//    for(int i=1;i<=20;++i)
//    {
//        printf("%d %d\n",phi[i],mu[i]);
//    }
    while(T--)
    {
        tans=0;
        scanf("%lld%lld",&n,&a);
        if(n%hmod==0)
        {
            nxp=hmod*(hmod-1)-1;
            mod=hmod*hmod;
        }
        else
        {
            mod=hmod;
            nxp=hmod-2;
        }
        m=solve(a);
//        printf("%lld\n",m);
        vc.clear();
        ll h=n;
        for(ll i=2;i*i<=n;++i)
        {
            if(h%i==0)
            {
                int j=0;
                while(h%i==0)
                {
                    ++j;
                    h/=i;
                }
                vc.push_back({i,j});
            }
        }
        if(h>1)vc.push_back({h,1});
        dfs(0,1,1);
        divn();
        printf("%lld\n",(long long)(tans+mod)%mod);
    }
    return 0;
}
```

交一发……[MLE?](https://www.luogu.com.cn/record/297253739)

卡空间吧。

首先，将前缀和原地实现，这样可以去掉两个 `int` 数组。

然后，将 `bool` 数组改成 `bitset`，节省空间。

最后，打表 $\sum_{i=1}^{k}\mu(i)$ 绝对值的最大值，发现不超过 $10^4$，使用 `short` 即可。

# 参考代码（真）

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

const ll hmod=1e9+7;
ll mod=hmod;
ll nxp=mod-2;
int T;
long long n,a;
ll m;
ll ksm(ll a,ll b)
{
    a%=mod;
    ll r=1ll;
    while(b)
    {
        if(b&1)r=(__int128)r*a%mod;
        a=(__int128)a*a%mod;
        b>>=1;
    }
    return r;
}
vector<pair<ll,int> > vc;
ll tans;
ll f(ll x)
{
    return (ksm((m+mod-1)%mod,x)+(x&1?(1-m+mod)%mod:(m-1+mod)%mod))%mod;
}
void dfs(int p,ll d,ll phid)
{
//    printf("%d %lld %lld\n",p,d,phid);
    if(p==(int)vc.size())
    {
        tans+=(__int128)phid%mod*f(n/d)%mod;
        tans%=mod;
        return ;
    }
    for(int i=0;i<=vc[p].second;++i)
    {
        dfs(p+1,d,phid);
        d*=vc[p].first;
        phid*=vc[p].first;
        if(!i)phid=phid/vc[p].first*(vc[p].first-1);
    }
}
const int maxn=1e7+10;
int Prime[(int)7e5];
int pcnt;
bitset<maxn> bs;
ll phi[maxn];
short mu[maxn];
ll solve(ll a)
{
    ll ans=mod-1ll;
    int l=1,r=0;
    while(l<=a)
    {
        r=a/(a/l);
        ans+=(__int128)(mu[r]-mu[l-1])%mod*(__int128)(a/l)%mod*(a/l)%mod*(a/l)%mod;
        ans+=(phi[r]-phi[l-1])%mod*6%mod;
        ans%=mod;
        l=r+1;
    }
    ans=ans*(__int128)ksm(6,nxp)%mod;
    return ans;
}
void divn()
{
    if(mod<1e10)
    {
        tans=tans*(__int128)ksm(n,mod-2);
    }
    else
    {
        ll y=n/hmod;
        tans=tans/hmod;
        tans=tans*(__int128)ksm(y,hmod-2)%hmod;

    }
}
int main()
{
    scanf("%d",&T);
    phi[1]=mu[1]=1;
    for(int i=2;i<=1e7;++i)
    {
        if(!bs[i])
        {
            Prime[++pcnt]=i;
            mu[i]=-1;
            phi[i]=i-1;
        }
        for(int j=1;j<=pcnt&&i*(long long)Prime[j]<=1e7;++j)
        {
            bs[i*Prime[j]]=1;
            if(i%Prime[j]==0)
            {
                mu[i*Prime[j]]=0;
                phi[i*Prime[j]]=phi[i]*Prime[j];
                break;
            }
            mu[i*Prime[j]]=(-mu[i]);
            phi[i*Prime[j]]=phi[i]*(Prime[j]-1);
        }
    }
    for(int i=1;i<=1e7;++i)
    {
        mu[i]=mu[i-1]+mu[i];
        phi[i]=phi[i-1]+phi[i];
    }
//    for(int i=1;i<=20;++i)
//    {
//        printf("%d %d\n",phi[i],mu[i]);
//    }
    while(T--)
    {
        tans=0;
        scanf("%lld%lld",&n,&a);
        if(n%hmod==0)
        {
            nxp=hmod*(hmod-1)-1;
            mod=hmod*hmod;
        }
        else
        {
            mod=hmod;
            nxp=hmod-2;
        }
        m=solve(a);
//        printf("%lld\n",m);
        vc.clear();
        ll h=n;
        for(ll i=2;i*i<=n;++i)
        {
            if(h%i==0)
            {
                int j=0;
                while(h%i==0)
                {
                    ++j;
                    h/=i;
                }
                vc.push_back({i,j});
            }
        }
        if(h>1)vc.push_back({h,1});
        dfs(0,1,1);
        divn();
        printf("%lld\n",(long long)(tans+mod)%mod);
    }
    return 0;
}
```
总时间复杂度 $O(a+T(\sqrt{a}+\sigma(n)\log n)$
# 后记

这是一道好题，要是保证 $(10^9+7)\nmid n$ 就好了。

祭奠我逝去的一个晚上。

2026-9-10 00:41:21
