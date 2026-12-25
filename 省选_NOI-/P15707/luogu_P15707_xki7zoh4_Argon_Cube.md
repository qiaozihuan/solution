和 AGC040F 一样的神秘试错题。这种题你会有一车看起来有前途的思考方向，但是试到最后会发现只有一个方向是真能做的。

对于这个题，显然我们应该要尝试分步决定合法序列，并同时保证不重不漏，且每一步的方案数都是好算的。那么我们面临以下几个问题：

* 是否需要正难则反？
* 是先决定水银的位置，还是先决定长生药的位置，还是先决定最晚什么时候喝长生药（或最早什么时候喝水银）？这几步的排列顺序是什么？

接下来你就能试出来如下正解。

-----

令长生药和酸奶是无标号的，水银显然是有标号的，考虑直接算出合法的方案数并除以总方案数 $\dbinom{X+Y+Z}{X,Y,Z}Y!$。

酸奶没有任何作用，直接看成 $N=X+Y+Z$ 个空位放 $X$ 瓶长生药和 $Y$ 瓶水银。枚举第一瓶长生药的位置 $i$，于是就能得到最早能喝水银的位置。再放剩下 $X-1$ 瓶长生药，这个是 $\dbinom{N-i}{X-1}$。

接下来按标号从小到大放水银，第一瓶水银显然要么放在 $[i-K,i)$（这一段显然全是空的），要么在 $i$ 后面随便放，那么容易算出来第一瓶水银的方案数 $A=N-i+1-X+K$。注意到每放一瓶水银会少一个空，但下一瓶水银又多一个空可以放，所以每瓶水银的方案数是不变的。直到所有空位都可以放水银时，此时能放的空不会再变多了，放一瓶就少一个空。

于是我们发现，对于一个固定的 $i$，放水银的方案数是容易计算的：

* $i>K+Y-1$ 时，水银会在所有空都合法之前放完，所以每瓶水银方案数都一样，总方案数是 $A^Y$。
* $K<i<K+Y$ 时，从第 $i-K$ 瓶水银开始合法的空就会越来越少，总方案数是 $A^{i-K}(A-1)^{\underline{Y+K-i}}$。
* $i\leq K$ 时，一开始所有空就都合法，放一个空就少一个，总方案数是 $(N-X)^{\underline Y}$。

这样就做完了，时间复杂度 $\Omicron(N)$。

----

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <bitset>
#include <string>
#include <array>

#define rgall(arr)          (arr).begin(),(arr).end()
#define rgo1(arr,cnt)       (arr).begin()+1,(arr).begin()+1+(cnt)
#define rgcnt(arr,cnt)      (arr).begin(),(arr).begin()+(cnt)
#define rgany(arr,rgl,rgr)  (arr).begin()+(rgl),(arr).begin()+(rgr)
#define fori(i,a,b)         for(int i=(a);i<=(b);i++)
#define ford(i,a,b)         for(int i=(a);i>=(b);i--)
#define fori0(i,a,b)        for(int i=(a);i<(b);i++)
#define ford0(i,a,b)        for(int i=(a);i>(b);i--)
#define fr first
#define sc second

using namespace std;

constexpr long long p=119<<23|1;

long long powi32(long long a,long long b=p-2,long long m=p)
{
    long long c=1;
    for(;b;a=a*a%m,b>>=1)
        if(b&1)
            c=c*a%m;
    return c;
}

const int maxV=4e5+1;
array<long long,maxV> fac,ifac,inv;

void init_fac(int n)
{
    fori(i,fac[0]=1,n)
        fac[i]=fac[i-1]*i%p;
    ifac[n]=powi32(fac[n]);
    ford(i,n,1)
        ifac[i-1]=ifac[i]*i%p,inv[i]=ifac[i]*fac[i-1]%p;
}
long long C(int n,int m)
{
    return n<m||m<0?0:fac[n]*ifac[m]%p*ifac[n-m]%p;
}

int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int x,y,z,m,n;
    long long ans=0;
    cin>>x>>y>>z>>m,n=x+y+z;
    init_fac(n);
    fori(i,1,y+z+1)
    {
        int a=n-i+1-x+m;
        long long b=0;
        if(i>m+y-1)
            b=powi32(a,y);
        else if(i>m)
            b=powi32(a,i-m)*fac[a-1]%p*ifac[a-1-(y-(i-m))]%p;
        else
            b=fac[n-x]*ifac[n-x-y]%p;
        ans+=C(n-i,x-1)*b%p;
    }
    cout<<ans%p*powi32(C(n,x)*C(n-x,z)%p*fac[y]%p)%p;
    return 0;
}
```
