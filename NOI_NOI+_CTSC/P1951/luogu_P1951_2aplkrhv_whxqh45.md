# P1951 [Aboi 2077] SL2(Z/NZ) 题解
## 题意简述
求模 $N$ 下满足行列式等于 $1$ 的 $2\times2$ 矩阵的个数，即
$$
\sum_{a=0}^{N-1}\sum_{b=0}^{N-1}\sum_{c=0}^{N-1}\sum_{d=0}^{N-1}\left[ad-bc\equiv 1 \pmod N\right]
$$
多组询问，$1\le T\le 10$，$1\le N \le 10^{18}$，输出答案对 $998244353$ 取模。
## 题目分析
### 群论结论
记 $\left|\mathrm{SL}_2(\mathbb Z/N\mathbb Z)\right|$ 为答案。
由中国剩余定理：若 $n=ab,\gcd(a,b)=1$，则环同构：
$$
\mathbb Z/n\mathbb Z \cong \mathbb Z/a\mathbb Z \times \mathbb Z/b\mathbb Z
$$
矩阵条件按分量独立，因此 $\left|\mathrm{SL}_2(\mathbb Z/n\mathbb Z)\right|$ 是**积性函数**。
只需对素数幂 $p^k$ 求出取值，再把各素幂因子的结果相乘。
> 
> 对素数幂 $p^k$：
> $$
> \left|\mathrm{SL}_2(\mathbb Z/p^k\mathbb Z)\right| = (p^2-1)\cdot p^{3k-2}
> $$
> 
> 对一般 $n$，做素因数分解 $n=\prod p_i^{k_i}$：
> $$
> \boldsymbol{\mathrm{ans}= \prod_{p^k \parallel n} \big((p^2-1)\cdot p^{3k-2}\big)}
> $$
#### 简单验证样例
样例输入 $(N=2)$：$2=2^1$。
$$
(2^2-1)\cdot 2^{3\times 1-2}=3\cdot 2^1 =6
$$
与样例输出第一行 $6$ 吻合。
样例输入 $(N=5)$：$5=5^1$
$$
(5^2-1)\cdot5^{3-2}=24\cdot 5=120
$$
与样例输出第二行 $120$ 吻合。
### 推导简述
1. 对素数 $p$：
$\left|\mathrm{GL}_2(\mathbb Z/p\mathbb Z)\right|=(p^2-1)(p^2-p)$。
$\mathrm{GL}_2$ 到乘法群 $\mathbb F_p^\times$ 的行列式同态，核就是 $\mathrm{SL}_2$。群同态基本定理：
$$\left|\mathrm{SL}_2(\mathbb Z/p\mathbb Z)\right|=\dfrac{\left|\mathrm{GL}_2\right|}{p-1}=p(p^2-1)$$
代入公式 $(k=1)$：$(p^2-1)p^{3\cdot 1-2}=p(p^2-1)$，一致。
2. 提升到 $p^k$：存在满同态 $\mathrm{SL}_2(\mathbb Z/p^k\mathbb Z)\to \mathrm{SL}_2(\mathbb Z/p^{k-1}\mathbb Z)$，核大小为 $p^3$，递推得到：
$$
\left|\mathrm{SL}_2(\mathbb Z/p^k\mathbb Z)\right|=\left|\mathrm{SL}_2(\mathbb Z/p^{k-1}\mathbb Z)\right|\cdot p^3
$$
展开得到 $(p^2-1)p^{3k-2}$。
## 算法思路
1. 对每组 $N$，对 $N$ 做大整数质因数分解，$N\le 10^{18}$，使用 Pollard‑Rho 算法。
2. 得到每个素因子 $p$ 和对应指数 $k$。
3. 对每个 $((p,k))$，计算项：
$$term = (p^2-1)\times p^{3k-2} \pmod{998244353}$$
4. 将所有 $term$ 相乘模 $998244353$，即为答案。
## 代码实现
```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>
#include <algorithm>
#define ll long long
using namespace std;
const int M=998244353;
ll q[200];
int ct;
ll g(ll a,ll b){
    return b?g(b,a%b):a;
}
ll m(ll a,ll b,ll mo){
    return (__int128)a*b%mo;
}
ll p(ll a,ll b,ll mo){
    ll r=1;
    a%=mo;
    for(;b;b>>=1){
        if(b&1)r=m(r,a,mo);
        a=m(a,a,mo);
    }
    return r;
}
bool i(ll n){
    if(n<2)return 0;
    ll t[12]={2,3,5,7,11,13,17,19,23,29,31,37};
    for(int j=0;j<12;j++){
        ll x=t[j];
        if(n%x==0)return n==x;
    }
    ll d=n-1;int s=0;
    while(!(d&1))d/=2,s++;
    for(int j=0;j<12;j++){
        ll x=t[j];
        ll u=p(x,d,n);
        if(u==1||u==n-1)continue;
        bool f=0;
        for(int r=1;r<s;r++){
            u=m(u,u,n);
            if(u==n-1){f=1;break;}
        }
        if(!f)return 0;
    }
    return 1;
}
ll r(ll n){
    if(n%2==0)return 2;
    if(n%3==0)return 3;
    if(n%5==0)return 5;
    while(1){
        ll c=rand()%(n-1)+1;
        auto f=[&](ll x){return (m(x,x,n)+c)%n;};
        ll x=2,y=2,d=1;
        while(d==1){
            x=f(x);y=f(f(y));
            d=g(abs(x-y),n);
        }
        if(d!=1&&d!=n)return d;
    }
}
void s(ll n){
    if(n==1)return;
    if(i(n)){
        q[ct++]=n;
        return;
    }
    ll d=r(n);
    s(d);
    s(n/d);
}
int main(){
    int T;cin>>T;
    while(T--){
        ll n;cin>>n;
        ct=0;
        s(n);
        sort(q,q+ct);
        ll an=1;
        int j=0;
        while(j<ct){
            ll x=q[j];
            int k=0;
            while(j<ct&&q[j]==x){
                k++;j++;
            }
            ll pm=x%M;
            ll p2=m(pm,pm,M);
            ll pt=(p2-1+M)%M;
            ll e=3LL*k-2;
            ll pw=p(pm,e,M);
            ll va=m(pt,pw,M);
            an=m(an,va,M);
        }
        cout<<an<<'\n';
    }
    return 0;
}
```
