推式子。

先把期望去掉。考虑到所有边的对称性，完全图上共 $\binom{n}{2}$ 条边，一棵生成树有 $n-1$ 条边，因此每条边有 $\frac{n-1}{\binom{n}{2}}=\frac{2}{n}$ 的概率被选中。

现在只需要算完全图边权和。这是

$$
\sum_{1\le i<j\le n}(i+j)^k
$$

$i<j$ 看着不太舒服，去掉，考虑交换 $i,j$ 再统计一次：

$$
\frac{1}{2}\sum_{1\le i\neq j\le n}(i+j)^k
$$

发现出现了 $i\neq j$，那就是要去掉

$$
\sum_{1\le i=j\le n}(i+j)^k=2^k\sum_{i=1}^ni^k
$$

出现了自然数幂和，这个跑不掉了，等会儿再做。

现在要算

$$
H(n,k)=\sum_{1\le i,j\le n}(i+j)^k
$$

考虑枚举 $i+j$，那么此式等于

$$
\sum_{s=2}^{2n}C(s)s^k
$$

其中 $C(s)$ 是满足 $i+j=s$ 且 $1\le i,j\le n$ 的有序对 $(i,j)$ 的个数。那么：

- $C(2)=1$，$C(3)=2$，……，$C(n)=n-1$，$C(n+1)=n$，逐渐增加。
- $C(n+2)=n-1$，$C(n+3)=n-2$，……，$C(2n-1)=2$，$C(2n)=1$，逐渐减少。

希望把式子写的好看一些。我们令

$$
M(n,k)=\sum_{i=1}^n(n+1-i)i^k
$$

那么有关系式：

$$
H(n,k)=M(2n,k)-2M(n,k)
$$

这个的证明比较简单，笔者给一个一图流证明：

