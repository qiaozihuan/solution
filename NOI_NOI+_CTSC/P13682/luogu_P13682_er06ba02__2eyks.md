为了这个题学了积分，积分牛逼。

$\Theta(n^2)$ 做法并不困难。

拆贡献。枚举选到的连通块对应区间 $[l,r]$，则答案为

$$\frac{\sum_{i=l}^ra_i}{r-l+1}\times2^{1-n}\times\sum_{i=0}^{n-(r-l+1)-t}{n-(r-l+1)-t\choose i}\frac{1}{i+t+1}$$

这里令 $t=[l>1]+[r<n]$。后面那一大坨求和式子的 $i$ 为 $[l,r]$ 以外的切割次数，$i+t+1$ 为连通块数量。

注意到答案与 $r-l+1$ 强相关，而 $a_i$ 的求和完全可以做二次前缀和处理，所以改为枚举 $len=r-l+1$。现在只需要考虑怎么快速求

$$\sum_{i=0}^{n-len-t}{n-len-t\choose i}\frac{1}{i+t+1}$$

显然 $t\in\{0,1,2\}$，所以只需要考虑这三种取值的情况就可以了。

$t=0$ 必然满足 $len=n$，特判掉。

$t=1$ 必然满足 $l=1$ 或 $r=n$ 中的恰好一个条件，枚举 $len$，我们需要快速求

$$\sum_{i=0}^x{x\choose i}\frac{1}{i+2}$$

这里令 $x=n-len+1$。

这个时候积分出手了，直接利用经典恒等式

$$\int_0^1x^k dx=\left.\frac{x^{k+1}}{k+1}\right|_0^1=\frac{1}{k+1}$$

得到

$$\begin{align*}
&\sum_{i=0}^x{x\choose i}\frac{1}{i+2}\\
&=\int_0^1\sum_{i=0}^x{x\choose i}t^{i+1}dt\\
&=\int_0^1t\sum_{i=0}^x{x\choose i}t^{i}1^{x-i}dt\\
&=\int_0^1t(t+1)^xdt\\
\end{align*}$$

换元，令 $p=t+1$，得

$$\begin{align*}
&\int_0^1t(t+1)^xdt\\
&=\int_1^2(p-1)p^xdp\\
&=\left(\int_1^2p^{x+1}dp\right)-\left(\int_1^2p^xdp\right)\\
&=\left.\left(\frac{p^{x+2}}{x+2}-\frac{p^{x+1}}{x+1}\right)\right|_1^2\\
&=\frac{x2^{x+1}+1}{(x+1)(x+2)}
\end{align*}$$

同理，$t=2$ 时，必然满足 $l>1$ 且 $r<n$。此时令 $x=n-len-2$，我们需要快速求

$$\sum_{i=0}^x{x\choose i}\frac{1}{i+3}$$

同理可得，这个求和式子等于

$$\frac{(x^2+x+2)2^{x+1}-2}{(x+1)(x+2)(x+3)}$$

至此，预处理一下 $2$ 的次幂，三种情况都可以 $\Theta(1)$ 求解。时间复杂度 $\Theta(n)$，因为要枚举 $len$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1e6+5,M=998244353;
int n,a[N],pre[N],f[N];
namespace math{
    int inv[N];
    int qpow(int x,int y){
        int rs=1;
        while (y){
            if (y&1)
                rs=rs*x%M;
            x=x*x%M;
            y>>=1;
        }
        return rs;
    }
    void init(){
        inv[1]=1;
        fo(i,2,N-1)
            inv[i]=((-(M/i)*inv[M%i])%M+M)%M;
    }
}
using namespace math;
int S2(int x){
    return (f[x+1]-f[x]+M)%M;
}
int S3(int x){
    return (f[x+2]-2*f[x+1]%M+f[x]+M)%M;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    fo(i,1,n){
        cin>>a[i];
        a[i]=(a[i]+a[i-1])%M;
        pre[i]=(pre[i-1]+a[i])%M;
    }
    init();
    int pw=1;
    fo(i,0,n-1){
        pw=pw*2%M;
        f[i]=(pw-1+M)%M*inv[i+1]%M;
    }
    int rs=0;
    fo(len,1,n-1){
        int rt=(a[len]+a[n]-a[n-len]+M)%M*S2(n-len-1)%M;
        if (n-len>=2)
            (rt+=(pre[n-1]-pre[len]-pre[n-len-1]+M)%M*S3(n-len-2))%=M;
        rs=(rs+rt*inv[len])%M;
    }
    rs=(rs+a[n]*inv[n])%M;
    rs=rs*qpow(inv[2],n-1)%M;
    cout<<rs<<"\n";
    return 0;
}
```
