超级幽默的一个题。无论是题面还是题解还是数据范围，还是时限开到八分之一还是让 $\log$ 冲过去了都很好笑。

整式递推板子。以下令 $N=n-1$。

------

首先这个 $a_i$ 是任意取的，那显然就是让我们直接对于每个 $i$ 算走到 $a_i$ 的方案数。看起来并没有什么好的技巧，用生成函数的语言，我们要做的就是求

$$F(x)=\left(\frac{1-x^{m+1}}{1-x}\right)^N$$

的各项系数。这是一个有 $Nm\leq 10^6$ 次的多项式，如果我们有 1s 的时限，我们当然可以直接多项式快速幂（但是 $\exp$ 常数太大了！这里合理的做法是直接 NTT 后把所有点值求 $N$ 次方）。但是这个题只有 125ms 的时限，那么就只有一件合理的事要做：整式递推。

对于形如求 $F^n$ 的系数，其中 $F$ 是次数较少或性质较好的多项式，求其整式递推可以直接求导，也可以求 $\ln$ 后再求导。这里我们选择后者：

$$\ln F(x)=N(\ln(1-x^{m+1})-\ln(1-x))$$

两边求导得到

$$\frac{F'(x)}{F(x)}=N\left(\frac{-(m+1)x^m}{1-x^{m+1}}+\frac{1}{1-x}\right)$$

稍作整理，就有

$$(1-x^{m+1})F'(x)=N\left(\frac{1-x^{m+1}}{1-x}-(m+1)x^m\right)F(x)$$

比较两边 $x^n$ 的系数即得递推式

$$(n+1)f_{n+1}=(n-m-N(m+1))f_{n-m}+N\sum_{i=0}^mf_{n-i}$$

边界条件是 $f_0=1,f_{i}=0(i<0)$。后面的求和可以前缀和优化，这就将原题做到了 $\Theta(NM)$。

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

array<long long,1000001> f,inv,sf;
constexpr int p=119<<23|1;

int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n,m;
    cin>>n>>m,--n;
    f[0]=sf[0]=1;
    auto g=[](decltype(f)& a,int i){return i<0?0:a[i];};
    fori(i,1,n*m)
    {
        inv[i]=(i==1?1:(p-p/i)*inv[p%i]%p);
        f[i]=g(f,i-1-m)*(i-1-m-n*(m+1))+n*(sf[i-1]-g(sf,i-m-2));
        sf[i]=(sf[i-1]+(f[i]=f[i]%p*inv[i]%p))%p;
    }
    long long ans=0;
    fori(i,0,n*m)
    {
        int a;
        cin>>a;
        ans+=a*f[i]%p+p;
    }
    cout<<ans%p;
    return 0;
}
```
