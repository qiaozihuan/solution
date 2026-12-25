## 0

难绷题。第一次见这么神秘的评测方法（？）。

## 1

首先先把式子拆成 $a_l$ 的贡献和 $a_r$ 的贡献两部分，也就是：

$$
\sum_l\sum_r\sum_{x=0}^V f_{l,r}(x)\cdot a_l+\sum_l\sum_r\sum_{x=0}^V f_{l,r}(x)\cdot a_r
$$

这两部分的贡献是对称的，后面的一半可以直接把 $a$ 数组反过来做一遍，所以只需要求前面一半。

然后有一个经典结论，记数组 $b_i=\gcd_{j=i}^na_j$（即 $a$ 的后缀 $\gcd$），那么 $b_i$ 只有 $\log V$ 种取值。

显然若 $g=\gcd(x,y)$，那么 $g$ 同时为 $x$ 和 $y$ 的因数；如果 $g$ 与 $x$ 和 $y$ 都不同，那么最多也不会超过 $\min\{x,y\}$ 的一半。

所以要让 $\gcd$ 改变，至少会让他变成原来的一半，也就是如果 $b_i\ne b_{i+1}$，那么 $2b_i\le b_{i+1}$。

所以我们枚举 $l$，那么对应的不同的 $b_r$ 只有 $\log V$ 种，可以暴力对于每一种分别统计。但是直接这样做被卡常了（？），注意到前缀 $\gcd$ 也满足一样的性质，所以如果前缀 $\gcd$ 没有改变，可以直接继承上一个的答案，具体见代码。

## 2

我们设计一个函数 $\texttt{calc}(x)=\sum_{i=0}^V(x^k\oplus i)$，现在只需要求出他我们就做完了。

然后就被难绷到了，因为 $x^k$ 可以很大，不能直接取模然后异或，也没有给任何有效大样例，我又不想写高精度，于是对着错误的暴力跳了若干时间。

先拆位，考虑每一位有多少个 $1$，然后加在一起。

因为 $V\le2^{30}$，先来考虑前 $30$ 位，你发现可以预处理 $0$ 到 $V$ 有几个数第 $i$ 位是 $1$，然后把 $x^k$ 对 $2^{31}$ 取模来统计。

然后你发现第 $31$ 位以后全是 $0$，所以 $V+1$ 个数的贡献是一样的。

现在我们要算这个东西，就是 $x^k$ 不取模的情况下去掉最小的 $31$ 位，再取模是多少。直接把正常快速幂得到的数减去上面的对 $2^{31}$ 取模的数就对了。

## 3

给出[这题](https://www.luogu.com.cn/problem/U604875)代码。

```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
    char ch=gc();
    for(;ch<'0'||ch>'9';ch=gc());
    for(x=0;ch>='0'&&ch<='9';ch=gc())
        x=(x<<1)+(x<<3)+(ch^48);
}
#define ll long long
#define mx 2147483648
ll pw(int x,int y,ll mod=mx){
    for(ll v=1;;y>>=1,x=1ll*x*x%mod){
        if(!y)return v;
        if(y&1)v=1ll*v*x%mod;
    }
}
int gcd(int x,int y){return y?gcd(y,x%y):x;}
constexpr int _=5e5+5,mod=998244353;
int n,V,k,p[_];
int calc(int x){
    ll y=pw(x,k),v=0;
    for(int i=0;i<31;++i){
        if(y>>i&1)v=(1ll*(V+1-p[i])*(1<<i)+v)%mod;
        else v=(1ll*p[i]*(1<<i)+v)%mod;
    }
    // printf("%d %lld %lld ",x,y,v);
    v=(1ll*(pw(x,k,mod)-y%mod+mod)*(V+1)+v)%mod;
    // printf("%lld %lld\n",(pw(x,k,mod)-y%mod+mod)%mod,v);
    return v;
}
int a[_],b[_],ans;
std::vector<int>d;
void solve(){
    b[n+1]=0;d.clear();
    for(int i=n;i;--i){
        b[i]=gcd(b[i+1],a[i]);
        if(b[i]^b[i+1])d.push_back(i);
    }
    int x=0,y=0,val=0,lst=0;bool ok;
    for(int i=1;i<n;++i){
        x=gcd(x,a[i]);
        ok=(x==y);
        if((*d.rbegin())==i)d.pop_back(),ok=0;
        if(ok){
            lst=(lst-val+mod)%mod;
            ans=(1ll*lst*a[i]+ans)%mod;
            continue;
        }
        y=x;lst=0;
        val=calc(gcd(x,b[*d.rbegin()]));
        lst=1ll*((*d.rbegin())-i)*val%mod;
        for(int j=0;j<(int)d.size()-1;++j){
            // printf("%d %d %d %d %d %d\n",i,a[i],x,d[j],d[j]-d[j+1],b[d[j]]);
            lst=(1ll*(d[j]-d[j+1])*calc(gcd(x,b[d[j]]))+lst)%mod;
        }
        ans=(1ll*lst*a[i]+ans)%mod;
    }
}
int main(){
    rd(n),rd(k),rd(V);
    for(int i=1;i<=n;++i)rd(a[i]);
    for(int i=0;(1<<i)<=V;++i){
        if(V+1-(1<<i)<=(1<<i))p[i]=V+1-(1<<i);
        else{
            int x=(V+1)/(1<<i<<1)*(1<<i),y=(V+1)%(1<<i<<1);
            y=std::max(y-(1<<i),0);
            p[i]=x+y;
        }
    }
    solve();
    for(int i=1;i+i<=n;++i)std::swap(a[i],a[n-i+1]);
    solve();
    printf("%d\n",ans);
}
```

## 4

没有安雨写的一半清晰（？）。