![](https://cdn.luogu.com.cn/upload/image_hosting/eniq8akt.png)

那么只需要算 $M(n,k)$，而

$$
M(n,k)=((n+1)\sum_{i=1}^ni^k)-\sum_{i=1}^n i^{k+1}
$$

于是问题彻底化为了自然数幂和：求前 $n$ 个正整数的 $k$ 次幂和。数据范围是，$n$ 很大，$k\le 10^7$。这个是经典问题 [CF622F](https://codeforces.com/problemset/problem/622/F)。

不过发现需要做 $4$ 次幂和，那么我们需要 $O(k)$ 不带 $\log$。由于 $n$ 很大，考虑 Lagrange 插值。

先证明 $k$ 次幂和是 $k+1$ 次多项式。我们归纳地证明，若 $A$ 为 $k$ 次多项式，则 $B(n)=\sum_{i=1}^nA(i)$ 关于 $n$ 是 $k+1$ 次多项式。奠基是 $k=0$，这个很显然。

若 $k\ge 1$。考虑 $A(n)$ 的 $k$ 次项为 $a_k$，设 $A(n)=(a_k\prod_{i=0}^{k-1}(n-i))+A'(n)$，那么 $A'(n)$ 的次数 $\le k-1$。由于 

$$
B(n)=\sum_{i=1}^nA(i)=\sum_{i=1}^na_k\prod_{j=0}^{k-1}(i-j)+\sum_{i=1}^nA'(i)
$$

后面的 $\sum_{i=1}^nA'(i)$，由归纳假设可知次数 $\le k$。我们证明前面的求和是 $k+1$ 次的。

整数裂项！

$$
\sum_{i=1}^na_k\prod_{j=0}^{k-1}(i-j)=\sum_{i=1}^na_k\frac{\prod_{j=-1}^{k-1}(i-j)-\prod_{j=0}^{k}(i-j)}{k+1}
$$

可以看见出现了大量抵消，最后只留下了：

$$
\frac{a_k}{k+1}\prod_{j=-1}^{k-1}(n-j)
$$

这个是 $k+1$ 次的。证毕。

于是我们需要求 $k+2$ 个点值后插值。考虑对 $m=1,2,\dots,k+2$ 求出 $\sum_{i=1}^m i^k$，这需要求所有 $i^k$。直接快速幂是 $O(k\log k)$ 不能过。

考虑线性筛。$\text{pw}(n)=n^k$ 是积性函数，可以算出质数处的值然后递推，这样时间复杂度是 $O(k+\pi(k)\log k)$。由于 $\pi(k)\sim \dfrac{k}{\log k}$，因此总计就是 $O(k)$。

现在令 $x_m=m$，$y_m=\sum_{i=1}^m i^k$。写出 Lagrange 插值公式：

$$
S(x)=\sum_{i=1}^{k+2}\frac{y_i\prod_{j\neq i}(x-x_j)}{\prod_{j\neq i}(x_i-x_j)}
$$

所求就是

$$
S(n)=\sum_{i=1}^{k+2}\frac{y_i\prod_{j\neq i}(n-j)}{\prod_{j\neq i}(i-j)}
$$

希望 $O(k)$ 求出。分子可以前后缀积处理。分母其实就是阶乘与一项 $(-1)^r$，需要 $O(k)$ 求出 $1$ 到 $k+2$ 的阶乘的逆元。可以先求 $(k+2)!$，求其逆元，然后倒着递推。

这样就做到了 $O(k)$。小心卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define K 10000009
#define mod 998244353
ll qpow(ll a,ll b,ll p){
    ll r=1;
    while(b)(b&1)&&(r=r*a%p),a=a*a%p,b>>=1;
    return r;
}
int prime[K],cnt;bool isp[K];ll pw[K],spw[K];
void calcpw(ll n,ll k){
    isp[1]=0;pw[1]=1;cnt=0;
    for(int i=2;i<=n;++i)isp[i]=1;
    for(int i=2;i<=n;++i){
        if(isp[i])prime[++cnt]=i,pw[i]=qpow(i,k,mod);
        for(int j=1,k;j<=cnt&&prime[j]*i<=n;++j){
            k=i*prime[j];
            isp[k]=0;pw[k]=pw[i]*pw[prime[j]]%mod;
            if(i%prime[j]==0)break;
        }
    }
}
ll ifac[K];
map<pair<ll,ll>,ll> mem;
ll Sp(ll n,ll k){
    if(mem.count(make_pair(n,k)))return mem[{n,k}];
    n%=mod;
    calcpw(k+2,k);
    spw[0]=0;
    for(int i=1;i<=k+2;++i){spw[i]=spw[i-1]+pw[i];if(spw[i]>=mod)spw[i]-=mod;}
    ll pd=1;
    for(int i=1;i<=k+1;++i)pd=pd*i%mod;
    ifac[k+1]=qpow(pd,mod-2,mod);
    for(int i=k+1;i>=1;--i)ifac[i-1]=ifac[i]*i%mod;
    static ll pre,suf[K];
    pre=1;
    suf[k+3]=1;
    for(int i=k+2;i>=1;--i)suf[i]=suf[i+1]*(n-i)%mod;
    ll res=0;
    for(int i=1;i<=k+2;++i){
        res=(res+spw[i]*pre%mod*suf[i+1]%mod
             *ifac[i-1]%mod*ifac[k+2-i]*(((k+2-i)&1)?-1:1))%mod;
        pre=pre*(n-i)%mod;
    }
    res=(res%mod+mod)%mod;
    return mem[{n,k}]=res;
}
int n,k;ll ans;
ll Madoka(ll n,ll k){
    // sum 1<=i<=n (n+1-i)i^k
    return ((n+1)%mod*Sp(n,k)-Sp(n,k+1)+mod)%mod;
}
ll Homura(ll n,ll k){
    // sum 1<=i,j<=n (i+j)^k
    return (Madoka(n<<1,k)+2*(mod-Madoka(n,k)))%mod;
}
int main(){
    cin>>n>>k;
    ans=(Homura(n,k)+mod-Sp(n,k)*qpow(2,k,mod)%mod)*qpow(n,mod-2,mod)%mod;
    cout<<ans<<endl;
    return 0;
}
```
